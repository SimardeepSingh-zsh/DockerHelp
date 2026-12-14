FROM python:3.12-slim

WORKDIR /app
COPY . .

RUN useradd --system --uid 10001 --no-create-home appuser
USER 10001

CMD ["python", "service.py"]

EXPOSE 5000
# This Dockerfile sets up a Python environment for a microservice.
