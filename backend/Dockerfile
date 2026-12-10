# Étape 1 : Compilation native GraalVM (Spring Boot 3.5.14 / Java 21 / artifactId: demo)
FROM ghcr.io/graalvm/native-image-community:21-ol9 AS build
WORKDIR /app

ENV LANG=C.UTF-8 \
    LC_ALL=C.UTF-8 \
    JAVA_TOOL_OPTIONS="-Xmx3g"

RUN microdnf install -y maven && microdnf clean all

COPY pom.xml .
COPY src ./src
RUN mvn -Pnative native:compile -DskipTests -B

# Étape 2 : Image finale légère pour Render
FROM debian:bookworm-slim
WORKDIR /app

ENV LANG=C.UTF-8 \
    LC_ALL=C.UTF-8

RUN apt-get update && apt-get install -y --no-install-recommends ca-certificates && rm -rf /var/lib/apt/lists/* \
    && useradd -m appuser

COPY --from=build /app/target/demo ./demo
RUN chown appuser:appuser /app/demo
USER appuser

EXPOSE 8080
ENTRYPOINT ["sh", "-c", "exec ./demo --server.port=${PORT:-${SERVER_PORT:-8080}}"]
