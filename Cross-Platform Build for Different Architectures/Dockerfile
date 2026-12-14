# The official alpine image is already multi-arch (amd64, arm64, arm/v7, ...);
# multiarch/alpine is unmaintained. Build for several platforms with:
#   docker buildx build --platform linux/amd64,linux/arm64 -t my-image .
FROM alpine:3.22

WORKDIR /app
COPY . .
RUN chmod +x run.sh build.sh

RUN adduser -D -u 10001 appuser
USER 10001

CMD ["sh", "run.sh"]
