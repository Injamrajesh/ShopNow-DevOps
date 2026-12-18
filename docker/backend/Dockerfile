# ==========================================
# Stage 1: Install production dependencies
# ==========================================
FROM node:24-alpine AS dependencies

WORKDIR /app

COPY package*.json ./

RUN npm ci --omit=dev


# ==========================================
# Stage 2: Production runtime
# ==========================================
FROM node:24-alpine AS runtime

WORKDIR /app

ENV NODE_ENV=production
ENV PORT=5000

# Apply available Alpine security updates.
RUN apk upgrade --no-cache

# Remove npm and Corepack from the runtime image.
RUN rm -rf /usr/local/lib/node_modules/npm \
           /usr/local/lib/node_modules/corepack \
           /usr/local/bin/npm \
           /usr/local/bin/npx \
           /usr/local/bin/corepack

# Copy production dependencies from the build stage.
COPY --from=dependencies /app/node_modules ./node_modules

COPY --chown=node:node package.json ./

COPY --chown=node:node server.js ./

USER node

EXPOSE 5000

# Run Node.js directly without npm.
CMD ["node", "server.js"]
