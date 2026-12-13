ARG POSTGRES_IMAGE=ghcr.io/cloudnative-pg/postgresql:17.7-system-trixie@sha256:08775f8bdeb112878b8f2ef63578c47959ee332fc9e076d5d6735a710c4500e2
FROM ${POSTGRES_IMAGE} AS runtime
USER root
RUN apt-get update && apt-get install -y --no-install-recommends --only-upgrade postgresql-17 \
    && rm -rf /var/lib/apt/lists/*

FROM runtime AS build
ARG TIMESCALE_VERSION=2.25.1
USER root
RUN apt-get update && apt-get install -y --no-install-recommends \
    build-essential ca-certificates cmake curl \
    "postgresql-server-dev-17=$(dpkg-query -W -f='${Version}' postgresql-17)"
WORKDIR /src
RUN curl --fail --silent --show-error --location --retry 3 \
    "https://codeload.github.com/timescale/timescaledb/tar.gz/refs/tags/${TIMESCALE_VERSION}" \
    -o /tmp/timescaledb.tar.gz \
    && tar -xzf /tmp/timescaledb.tar.gz --strip-components=1 \
    && ./bootstrap -DREGRESS_CHECKS=OFF -DTAP_CHECKS=OFF -DWARNINGS_AS_ERRORS=OFF \
       -DPG_CONFIG=/usr/lib/postgresql/17/bin/pg_config \
    && cmake --build build --parallel 2 \
    && DESTDIR=/stage cmake --install build \
    && find /stage -name 'timescaledb-tsl-*.so' | grep -q .

FROM runtime
COPY --from=build /stage/ /
USER 26
