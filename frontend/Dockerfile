# Build context must be the repository root so ../shared is accessible:
#   docker build -f frontend/Dockerfile -t hirezilla-frontend:v1 .
# BuildKit resolves frontend/Dockerfile.dockerignore first, then root .dockerignore.
# Keep .env* ignored at build time so VITE_API_BASE_URL is not baked in accidentally.
# Keep all frontend/**/index.html files included; frontend/vite.config.ts discovers them dynamically.

# ---- Stage 1: build MPA assets & compile reverse-proxy server ----
FROM node:22.14.0 AS build
WORKDIR /app/frontend

# Install all dependencies (including vite, esbuild, and TypeScript types)
COPY frontend/package-lock.json frontend/package.json ./
RUN npm ci

# Mirror the repository layout (/app/frontend and /app/shared) so ../shared imports resolve
COPY frontend ./
COPY shared /app/shared

# Build the 26 static MPA entry points into /app/frontend/dist
RUN npm run build

# Bundle server.ts to ESM JavaScript (tsx is a devDependency and omitted in runtime)
RUN npx esbuild server.ts --bundle --platform=node --format=esm --packages=external --outfile=server.mjs

# ---- Stage 2: minimal production runtime ----
FROM node:22.14.0 AS runtime
WORKDIR /app
ENV NODE_ENV=production

# Install production runtime dependencies only (express)
COPY frontend/package-lock.json frontend/package.json ./
RUN npm ci --omit=dev

# Copy compiled MPA static bundle and Express reverse-proxy entrypoint
COPY --from=build /app/frontend/dist ./dist
COPY --from=build /app/frontend/server.mjs ./

EXPOSE 5173
CMD ["node", "server.mjs"]
