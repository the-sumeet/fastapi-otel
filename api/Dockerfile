FROM python:3.12-slim

COPY --from=ghcr.io/astral-sh/uv:latest /uv /uvx /bin/

WORKDIR /app

ENV UV_COMPILE_BYTECODE=1
ENV PYTHONUNBUFFERED=1

COPY pyproject.toml uv.lock ./
RUN uv sync --frozen --no-install-project

COPY . .

RUN uv sync --frozen

EXPOSE 8000

CMD [ \
    "uv", "run", \
    "opentelemetry-instrument", \
    "--traces_exporter", "console", \
    "--metrics_exporter", "console", \
    "--logs_exporter", "console", \
    "--service_name", "my_api_service", \
    "uvicorn", "main:app", \
    "--host", "0.0.0.0", \
    "--port", "8000" \
]