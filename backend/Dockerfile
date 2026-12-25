FROM --platform=$BUILDPLATFORM node:22-alpine AS build

WORKDIR /app

COPY config.json ./config.json
COPY package.json package-lock.json ./
COPY backend/package.json ./backend/
COPY frontend/package.json ./frontend/

RUN npm ci --workspace=backend

COPY backend/ ./backend/

RUN npm run build --workspace=backend

# Install pure-JS runtime deps natively (avoids QEMU SIGILL in Node/npm and
# skips esbuild/native postinstall scripts if any dev dep lacks "dev": true).
FROM --platform=$BUILDPLATFORM node:22-alpine AS prod-deps

WORKDIR /app

COPY package.json package-lock.json ./
COPY backend/package.json ./backend/
COPY frontend/package.json ./frontend/

RUN npm ci --workspace=backend --omit=dev --omit=optional --ignore-scripts

FROM node:22-alpine AS runtime

RUN apk update && apk upgrade --no-cache \
    && rm -rf /usr/local/lib/node_modules/npm /usr/local/lib/node_modules/corepack \
    /usr/local/bin/npm /usr/local/bin/npx /usr/local/bin/corepack

WORKDIR /app
ENV NODE_ENV=production

COPY --from=prod-deps /app/node_modules ./node_modules
COPY --from=build /app/config.json /app/config.json
COPY --from=build /app/backend/package.json /app/backend/package.json
COPY --from=build /app/backend/dist /app/backend/dist

WORKDIR /app/backend
EXPOSE 3000

HEALTHCHECK --interval=30s --timeout=5s --start-period=10s --retries=3 \
    CMD node -e "import('./dist/config.js').then(async ({loadConfig}) => { const port = loadConfig().BACKEND_PORT; const check = (m, o) => new Promise((res, rej) => { const req = m.get({ ...o, hostname: '127.0.0.1', port, path: '/', timeout: 3000 }, r => { r.resume(); r.statusCode === 200 ? res() : rej(new Error(r.statusCode)); }); req.on('timeout', () => req.destroy(new Error('timeout'))); req.on('error', rej); }); try { await check(await import('node:https'), { rejectUnauthorized: false }); } catch { await check(await import('node:http'), {}); } }).catch(() => process.exit(1));"

CMD ["node", "dist/index.js"]