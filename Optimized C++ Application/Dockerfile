# Build and run on the same libc: a binary built in gcc:latest (glibc) does
# not start on Alpine (musl), which is why the old version failed with
# "not found".
FROM alpine:3.22 AS build

RUN apk add --no-cache g++
WORKDIR /app
COPY . .
RUN g++ -O2 -o app main.cpp

FROM alpine:3.22
RUN apk add --no-cache libstdc++ && adduser -D -u 10001 appuser
WORKDIR /app
COPY --from=build /app/app .
USER 10001
CMD ["./app"]
EXPOSE 8080
