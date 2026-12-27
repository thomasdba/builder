from docker.io/vaultwarden/server:latest-alpine as builder
run rm -fr /web-vault

FROM scratch
COPY --from=builder / /
VOLUME /data
EXPOSE 80

WORKDIR /

HEALTHCHECK --interval=60s --timeout=10s CMD ["/healthcheck.sh"]

CMD ["/start.sh"]
