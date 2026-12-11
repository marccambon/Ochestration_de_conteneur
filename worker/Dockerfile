# syntax=docker/dockerfile:1
# TODO(worker): transformer ce Dockerfile en build multi-stage :
#   - stage `builder` : venv /opt/venv + requirements.txt (pip --no-cache-dir) ;
#   - stage final `python:3.12.16-slim-trixie` : uniquement /opt/venv et worker.py ;
#   - utilisateur non-root d'UID fixe 10001 ;
#   - HEALTHCHECK : le serveur de métriques répond sur http://127.0.0.1:9100/metrics.
#   Doc : https://docs.docker.com/build/building/multi-stage/

FROM python:3.12.16-trixie AS builder

RUN python -m venv /opt/venv 
COPY requirements.txt /tmp/requirements.txt
RUN /opt/venv/bin/pip install --no-cache-dir -r /tmp/requirements.txt


FROM python:3.12.16-slim-trixie

ENV PATH="/opt/venv/bin:$PATH" \
    PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1
RUN groupadd --gid 10001 worker \
&& useradd --uid 10001 --gid 10001 --no-create-home --shell /usr/sbin/nologin worker
WORKDIR /app

COPY --from=builder /opt/venv /opt/venv
COPY worker.py .

USER 10001
EXPOSE 9100

HEALTHCHECK --interval=30s --timeout=5s --start-period=15s --retries=3 \
  CMD ["python", "-c", "import urllib.request as u; u.build_opener(u.ProxyHandler({})).open('http://127.0.0.1:9100/metrics', timeout=3)"]


CMD ["python", "worker.py"]
