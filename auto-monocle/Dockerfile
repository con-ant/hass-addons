ARG BUILD_FROM
FROM ${BUILD_FROM}

# Labels
LABEL maintainer="con-ant"
LABEL org.opencontainers.image.title="Auto-Monocle for Home Assistant"
LABEL org.opencontainers.image.description="Auto-discover HA cameras and expose to Alexa via Monocle Gateway"
LABEL org.opencontainers.image.source="https://github.com/con-ant/hass-addons"
LABEL org.opencontainers.image.licenses="MIT"

# Install dependencies
RUN apk add --no-cache \
    bash \
    curl \
    jq \
    openjdk11-jre-headless \
    ca-certificates \
    && update-ca-certificates \
    && pip3 install --no-cache-dir requests

# Download Monocle Gateway v0.0.6 with SHA-256 verification
ARG BUILD_ARCH
RUN mkdir -p /opt/monocle /etc/monocle && \
    chmod 700 /etc/monocle && \
    case "${BUILD_ARCH}" in \
        amd64) \
            MONOCLE_ARCH="alpine-x64" ; \
            MONOCLE_SHA256="420a6e33abd7f9e08421214294493698ed29cdbd9ee44ad19ddb20c3b100d2c8" ;; \
        aarch64) \
            MONOCLE_ARCH="alpine-arm64" ; \
            MONOCLE_SHA256="0505c6fd33111b1cd3e7224ae01628652decec3d76e01584fe584619c65d026a" ;; \
        *) echo "Unsupported BUILD_ARCH: ${BUILD_ARCH}" >&2; exit 1 ;; \
    esac && \
    curl -fsSL "https://files.monoclecam.com/monocle-gateway/linux/monocle-gateway-${MONOCLE_ARCH}-v0.0.6.tar.gz" -o /tmp/monocle.tar.gz && \
    echo "${MONOCLE_SHA256}  /tmp/monocle.tar.gz" | sha256sum -c - && \
    tar -xzf /tmp/monocle.tar.gz -C /opt/monocle && \
    rm /tmp/monocle.tar.gz && \
    chmod +x /opt/monocle/monocle-gateway

# Copy scripts
COPY discover_cameras.py /opt/monocle/
COPY run.sh /opt/monocle/
RUN chmod +x /opt/monocle/run.sh

WORKDIR /opt/monocle

CMD ["/opt/monocle/run.sh"]
