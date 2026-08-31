FROM node:26-bookworm-slim

ARG PNPM_VERSION=11.21.0
ARG TARGETARCH

RUN mkdir /home/downloads

RUN apt-get update && \
apt-get install -y --no-install-recommends ca-certificates wget make ripgrep git libc6 && \
rm -rf /var/lib/apt/lists/*

RUN if [ "$TARGETARCH" = "amd64" ]; then \
        echo "Installing pnpm for amd64" && \
        wget -O /home/downloads/pnpm.tar.gz https://github.com/pnpm/pnpm/releases/download/v${PNPM_VERSION}/pnpm-linux-x64.tar.gz; \
    elif [ "$TARGETARCH" = "arm64" ]; then \
        echo "Installing pnpm for arm64" && \
        wget -O /home/downloads/pnpm.tar.gz https://github.com/pnpm/pnpm/releases/download/v${PNPM_VERSION}/pnpm-linux-arm64.tar.gz; \
    fi

## install pnpm
## Use github releases binaries instead of a `.sh` script from pnpm.io
RUN mkdir -p /usr/local/share/pnpm &&\
tar -xzf /home/downloads/pnpm.tar.gz -C /usr/local/share/pnpm &&\
ln -s /usr/local/share/pnpm/pnpm /usr/local/bin/pnpm &&\
chmod +x /usr/local/bin/pnpm

# Cleanup downloads
RUN rm -rf /home/downloads

RUN adduser --disabled-password developer
USER developer

ENV PNPM_STORE="/home/developer/share/.pnpm-store"

RUN mkdir -p $PNPM_STORE
RUN pnpm config set store-dir $PNPM_STORE

#&&\
#   pnpm config --global set trustPolicy "no-downgrade"
