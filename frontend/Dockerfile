# --- Stage 1: Build & Bundle ---
FROM cgr.dev/chainguard/node:latest-dev AS builder

WORKDIR /app
COPY package.json package-lock.json* ./
RUN npm ci || npm install
COPY . /app
RUN npm run build


# --- Stage 2: Hardened Unprivileged Runtime ---
FROM nginxinc/nginx-unprivileged:alpine

# Root-owned, read-only config (0644) so nginx cannot tamper with its own routing
COPY --chown=root:root --chmod=644 nginx.conf /etc/nginx/conf.d/default.conf

# Root-owned static SPA assets; directories keep +x so nginx can traverse them
COPY --chown=root:root --chmod=644 --from=builder /app/dist /usr/share/nginx/html

USER root

RUN find /usr/share/nginx/html -type d -exec chmod 755 {} +

USER 101

EXPOSE 8080

CMD ["nginx", "-g", "daemon off;"]
