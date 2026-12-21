# --- Stage 1: Build & Bundle ---
FROM cgr.dev/chainguard/node:latest-dev AS builder

WORKDIR /app
COPY package.json package-lock.json* ./
RUN npm ci || npm install
COPY . /app
RUN npm run build


# --- Stage 2: Hardened Unprivileged Runtime ---
FROM nginx/nginx-unprivileged:alpine

# Copy config & SPA assets as root-owned read-only files (satisfies docker:S6504)
COPY --chown=root:root --chmod=644 nginx.conf /etc/nginx/conf.d/default.conf
COPY --chown=root:root --chmod=644 --from=builder /app/dist /usr/share/nginx/html

# Patch fixed OS packages & ensure directories stay traversable, then drop back to UID 101
USER root
RUN apk update \
    && apk upgrade --no-cache \
    && find /usr/share/nginx/html -type d -exec chmod 755 {} + \
    && rm -rf /var/cache/apk/*
USER 101

EXPOSE 8080

CMD ["nginx", "-g", "daemon off;"]
