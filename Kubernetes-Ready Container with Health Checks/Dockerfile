FROM python:3.12-slim

WORKDIR /app
COPY requirements.txt ./
RUN pip install --no-cache-dir -r requirements.txt

COPY . .
RUN useradd --system --uid 10001 --no-create-home appuser
USER 10001

# The slim image has no curl, so use Python for the health check.
HEALTHCHECK --interval=30s --timeout=10s --retries=3 \
  CMD ["python", "-c", "import urllib.request; urllib.request.urlopen('http://localhost:5000/health', timeout=5)"]

CMD ["python", "app.py"]
EXPOSE 5000
# This Dockerfile sets up a Python application with health checks for Kubernetes readiness.
# Note: Kubernetes ignores HEALTHCHECK; define livenessProbe/readinessProbe on /health too.
