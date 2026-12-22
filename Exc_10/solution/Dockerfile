# Stage 1: build the application
FROM golang:1.27.5-alpine AS builder
WORKDIR /app
COPY . .
RUN sh ./scripts/build-application.sh

# Stage 2: small runtime image that only contains the binary
FROM alpine:3.24
WORKDIR /app
COPY --from=builder /app/ordersystem ./ordersystem
EXPOSE 3000
CMD ["./ordersystem"]
