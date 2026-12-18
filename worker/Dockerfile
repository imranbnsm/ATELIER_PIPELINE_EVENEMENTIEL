# syntax=docker/dockerfile:1
# TODO(worker): transformer ce Dockerfile en build multi-stage :
#   - stage `builder` : venv /opt/venv + requirements.txt (pip --no-cache-dir) ;
#   - stage final `python:3.12.16-slim-trixie` : uniquement /opt/venv et worker.py ;
#   - utilisateur non-root d'UID fixe 10001 ;
#   - HEALTHCHECK : le serveur de métriques répond sur http://127.0.0.1:9100/metrics.
#   Doc : https://docs.docker.com/build/building/multi-stage/
# syntax=docker/dockerfile:1

# ---- Stage 1 : builder (venv + dépendances) ----
FROM python:3.12.16-trixie AS builder
WORKDIR /app
RUN python -m venv /opt/venv
ENV PATH="/opt/venv/bin:$PATH"
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt

# ---- Stage 2 : image finale minimale, non-root ----
FROM python:3.12.16-slim-trixie
ENV PATH="/opt/venv/bin:$PATH" \
    PYTHONUNBUFFERED=1 \
    PYTHONDONTWRITEBYTECODE=1
COPY --from=builder /opt/venv /opt/venv
WORKDIR /app
COPY worker.py .
RUN useradd --uid 10001 --no-create-home --shell /usr/sbin/nologin worker
USER 10001
EXPOSE 9100
HEALTHCHECK --interval=10s --timeout=3s --start-period=10s --retries=3 \
  CMD ["python", "-c", "import urllib.request; urllib.request.urlopen('http://127.0.0.1:9100/metrics', timeout=2)"]
CMD ["python", "worker.py"]

