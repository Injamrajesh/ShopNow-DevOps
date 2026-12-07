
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

COPY --from=dependencies /app/node_modules ./node_modules

COPY --chown=node:node package.json ./

COPY --chown=node:node server.js ./

USER node

EXPOSE 5000

CMD ["npm", "start"]
