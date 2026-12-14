# Use a lightweight, supported base image (Python 3.9 is end of life).
# A Dockerfile must start with FROM; the old version ran RUN before FROM and
# then referenced an undefined "builder" stage, so it never built.
FROM python:3.12-slim

# Create a non-root user
RUN groupadd --system --gid 10001 appgroup \
    && useradd --system --uid 10001 --gid appgroup --no-create-home appuser

WORKDIR /app
COPY requirements.txt ./
RUN pip install --no-cache-dir -r requirements.txt

# Copy source code. Use COPY instead of ADD for copying files.
# Leave it owned by root so the app user can read but not modify its own code.
COPY . .

# Expose the application port (if applicable)
EXPOSE 5000

# Switch to the non-root user (numeric UID so Kubernetes can verify runAsNonRoot)
USER 10001

CMD ["python", "app.py"]
