FROM ghcr.io/astral-sh/uv:python3.12-bookworm-slim

WORKDIR /app

ENV UV_COMPILE_BYTECODE=1

ENV UV_TOOL_BIN_DIR=/usr/local/bin

COPY pyproject.toml /app/pyproject.toml
COPY uv.lock /app/uv.lock


RUN uv sync --locked --no-install-project --no-dev

COPY src /app/src
COPY README.md /app/README.md
COPY models /app/models
RUN uv sync --locked --no-dev



ENV PATH="/app/.venv/bin:$PATH"

EXPOSE 8000

ENTRYPOINT ["fastapi", "dev", "--host", "0.0.0.0", "src/4_docker_example"]
