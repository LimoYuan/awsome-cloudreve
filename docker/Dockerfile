FROM debian:bookworm-slim

ARG VERSION=dev
ARG REVISION=unknown

LABEL org.opencontainers.image.title="cloudreve-mts" \
      org.opencontainers.image.description="Cloudreve media transcode and workflow plugin" \
      org.opencontainers.image.source="https://github.com/LimoYuan/awsome-cloudreve" \
      org.opencontainers.image.version="${VERSION}" \
      org.opencontainers.image.revision="${REVISION}"

RUN apt-get update \
    && apt-get install -y --no-install-recommends ca-certificates curl ffmpeg fonts-noto-cjk \
    && rm -rf /var/lib/apt/lists/*

WORKDIR /opt/cloudreve-plugins/cr4mts
COPY context/opt/cloudreve-plugins/cr4mts/bin/mts /opt/cloudreve-plugins/cr4mts/bin/mts
COPY context/opt/cloudreve-plugins/cr4mts/conf/mts.toml.example /opt/cloudreve-plugins/cr4mts/conf/mts.toml.example
COPY context/opt/cloudreve-plugins/cr4mts/conf/cli_help.txt /opt/cloudreve-plugins/cr4mts/conf/cli_help.txt
COPY docker/mts.docker.toml /opt/cloudreve-plugins/cr4mts/conf/mts.toml
RUN useradd --system --uid 10001 --home-dir /opt/cloudreve-plugins/cr4mts --shell /usr/sbin/nologin mts \
    && mkdir -p /opt/cloudreve-plugins/cr4mts/logs /opt/cloudreve-plugins/cr4mts/work \
    && chown -R mts:mts /opt/cloudreve-plugins/cr4mts \
    && chmod 0755 /opt/cloudreve-plugins/cr4mts/bin/mts

USER 10001
HEALTHCHECK --interval=30s --timeout=5s --start-period=10s --retries=3 \
  CMD curl -fsS http://127.0.0.1:8787/api/v4/cr4mts/healthz || exit 1

VOLUME ["/opt/cloudreve-plugins/cr4mts/logs", "/opt/cloudreve-plugins/cr4mts/work"]
EXPOSE 8787
ENTRYPOINT ["/opt/cloudreve-plugins/cr4mts/bin/mts", "serve"]
CMD ["--config", "/opt/cloudreve-plugins/cr4mts/conf/mts.toml"]
