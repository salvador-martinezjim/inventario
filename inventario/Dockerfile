FROM gradle:8.10-jdk17 AS build
WORKDIR /app
COPY . .
RUN gradlew build -x test --no-daemon
RUN sed -i 's/\r$//' gradlew && cmod +x gradlew

#etapa 2 imagen ligera de runtime (production)
FROM eclipse-temurin:17-jre-alpine
WORKDIR /app

COPY --from=build /app/build/libs/*.jar app.jar
EXPOSE 8080
ENTRYPOINT ["java", "-jar", "app.jar"]