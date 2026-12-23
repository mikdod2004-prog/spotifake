FROM maven:3.9.9-eclipse-temurin-21 AS build

WORKDIR /workspace

COPY pom.xml .
RUN mvn -B dependency:go-offline

COPY src ./src
RUN mvn -B package -DskipTests

FROM eclipse-temurin:21-jre

WORKDIR /app
RUN mkdir -p uploads/songs uploads/pfp uploads/images \
    && chown -R 10001:10001 /app

COPY --from=build --chown=10001:10001 /workspace/target/spotifake-0.0.1-SNAPSHOT.jar /app/app.jar

USER 10001

ENV SPRING_CONFIG_IMPORT=optional:file:.env[.properties]

EXPOSE 8080
VOLUME ["/app/uploads"]

ENTRYPOINT ["java", "-jar", "/app/app.jar"]
