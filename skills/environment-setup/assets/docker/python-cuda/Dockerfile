FROM nvidia/cuda:<cuda-tag>
ENV UV_PYTHON=<python-version>

COPY --from=ghcr.io/astral-sh/uv:<uv-version> /uv /uvx /usr/local/bin/
ENV UV_LINK_MODE=copy \
    UV_PROJECT_ENVIRONMENT=/opt/venv \
    PATH=/opt/venv/bin:/root/.local/bin:${PATH}

RUN apt-get update \
 && apt-get install -y --no-install-recommends ca-certificates curl git build-essential \
 && rm -rf /var/lib/apt/lists/*
RUN uv python install "$UV_PYTHON"

WORKDIR /workspace
COPY pyproject.toml uv.lock ./
RUN --mount=type=cache,target=/root/.cache/uv,sharing=locked \
    uv sync --locked --no-install-project

# Docker standalone only
COPY . .
RUN uv sync --locked

CMD ["bash"]
