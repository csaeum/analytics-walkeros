# Dockerfile - walkerOS walker.js - START
#
# This file is part of analytics-walkeros.
#
# (c) Christian Säum <Christian.Saeum@Web-SEO-Consulting.eu> - Web-SEO-Consulting.eu
#
# This source file is subject to the GNU Affero General Public License v3
# that is bundled with this source code in the file LICENSE.

# Build stage: one bundle for all domains, nginx fills in the collector host per request.
FROM node:25-alpine AS builder
ARG WALKEROS_VERSION
WORKDIR /build
RUN npm init -y && npm install --save-dev @walkeros/cli@${WALKEROS_VERSION}
COPY flow.web.json ./
RUN npx walkeros bundle flow.web.json --flow web -o dist/walker.js \
  && grep -qF 'https://collector-host.invalid/collect' dist/walker.js

# Runtime stage: serves only walker.js and listens on 8080 as a non-root user.
FROM nginxinc/nginx-unprivileged:1.30.6-alpine3.24
# The base image lags behind Alpine security fixes, the scan in CI fails without this. It pins nginx to the old version
# in /etc/apk/world and adds dynamic modules (not loaded, not needed here) that depend on it, so `apk upgrade` alone keeps
# the vulnerable nginx: drop the modules, unpin nginx, then upgrade everything.
USER root
RUN apk del --no-cache nginx-module-geoip nginx-module-image-filter nginx-module-njs nginx-module-xslt \
  && apk add --no-cache --upgrade nginx \
  && apk upgrade --no-cache
COPY nginx.conf /etc/nginx/conf.d/default.conf
COPY --from=builder /build/dist/walker.js /usr/share/nginx/html/walker.js
USER 101
# Dockerfile - walkerOS walker.js - ENDE
