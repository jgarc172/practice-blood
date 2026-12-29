FROM mcr.microsoft.com/devcontainers/base:ubuntu-24.04

ARG BLOOD_VERSION=0.0.26

USER root
RUN apt-get update \
    && apt-get install -y --no-install-recommends ca-certificates clang curl \
    && rm -rf /var/lib/apt/lists/*

USER vscode
RUN curl -fsSL https://raw.githubusercontent.com/anomalyco/blood/HEAD/tools/install/install.sh \
        -o /tmp/install-blood.sh \
    && sh /tmp/install-blood.sh --version "${BLOOD_VERSION}" \
    && rm /tmp/install-blood.sh

ENV PATH="/home/vscode/.blood/bin:${PATH}"
