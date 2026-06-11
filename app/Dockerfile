# ============================================================================
# Etapa 1: build (compila y empaqueta el jar ejecutable de Spring Boot)
# ============================================================================
FROM maven:3.9-eclipse-temurin-17 AS build
WORKDIR /build

# Cache de dependencias: primero el pom, luego el codigo
COPY pom.xml .
RUN mvn -B -q dependency:go-offline

COPY src ./src
RUN mvn -B -q clean package -DskipTests

# ============================================================================
# Etapa 2: runtime (imagen ligera solo con JRE y el jar)
# ============================================================================
FROM eclipse-temurin:17-jre
WORKDIR /app

# Usuario no root por seguridad
RUN useradd -r -u 1001 appuser
COPY --from=build /build/target/*.jar app.jar
USER appuser

EXPOSE 8080

# Healthcheck contra el endpoint de Actuator
HEALTHCHECK --interval=30s --timeout=3s --retries=3 \
  CMD wget -qO- http://localhost:8080/actuator/health | grep -q UP || exit 1

ENTRYPOINT ["java", "-jar", "app.jar"]
