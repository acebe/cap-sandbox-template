FROM mcr.microsoft.com/devcontainers/javascript-node:22-bookworm

USER root

RUN apt-get update \
    && apt-get install -y --no-install-recommends \
       curl \
       ca-certificates \
       git \
       jq \
       sqlite3 \
       wget \
       gnupg \
    && rm -rf /var/lib/apt/lists/*

USER node

RUN npm install -g @sap/cds-dk mbt typescript ts-node tsx