FROM --platform=$BUILDPLATFORM node:22-alpine AS build

WORKDIR /app

COPY config.json ./config.json
COPY .env* ./
COPY shared/ ./shared/
COPY package.json package-lock.json ./
COPY frontend/package.json ./frontend/
COPY backend/package.json ./backend/

RUN npm ci --workspace=frontend

COPY frontend/ ./frontend/

RUN npm run build --workspace=frontend

FROM nginx:1.27-alpine AS runtime

RUN apk update && apk upgrade --no-cache

COPY frontend/nginx.conf /etc/nginx/conf.d/default.conf
COPY --from=build /app/frontend/dist /usr/share/nginx/html

EXPOSE 80 443

HEALTHCHECK --interval=30s --timeout=5s --start-period=5s --retries=3 \
  CMD curl -fsS http://127.0.0.1/health || exit 1

CMD [       "nginx", "-g", "daemon off;"]
