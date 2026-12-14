FROM eclipse-temurin:17-jdk-alpine AS build

WORKDIR /app
COPY . .
RUN ./mvnw -B package

FROM eclipse-temurin:17-jre-alpine
WORKDIR /app
COPY --from=build /app/target/app.jar app.jar
RUN addgroup -S -g 10001 app && adduser -S -u 10001 -G app app
USER 10001
CMD ["java", "-jar", "app.jar"]
EXPOSE 8080
# docker build -t spring-boot-app .
