FROM node:24-slim

WORKDIR /app
COPY . .
ENV PORT=8080
# The official Node images include an unprivileged "node" user
# Numeric UID of the image's built-in "node" user (lets Kubernetes verify runAsNonRoot)
USER 1000
CMD ["node", "server.js"]
EXPOSE 8080

# Build the Docker image
# docker build -t my-node-app .
# Run the Docker container with an environment variable
# docker run -p 8080:3000 -e PORT=3000 my-node-app
# Access the application in your browser at http://localhost:8080
# Pass secrets the same way at runtime (-e or --env-file); never with ENV in this file.
