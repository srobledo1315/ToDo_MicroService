# Stage 1: Build the Go binary
FROM golang:1.18-alpine AS builder

WORKDIR /app

# Copy the source code
COPY . .

# Initialize modules, resolve dependencies, and build
RUN go mod init github.com/bortizf/microservice-app-example/auth-api || true && \
    go mod tidy && \
    CGO_ENABLED=0 GOOS=linux go build -o auth-api .

# Stage 2: Minimal runtime image
FROM alpine:3.18

WORKDIR /app

# Copy binary from builder stage
COPY --from=builder /app/auth-api .

# Default environment variables
ENV AUTH_API_PORT=8000
ENV USERS_API_ADDRESS=http://users-api:8083
ENV JWT_SECRET=PRFT

EXPOSE 8000

CMD ["./auth-api"]
