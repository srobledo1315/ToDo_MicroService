# Stage 1: Build the jar using Maven and Java 17 (to avoid SSL TLS 1.2/1.3 handshake issues on old Java 8 JVMs)
FROM maven:3.9-eclipse-temurin-17-alpine AS builder

WORKDIR /app

# Copy the pom and sources
COPY . .

# Run maven build targeting Java 1.8
RUN mvn clean package -DskipTests

# Stage 2: Runtime image using Java 8 JRE
FROM eclipse-temurin:8-jre-alpine

WORKDIR /app

# Copy the generated JAR from builder
COPY --from=builder /app/target/users-api-0.0.1-SNAPSHOT.jar app.jar

# Environment variables
ENV JWT_SECRET=PRFT
ENV SERVER_PORT=8083

EXPOSE 8083

CMD ["java", "-jar", "app.jar"]
