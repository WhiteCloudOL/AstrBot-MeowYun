ARG ASTRBOT_BASE_IMAGE=soulter/astrbot:latest
FROM ${ASTRBOT_BASE_IMAGE}

ARG PLAYWRIGHT_VERSION=1.65.2
ENV PLAYWRIGHT_BROWSERS_PATH=/ms-playwright

RUN set -eu; \
    if ! command -v ffmpeg >/dev/null || ! command -v ffprobe >/dev/null; then \
        apt-get update; \
        apt-get install -y --no-install-recommends ffmpeg; \
    fi; \
    python -m pip install --no-cache-dir "playwright==${PLAYWRIGHT_VERSION}"; \
    python -m playwright install --with-deps chromium; \
    rm -rf /var/lib/apt/lists/*
