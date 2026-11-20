# CortexOnyx landing page — hardened static container
# Prepared 19 Nov 2026. NOT deployed. Deployment happens in a planned session on Em's go.
#
# Base image: official NGINX unprivileged (runs as uid 101, never root), pinned version.
# Deploy note, 19 Nov 2026: the 1.31.9 and 1.30.7 builds of this image family were not
# yet published on Docker Hub on deploy night. The newest published build was 1.31.7,
# verified by digest sha256:4469a6d5d701ca7a16b92b3cd66163a77c902bb120eb81c9959f0c40ad6e46ee.
# Bump to 1.31.9 as soon as that build is published.
FROM nginxinc/nginx-unprivileged:1.31.7-alpine-perl

# Remove the default site content and config the image ships with
USER root
RUN rm -rf /usr/share/nginx/html/* /etc/nginx/conf.d/default.conf
USER nginx

# Hardened server config (see nginx.conf in this package)
COPY nginx.conf /etc/nginx/conf.d/cortexonyx.conf

# The exported static page and its library file.
# Deploy fix, 19 Nov 2026: the export packed the Three.js library as a data blob
# inside the page, which browsers refuse to run as a script. The library now ships
# as a real file beside the page, three.min.js, and the page loads it normally.
COPY --chown=nginx:nginx site/ /usr/share/nginx/html/

EXPOSE 8080

# Busybox wget ships with the alpine base; used only for the local health probe
HEALTHCHECK --interval=30s --timeout=3s --start-period=5s --retries=3 \
  CMD wget -q -O /dev/null http://127.0.0.1:8080/healthz || exit 1
