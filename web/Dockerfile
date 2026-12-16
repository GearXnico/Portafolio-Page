# Production image for the site: Caddy with the web build (deploy/compose.prod.yml).
# It needs the extra `deploy` build context with the Caddyfile:
#   docker build --build-context deploy=deploy web

# 1. Static build of the page.
FROM node:24-alpine AS build

WORKDIR /code
COPY package.json package-lock.json .npmrc ./
RUN npm ci
COPY . .
RUN npm run build

# 2. Caddy 2.11.9 rebuilt with the current Go 1.27 and patched golang.org/x/net and
# klauspost/compress: the official 2.11.9 binary predates their security fixes (.trivyignore
# history). Drop this stage once a Caddy release ships them.
FROM caddy:2.11-builder-alpine AS caddy
RUN XCADDY_SETCAP=0 xcaddy build v2.11.9 \
    --replace golang.org/x/net=golang.org/x/net@v0.64.0 \
    --replace github.com/klauspost/compress=github.com/klauspost/compress@v1.20.2

# 3. Final image: Caddy, the page and the Caddyfile, without Node or npm.
FROM caddy:2.11-alpine
COPY --from=caddy /usr/bin/caddy /usr/bin/caddy

# The rebuilt binary has no permission to bind ports 80 and 443 (XCADDY_SETCAP=0): Docker already
# allows binding them, and the container runs with no capabilities. /data and /config hold the
# certificates. `apk upgrade` picks up Alpine security fixes released after the base image.
RUN apk upgrade --no-cache \
    && adduser -S -D -H -u 10002 caddy \
    && chown caddy /data /config

COPY --from=deploy Caddyfile /etc/caddy/Caddyfile
COPY --from=build /code/dist /srv/web

USER caddy
