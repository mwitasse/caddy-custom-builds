# syntax=docker/dockerfile:1

# Caddy version pinned literally in the FROM tags below for Dependabot;
# propagated from caddy-cloudflare/Dockerfile by update-caddy-version.yml.
#
# Builder runs natively on the runner and cross-compiles for each target platform
FROM --platform=$BUILDPLATFORM caddy:2.11.9-builder AS builder

ARG TARGETOS
ARG TARGETARCH
ARG TARGETVARIANT

ENV CGO_ENABLED=0 \
    GOPROXY=https://proxy.golang.org|direct

RUN GOOS=${TARGETOS} GOARCH=${TARGETARCH} GOARM=${TARGETVARIANT#v} \
    xcaddy build \
    --with github.com/caddy-dns/netcup \
    --with github.com/caddy-dns/duckdns \
    --with github.com/lucaslorentz/caddy-docker-proxy/v2 \
    --with github.com/mholt/caddy-l4 \
    --with github.com/porech/caddy-maxmind-geolocation \
    --with github.com/caddyserver/replace-response

FROM caddy:2.11.9

COPY --from=builder /usr/bin/caddy /usr/bin/caddy

# Verify the custom binary works and show loaded plugins
RUN caddy version > /tmp/caddy-version.txt && \
    caddy list-modules --versions > /tmp/caddy-modules.txt && \
    echo "Build completed at $(date)" > /tmp/caddy-build.txt

CMD ["caddy", "docker-proxy"]