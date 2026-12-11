# syntax=docker/dockerfile:1
# TODO(api): transformer ce Dockerfile en build multi-stage :
#   - stage `builder` : crée un venv dans /opt/venv et y installe requirements.txt (pip --no-cache-dir) ;
#   - stage final `python:3.12.16-slim-trixie` : copie uniquement /opt/venv et app.py ;
#   - utilisateur non-root d'UID fixe 10001 ; HEALTHCHECK sur http://127.0.0.1:8000/healthz ;
#   - ARG/ENV APP_VERSION (affichée par /healthz, utile pour le rolling update).
#   Doc : https://docs.docker.com/build/building/multi-stage/
FROM python:3.12.16-slim-trixie AS builder
RUN python -m venv /opt/venv
COPY requirements.txt .
RUN /opt/venv/bin/pip install --no-cache-dir -r requirements.txt

FROM python:3.12.16-slim-trixie
ARG APP_VERSION=1.0.0
ENV APP_VERSION=$APP_VERSION PATH=/opt/venv/bin:$PATH
WORKDIR /app
COPY --from=builder /opt/venv /opt/venv
COPY app.py .
USER 10001
EXPOSE 8000
HEALTHCHECK --interval=10s --timeout=3s --start-period=5s CMD ["python", "-c", "import urllib.request; urllib.request.urlopen('http://127.0.0.1:8000/healthz', timeout=2)"]
CMD ["gunicorn", "--bind", "0.0.0.0:8000", "--workers", "1", "--threads", "4", "--access-logfile", "-", "app:app"]
