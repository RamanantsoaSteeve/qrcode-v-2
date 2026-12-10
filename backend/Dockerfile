# Étape 1 : Compilation native GraalVM (alignée sur <java.version>21</java.version> du pom.xml)
FROM ghcr.io/graalvm/native-image-community:21-ol9 AS build
WORKDIR /app

# Limite la mémoire JVM de Maven / native-image si besoin (à ajuster selon la RAM dispo)
ENV JAVA_TOOL_OPTIONS="-Xmx3g"

COPY pom.xml mvnw .
COPY .mvn .mvn
RUN chmod +x mvnw
RUN ./mvnw dependency:go-offline -B

COPY src ./src
RUN ./mvnw -Pnative native:compile -DskipTests -B

# Étape 2 : Image finale légère pour Render
FROM debian:bookworm-slim
WORKDIR /app

RUN apt-get update && apt-get install -y --no-install-recommends ca-certificates && rm -rf /var/lib/apt/lists/* \
    && useradd -m appuser

COPY --from=build /app/target/demo ./demo
RUN chown appuser:appuser /app/demo
USER appuser

EXPOSE 8080
# Utilise $PORT si défini par Render, sinon 8080 par défaut
ENTRYPOINT ["sh", "-c", "exec ./demo --server.port=${PORT:-${SERVER_PORT:-8080}}"]
