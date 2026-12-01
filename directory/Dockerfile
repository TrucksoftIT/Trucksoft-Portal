# TruckSoft Apps directory: one static page served by Caddy.
# No Node, no database, no server-side code.
FROM caddy:2.11.9-alpine

# The stock binary carries a "bind low ports" file capability. We listen on
# 8080 and drop every capability at run time, so remove it (otherwise the
# binary refuses to start under cap_drop: ALL). Then add a non-root user and
# give it the two folders Caddy writes to.
RUN setcap -r /usr/bin/caddy \
 && addgroup -S -g 10001 directory \
 && adduser -S -D -H -u 10001 -G directory directory \
 && mkdir -p /data/caddy /config/caddy \
 && chown -R 10001:10001 /data /config

COPY Caddyfile /etc/caddy/Caddyfile
COPY site/ /srv/

USER 10001:10001
EXPOSE 8080
