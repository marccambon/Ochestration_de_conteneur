# 📜 Contrat d'interface — v1

> Source de vérité partagée par l'API, le worker, la plateforme et la CI.
> À remplir **ensemble** en séquence 0, puis à valider dans l'issue « Contrat d'interface v1 »
> (template `📜 Contrat d'interface`). Toute modification ultérieure passe par une PR relue
> par les rôles concernés.
>
> Validé par : API ☑ · Worker ☑ · Plateforme ☑ · CI & Ops ☑

## Ressources AWS (Floci)

| Élément | Valeur |
|---|---|
| Endpoint (dans le réseau Docker) | `http://floci:4566` |
| Région | `us-east-1` |
| Bucket S3 | `uploads` |
| Queue SQS | `jobs` |
| Dead-letter queue | `jobs-dlq`, `maxReceiveCount=3` (RedrivePolicy posée sur `jobs`) |
| Table DynamoDB | `results`, clé de partition `job_id` (type `S`), mode `PAY_PER_REQUEST` |
| Clé S3 d'un fichier | `<job_id>/<filename>` (filename passé par `secure_filename`) |

## Message SQS (JSON, publié par l'API)

```json
// exemple
{
  "job_id": "3f2b8c1e-6a4d-4e2f-9b1a-0c7d5e8f9a12",
  "bucket": "uploads",
  "key": "3f2b8c1e-6a4d-4e2f-9b1a-0c7d5e8f9a12/rapport.txt",
  "filename": "rapport.txt",
  "submitted_at": "2026-12-11T14:00:00+00:00"
}
```

- `job_id` : UUID v4 (36 caractères), généré par l'API
- `submitted_at` : date ISO 8601 en UTC

## Item DynamoDB (`results`)

| Attribut | Type | Écrit par | Remarque |
|---|---|---|---|
| `job_id` | S | API | clé de partition |
| `status` | S | API puis worker | valeurs possibles : `PENDING` (API), `DONE` ou `FAILED` (worker) |
| `filename` | S | API puis worker | nom du fichier déposé |
| `submitted_at` | S | API | ISO 8601 UTC |
| `lines` | N | worker | nombre de lignes (`str.splitlines`) — si `DONE` |
| `words` | N | worker | nombre de mots (`str.split`) — si `DONE` |
| `bytes` | N | worker | taille en octets — si `DONE` |
| `sha256` | S | worker | empreinte SHA-256 hexadécimale — si `DONE` |
| `processed_at` | S | worker | ISO 8601 UTC — si `DONE` |
| `error` | S | worker | raison de l'échec — si `FAILED` (ex. « fichier introuvable ») |

## API HTTP (port 8000)

| Route | Requête | Réponses |
|---|---|---|
| `POST /upload` | multipart/form-data, champ `file` | `202 {"job_id": "..."}` · `400 {"error": ...}` si champ `file` absent · `5xx` si Floci indisponible |
| `GET /status/<job_id>` | — | `200` avec l'item DynamoDB complet · `404 {"error": ...}` si job inconnu |
| `GET /healthz` | — | `200 {"status": "ok", "version": "<APP_VERSION>"}` · `503 {"status": "error"}` si Floci injoignable |
| `GET /metrics` | — | `200`, format texte Prometheus |

Ordre imposé dans `POST /upload` : **1.** S3 `put_object` → **2.** DynamoDB `PENDING` → **3.** SQS `send_message` → **4.** réponse `202`.

## Gestion des erreurs du worker

| Cas | Décision |
|---|---|
| Succès | item `status=DONE` + stats, `delete_message`, `jobs_processed_total` +1 |
| Fichier S3 absent | item `status=FAILED` + `error`, `delete_message` (pas de retry), `jobs_failed_total` +1 |
| Message illisible | pas de suppression, `change_message_visibility(VisibilityTimeout=0)` pour un retry immédiat ; après 3 réceptions → `jobs-dlq`. `jobs_failed_total` +1. Le worker ne plante jamais. |

Réception : long polling `receive_message(WaitTimeSeconds=10, MaxNumberOfMessages=5)`. Arrêt propre sur `SIGTERM` (< 15 s).

## Métriques Prometheus

| Service | Port | Métriques |
|---|---|---|
| API | 8000 (`/metrics`) | `uploads_total` (Counter), `http_requests_total{route,code}` (Counter), `upload_bytes` (Histogram, 100 o → 10 Mo) |
| Worker | 9100 (`/metrics`) | `jobs_processed_total` (Counter), `jobs_failed_total` (Counter), `job_processing_seconds` (Histogram) |

## Configuration commune

| Variable | Défaut |
|---|---|
| `AWS_ENDPOINT_URL` | `http://floci:4566` |
| `AWS_DEFAULT_REGION` | `us-east-1` |
| `AWS_ACCESS_KEY_ID` / `AWS_SECRET_ACCESS_KEY` | `test` / `test` en compose (dev) ; Docker secrets en Swarm |
| `BUCKET_NAME` | `uploads` |
| `QUEUE_NAME` | `jobs` |
| `TABLE_NAME` | `results` |
| `APP_VERSION` | `dev` (API, passée au build par `ARG APP_VERSION`) |
| `METRICS_PORT` | `9100` (worker) |
| `SECRETS_DIR` | `/run/secrets` |

**Secrets** : Docker secrets `aws_access_key_id` et `aws_secret_access_key`, lus dans `/run/secrets/<nom>` par l'API, le worker et l'init. S'ils sont absents (mode compose), repli sur les variables d'environnement `AWS_ACCESS_KEY_ID` / `AWS_SECRET_ACCESS_KEY`. Aucun identifiant dans le code ni dans les logs.
