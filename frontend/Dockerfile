# --- Stage 1: Build & Bundle ---
FROM cgr.dev/chainguard/node:latest-dev AS builder

WORKDIR /app
COPY package.json package-lock.json* ./
RUN npm ci || npm install
COPY . /app
RUN npm run build


# --- Stage 2: Hardened Unprivileged Runtime ---
FROM nginxinc/nginx-unprivileged:alpine

# Copy custom Nginx server config (already listens on 8080)
COPY --chown=101:0 nginx.conf /etc/nginx/conf.d/default.conf

# Copy compiled static SPA assets
COPY --chown=101:0 --from=builder /app/dist /usr/share/nginx/html

EXPOSE 8080

CMD ["nginx", "-g", "daemon off;"]
