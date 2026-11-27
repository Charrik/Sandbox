FROM node:16.20.0-alpine3.18 AS builder
ARG VERSION="0.0.1"
WORKDIR /app

COPY package.json package-lock.json ./
RUN npm ci

COPY . .
ENV NODE_ENV=production
RUN npm run build -- --dest "/app/build/frontend-${VERSION}/site"

FROM node:16.20.0-alpine3.18 AS runtime
ARG VERSION="0.0.1"
WORKDIR /opt/sandbox/frontend

RUN addgroup -S sandbox-frontend \
    && adduser -S sandbox-frontend -G sandbox-frontend \
    && npm install -g http-server@14.1.1 \
    && npm cache clean --force

COPY --from=builder --chown=sandbox-frontend:sandbox-frontend /app/build/frontend-${VERSION}/site ./site

USER sandbox-frontend
EXPOSE 8888
CMD ["http-server", "./site", "-p", "8888", "--proxy", "http://backend:8081"]