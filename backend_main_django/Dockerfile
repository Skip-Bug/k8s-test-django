FROM unit:1.34.2-python3.12-slim
ENV PYTHONUNBUFFERED=1
ENV PYTHONDONTWRITEBYTECODE=1

WORKDIR /webapp
COPY requirements.txt /webapp/
COPY --from=ghcr.io/astral-sh/uv:0.13.13 /uv /uvx /bin/
RUN --mount=type=cache,target=/root/.cache/uv \
    uv pip install --system -r requirements.txt

COPY unit_config.json /docker-entrypoint.d/
COPY src /webapp/src
WORKDIR /webapp/src
RUN SECRET_KEY=empty python manage.py collectstatic --noinput \
    && rm -rf /var/lib/unit/*
EXPOSE 80
VOLUME ["/media"]
