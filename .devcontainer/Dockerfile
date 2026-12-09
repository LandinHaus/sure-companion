# A tool bump changes its version, URLs and checksums together; a base bump changes the tag and digest together.
FROM docker.io/library/debian:trixie-20261123-slim@sha256:8aa5a7bf5a1955bddbe7d74fcdd0b91ab30e74362a8b73af672b0481b35b44a0 AS tools

ARG TARGETARCH
ADD --checksum=sha256:e9f7ad767336661a22b4977e929bdb8fef3d3d1ddb630e0cace651058e762681 https://github.com/crate-ci/typos/releases/download/v1.53.0/typos-v1.53.0-x86_64-unknown-linux-musl.tar.gz /tmp/typos-amd64.tar.gz
ADD --checksum=sha256:836dc050ba38f728ec8ed35ecb6d47d2959a8a6a9f22003c2dac0e08e605f7e6 https://github.com/crate-ci/typos/releases/download/v1.53.0/typos-v1.53.0-aarch64-unknown-linux-musl.tar.gz /tmp/typos-arm64.tar.gz
ADD --checksum=sha256:8aca8db96f1b94770f1b0d72b6dddcb1ebb8123cb3712530b08cc387b349a3d8 https://github.com/rhysd/actionlint/releases/download/v1.7.12/actionlint_1.7.12_linux_amd64.tar.gz /tmp/actionlint-amd64.tar.gz
ADD --checksum=sha256:325e971b6ba9bfa504672e29be93c24981eeb1c07576d730e9f7c8805afff0c6 https://github.com/rhysd/actionlint/releases/download/v1.7.12/actionlint_1.7.12_linux_arm64.tar.gz /tmp/actionlint-arm64.tar.gz
RUN mkdir /out \
 && tar -xzf "/tmp/typos-${TARGETARCH}.tar.gz" -C /out ./typos \
 && tar -xzf "/tmp/actionlint-${TARGETARCH}.tar.gz" -C /out actionlint

FROM docker.io/library/debian:trixie-20261123-slim@sha256:8aa5a7bf5a1955bddbe7d74fcdd0b91ab30e74362a8b73af672b0481b35b44a0

# No git, gnupg or ssh here: commits happen on the host, and without gpgconf VS Code forwards no GPG agent.
COPY --from=tools /out/typos /out/actionlint /usr/local/bin/
RUN useradd --create-home --uid 1000 dev

USER dev
