FROM python:3.12-slim

WORKDIR /app
COPY . .

# Never bake a service-account key (creds.json) into an image: anyone who can
# pull the image can read it. On GCP/AWS prefer the platform identity
# (Workload Identity, IAM roles) and no key file at all. For local runs,
# mount the key at runtime instead:
#   docker run -v "$PWD/creds.json:/secrets/creds.json:ro" \
#     -e GOOGLE_APPLICATION_CREDENTIALS=/secrets/creds.json my-image
# The .dockerignore next to this file keeps key files out of the build context.

RUN useradd --system --uid 10001 --no-create-home appuser
USER 10001

CMD ["python", "cloud_app.py"]
EXPOSE 8080
# Build the Docker image
