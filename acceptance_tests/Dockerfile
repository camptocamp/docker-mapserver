FROM ubuntu:26.04 AS base-all
LABEL org.opencontainers.image.authors="Camptocamp <info@camptocamp.com>"
SHELL ["/bin/bash", "-o", "pipefail", "-cux"]

RUN --mount=type=cache,target=/var/lib/apt/lists \
    --mount=type=cache,target=/var/cache,sharing=locked \
    apt-get update \
    && apt-get upgrade --assume-yes \
    && apt-get install --assume-yes --no-install-recommends python3-pip python3-venv libpq-dev

# Used to convert the locked packages by poetry to pip requirements format
# We don't directly use `poetry install` because it force to use a virtual environment.
FROM base-all AS poetry

# Install Poetry in a dedicated virtual environment to not conflict with the
# Python packages provided by the distribution (e.g. python3-packaging cannot
# be uninstalled by pip because it has no RECORD file).
RUN python3 -m venv /venv
ENV PATH=/venv/bin:$PATH

# Install Poetry
WORKDIR /tmp
COPY requirements.txt ./
RUN --mount=type=cache,target=/root/.cache \
    python3 -m pip install --disable-pip-version-check --requirement=requirements.txt

# Do the conversion
COPY poetry.lock pyproject.toml ./
RUN poetry export --output=requirements.txt

# Base, the biggest thing is to install the Python packages
FROM base-all AS base

RUN --mount=type=cache,target=/var/lib/apt/lists \
    --mount=type=cache,target=/var/cache,sharing=locked \
    --mount=type=cache,target=/root/.cache \
    apt-get update \
    && apt-get install --assume-yes --no-install-recommends python3-pip python3-venv python3-dev gcc

# The tests are installed in a dedicated virtual environment, same reason as above.
RUN python3 -m venv /venv
ENV PATH=/venv/bin:$PATH

WORKDIR /tmp

RUN --mount=type=cache,target=/root/.cache \
    --mount=type=bind,from=poetry,source=/tmp,target=/poetry \
    python3 -m pip install --disable-pip-version-check --no-deps --requirement=/poetry/requirements.txt

WORKDIR /acceptance_tests
COPY . ./

CMD ["tail", "-f", "/dev/null"]

ENV C2C_REQUESTS_DEFAULT_TIMEOUT=10

# Run as the www-data user instead of root (Trivy DS-0002), the services of the
# docker-compose file already override the user (12311 / www-data)
USER www-data
