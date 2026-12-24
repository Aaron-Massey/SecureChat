FROM node:22-alpine AS build

WORKDIR /app

COPY config.json ./config.json
COPY package.json package-lock.json ./
COPY backend/package.json ./backend/
COPY frontend/package.json ./frontend/

RUN npm ci --workspace=backend

COPY backend/ ./backend/

RUN npm run build --workspace=backend

FROM node:22-alpine AS runtime

RUN apk update && apk upgrade --no-cache

WORKDIR /app
ENV NODE_ENV=production

COPY package.json package-lock.json ./
COPY backend/package.json ./backend/
COPY frontend/package.json ./frontend/
RUN npm ci --workspace=backend --omit=dev && npm cache clean --force

COPY --from=build /app/config.json /app/config.json
COPY --from=build /app/backend/dist /app/backend/dist

WORKDIR /app/backend
EXPOSE 3000

CMD ["node", "dist/index.js"]