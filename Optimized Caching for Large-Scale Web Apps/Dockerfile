# syntax=docker/dockerfile:1
FROM node:24-slim

WORKDIR /app
COPY package.json package-lock.json ./
# A BuildKit cache mount keeps npm's download cache between builds without
# storing it in the image (--cache-min no longer exists in npm).
RUN --mount=type=cache,target=/root/.npm npm ci --omit=dev

COPY . .
# Numeric UID of the image's built-in "node" user (lets Kubernetes verify runAsNonRoot)
USER 1000
CMD ["node", "server.js"]
EXPOSE 3000
# Build the Docker image
