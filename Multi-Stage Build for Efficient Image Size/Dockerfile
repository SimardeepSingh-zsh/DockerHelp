# Use a build stage for installing dependencies. Both stages use the same
# Alpine (musl) base: node_modules built on the Debian image can contain
# native binaries that do not run on Alpine.
FROM node:24-alpine AS build
WORKDIR /app
COPY package.json package-lock.json ./
RUN npm ci --omit=dev

# Use a separate stage for the final runtime
FROM node:24-alpine
ENV NODE_ENV=production
WORKDIR /app
COPY --from=build /app/node_modules ./node_modules
COPY . .
# Numeric UID of the image's built-in "node" user (lets Kubernetes verify runAsNonRoot)
USER 1000
CMD ["node", "index.js"]
EXPOSE 3000
# This Dockerfile uses a multi-stage build to first install dependencies in a separate stage and then copy only the necessary files into the final image. This reduces the final image size and improves security by not including unnecessary build tools.
