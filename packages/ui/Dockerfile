# syntax=docker/dockerfile:1
ARG VITE_API_URL=http://localhost:8080
ARG VITE_BASE_PATH=""
FROM node:26-alpine AS builder

WORKDIR /src

# Install pnpm
RUN npm install -g pnpm@12

# Install workspace dependencies
COPY package.json pnpm-lock.yaml pnpm-workspace.yaml ./
COPY packages/types/package.json ./packages/types/
COPY packages/sdk/package.json ./packages/sdk/
COPY packages/ui/package.json ./packages/ui/
RUN pnpm install --frozen-lockfile --ignore-scripts

# Copy source
COPY packages/types/src ./packages/types/src
COPY packages/types/tsconfig.json ./packages/types/
COPY packages/sdk/src ./packages/sdk/src
COPY packages/sdk/tsconfig.json ./packages/sdk/
COPY packages/ui/src ./packages/ui/src
COPY packages/ui/index.html ./packages/ui/
COPY packages/ui/vite.config.ts ./packages/ui/
COPY packages/ui/tsconfig.json ./packages/ui/

# Build all packages
ENV VITE_API_URL=${VITE_API_URL}
ENV VITE_BASE_PATH=${VITE_BASE_PATH}
RUN pnpm run build

# --- Runtime ---
FROM nginx:1.27-alpine

COPY --from=builder /src/packages/ui/dist /usr/share/nginx/html

COPY packages/ui/nginx.conf /etc/nginx/conf.d/default.conf

EXPOSE 80

ENTRYPOINT ["nginx", "-g", "daemon off;"]
