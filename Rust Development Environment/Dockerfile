# Pin the toolchain line instead of "latest" for reproducible builds
FROM rust:1-bookworm

WORKDIR /app
COPY . .
RUN cargo build --release

CMD ["./target/release/app"]
# Expose the port the app runs on
EXPOSE 8080
# For production, copy target/release/app into a slim runtime image
# (e.g. debian:bookworm-slim) in a second stage.
