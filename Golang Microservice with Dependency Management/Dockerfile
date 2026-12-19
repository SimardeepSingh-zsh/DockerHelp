# Go 1.21 is no longer supported; use a current release
FROM golang:1.27-alpine AS build

WORKDIR /app
# Download modules first so they are cached between code changes.
# (go mod tidy rewrites go.mod during the build; download only reads it.)
COPY go.mod go.sum* ./
RUN go mod download
COPY . .
# Static binary so it runs on a minimal base image
RUN CGO_ENABLED=0 go build -trimpath -ldflags="-s -w" -o app

# Distroless static image: no shell or package manager, runs as UID 65532
FROM gcr.io/distroless/static-debian12:nonroot
WORKDIR /app
COPY --from=build /app/app .
CMD ["./app"]
EXPOSE 8080
# Build the Docker image
