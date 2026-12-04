# syntax=docker/dockerfile:1

# The Caddy version is pinned literally in the FROM tags below (not via an ARG
# variable) so Dependabot can track it; both tags must stay on the same
# version: the -builder image bakes in the CADDY_VERSION env variable that
# tells xcaddy which Caddy version to compile. This file is the canonical
# source: Dependabot bumps it and update-caddy-version.yml propagates the
# version to the sibling Dockerfiles.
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
    --with github.com/caddy-dns/cloudflare \
    --with github.com/WeidiDeng/caddy-cloudflare-ip

FROM caddy:2.11.9

COPY --from=builder /usr/bin/caddy /usr/bin/caddy

# Verify the custom binary works and show loaded plugins
RUN caddy version > /tmp/caddy-version.txt && \
    caddy list-modules --versions > /tmp/caddy-modules.txt && \
    echo "Build completed at $(date)" > /tmp/caddy-build.txt