FROM python:3.11-slim

# Install uv and Node.js
COPY --from=ghcr.io/astral-sh/uv:latest /uv /usr/local/bin/uv

RUN apt-get update && \
    apt-get install -y --no-install-recommends nodejs npm && \
    rm -rf /var/lib/apt/lists/*

WORKDIR /app

# Install Python dependencies from lockfile first (layer caching)
COPY pyproject.toml uv.lock ./
RUN uv sync --frozen --no-dev

# Copy source and install the package
COPY . .
RUN uv sync --frozen --no-dev

# Build the frontend
RUN cd frontend && npm install

# Persist the SQLite database outside the container
VOLUME ["/data"]

# Put the uv-created venv on PATH so `apimon` command is found
ENV PATH="/app/.venv/bin:$PATH"

ENV APIMON_DB_PATH=/data/apimon.db
ENV APIMON_LISTEN_HOST=0.0.0.0

EXPOSE 8080

CMD ["apimon", "proxy", "--target-host", "host.docker.internal", "--target-port", "3000"]
