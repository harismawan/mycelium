FROM docker.io/oven/bun:1 AS build
WORKDIR /app

# Install dependencies
COPY package.json bun.lock ./
COPY apps/web/package.json apps/web/
COPY apps/api/package.json apps/api/
COPY apps/mcp/package.json apps/mcp/
COPY packages/shared/package.json packages/shared/
RUN bun install --frozen-lockfile

# Build
COPY packages/shared/ packages/shared/
COPY apps/web/ apps/web/
RUN cd apps/web && bun run build

# Serve with Axle
FROM ghcr.io/harismawan/axle:0.1.5-standalone
COPY --from=build --chown=65532:65532 /app/apps/web/dist /var/www/html
COPY --chown=65532:65532 apps/web/axle.yaml /etc/axle/axle.yaml
EXPOSE 8080
