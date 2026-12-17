FROM caddy:2-builder AS builder
ARG DNS_PLUGIN
RUN xcaddy build ${DNS_PLUGIN:+--with $DNS_PLUGIN}

FROM caddy:2
COPY --from=builder /usr/bin/caddy /usr/bin/caddy
