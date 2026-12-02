FROM debian:13-slim@sha256:8aa5a7bf5a1955bddbe7d74fcdd0b91ab30e74362a8b73af672b0481b35b44a0
RUN apt-get update \
 && DEBIAN_FRONTEND=noninteractive apt-get install -y --no-install-recommends unbound \
 && rm -rf /var/lib/apt/lists/*
COPY unbound.conf /etc/unbound/unbound.conf
RUN unbound-checkconf /etc/unbound/unbound.conf
EXPOSE 53/udp 53/tcp
# The container resolves through its own Unbound, so that the healthcheck in
# compose.yaml can ask it with getent.
CMD ["sh", "-c", "echo \"nameserver 127.0.0.1\" > /etc/resolv.conf && unbound -V | head -n 1 && exec unbound -d -c /etc/unbound/unbound.conf"]
