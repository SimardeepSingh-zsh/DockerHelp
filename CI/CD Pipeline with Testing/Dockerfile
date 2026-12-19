FROM node:24-slim

WORKDIR /app
COPY package.json package-lock.json ./
# npm ci installs exactly what the lockfile says (npm install may change it)
RUN npm ci

COPY . .
# Run the tests during the build, then drop devDependencies from the image
RUN npm test && npm prune --omit=dev

ENV NODE_ENV=production
# The official Node images include an unprivileged "node" user
# Numeric UID of the image's built-in "node" user (lets Kubernetes verify runAsNonRoot)
USER 1000

CMD ["node", "server.js"]
EXPOSE 3000

# This Dockerfile sets up a Node.js application in a container.
# It installs dependencies, runs tests, and starts the server.
# This Dockerfile sets up a Node.js application with the following steps:
# 1. Use the official Node.js 24 LTS image as the base image (Node 20 is end of life).
# 2. Install the locked dependencies and run the tests during the build.
# 3. Remove devDependencies and start the server as a non-root user.
