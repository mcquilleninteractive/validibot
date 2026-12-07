# Base image pinned by digest for reproducible, tamper-evident builds (OSSF
# Scorecard Pinned-Dependencies). Dependabot's docker ecosystem bumps the
# digest+tag together so the base still receives security patches.
FROM ghcr.io/astral-sh/uv:python3.14-trixie-slim@sha256:5a81133c178ad30d16e45cf046d3ae4f28ca050d2858cdee8dd2a7b4cc83024e
COPY --from=ghcr.io/astral-sh/uv:0.13.12@sha256:9a080616fc96583cc7014041433121eec66b0e00d255a25b4d9ba81397716fbb /uv /uvx /usr/local/bin/
RUN python -m pip install --no-cache-dir --no-deps "pip @ https://files.pythonhosted.org/packages/07/25/ee8c38ae72d66b844ce8eb9711ba905dba21ca1a8a0c960057c41cd23337/pip-26.3-py3-none-any.whl#sha256=f3b60b20ffaadd4415ed7957212a38ac63fa4c5fa375bd0f4a797777940fad13"

ENV PYTHONDONTWRITEBYTECODE=1 \
    PYTHONUNBUFFERED=1 \
    UV_COMPILE_BYTECODE=1 \
    UV_LINK_MODE=copy \
    UV_PYTHON_DOWNLOADS=1 \
    PATH="/root/.local/bin:${PATH}"

ARG APP_HOME=/app
ARG VALIDIBOT_COMMERCIAL_PACKAGE=""

WORKDIR ${APP_HOME}

# System deps for psycopg and tooling
RUN apt-get update && apt-get install -y --no-install-recommends \
    ca-certificates \
    build-essential \
    libpq-dev \
    git \
    chromium \
    chromium-driver \
    fonts-liberation \
    # Translations dependencies
    gettext \
    # entrypoint
    wait-for-it \
    postgresql-client \
    curl \
    sudo \
    # gosu for dropping privileges after Docker socket setup
    gosu \
    && rm -rf /var/lib/apt/lists/*


# Copy dependency files first for better caching
COPY pyproject.toml uv.lock ${APP_HOME}/
COPY --chmod=755 compose/common/install-commercial-package.sh /usr/local/bin/install-commercial-package

# Install dependencies with dev group for local work
# --no-install-project skips installing validibot itself (it's not a package, just a Django project)
# --extra docker-runner pulls in the docker SDK (docker==7.1.0). The local
# stacks default to VALIDATOR_RUNNER=docker, so the worker/web containers need
# the SDK to dispatch advanced validators (EnergyPlus, FMU, SHACL) through the
# mounted Docker socket. Without it DockerValidatorRunner.is_available() returns
# False and every advanced validator reports "Validation backend is not
# available." This mirrors the CI install (.github/workflows/ci.yml).
RUN uv sync --group dev --extra docker-runner --frozen --no-install-project
RUN --mount=type=secret,id=validibot_commercial_netrc,target=/root/.netrc,required=false,mode=0600 \
    install-commercial-package ${APP_HOME}/.venv/bin/python

# Copy the rest of the project
COPY . ${APP_HOME}/

# Create non-root user with a real home and own the app directory
# Also create a docker group - the entrypoint will adjust the GID to match the host socket
RUN addgroup --system django \
  && adduser --system --home /home/django --shell /bin/bash --ingroup django django \
  && mkdir -p /home/django \
  && chown -R django:django ${APP_HOME} /home/django \
  && (getent group docker || groupadd docker) \
  && usermod -aG docker django

# Copy entrypoint/start scripts and make executable
USER root
COPY compose/local/django/entrypoint.sh /entrypoint
COPY compose/local/django/start.sh /start
COPY compose/local/django/start-worker.sh /start-worker
RUN chmod +x /entrypoint /start /start-worker

# Devcontainer-style user (optional, useful for VS Code Remote)
# Use flexible GID/UID creation to handle cases where 1000 already exists
RUN (getent group 1000 || groupadd --gid 1000 dev-user) \
  && (id -u 1000 &>/dev/null || useradd --uid 1000 --gid 1000 --shell /bin/bash --create-home dev-user) \
  && echo dev-user ALL=\(root\) NOPASSWD:ALL > /etc/sudoers.d/dev-user \
  && chmod 0440 /etc/sudoers.d/dev-user

# Place executables in the environment at the front of the path
ENV PATH="${APP_HOME}/.venv/bin:${PATH}"
ENV PYTHONPATH="${APP_HOME}/.venv/lib/python3.14/site-packages"

# Entrypoint runs as root to fix Docker socket permissions, then drops to django via gosu
USER root

# Use entrypoint (waits for DB, fixes docker perms, drops to django) and default to /start
ENTRYPOINT ["/entrypoint"]
