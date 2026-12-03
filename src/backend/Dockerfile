FROM golang:1.22-alpine AS deps
WORKDIR /app
COPY go.mod go.sum ./
RUN go mod download && go mod verify

FROM deps AS test
COPY . .
RUN go test -v ./...

FROM deps AS builder
ARG VERSION=0.0.1
COPY . .
RUN CGO_ENABLED=0 GOOS=linux go build -ldflags="-w -s" -o /app/backend ./cmd/api

FROM alpine:3.20 AS runtime
WORKDIR /opt/sandbox/backend

RUN apk add --no-cache ca-certificates \
    && addgroup -S sandbox-backend \
    && adduser -S sandbox-backend -G sandbox-backend

COPY --from=builder --chown=sandbox-backend:sandbox-backend /app/backend ./app

USER sandbox-backend
EXPOSE 8081
CMD ["./app"]