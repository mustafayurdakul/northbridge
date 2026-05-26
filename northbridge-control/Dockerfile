FROM docker.io/headscale/headscale:0.26.1 AS upstream

FROM docker.io/headscale/headscale:0.26.1
COPY --from=upstream /ko-app/headscale /ko-app/northbridge-control
ENTRYPOINT ["/ko-app/northbridge-control"]
