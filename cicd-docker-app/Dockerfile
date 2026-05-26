# ── Stage 1: install dependencies ──────────────────────────────────────────
FROM node:22-alpine AS deps

WORKDIR /app

# Copy only the files needed to install — this layer is cached as long as
# package.json and package-lock.json don't change.
COPY package*.json ./
RUN npm ci --omit=dev

# ── Stage 2: final image ────────────────────────────────────────────────────
FROM node:22-alpine AS runner

WORKDIR /app

# Don't run as root inside the container
RUN addgroup -S appgroup && adduser -S appuser -G appgroup
USER appuser

# Copy installed deps from the previous stage
COPY --from=deps /app/node_modules ./node_modules

# Copy app source
COPY src/ ./src/
COPY package.json ./

EXPOSE 3000

CMD ["node", "src/index.js"]
