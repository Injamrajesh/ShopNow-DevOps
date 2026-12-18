
# ==========================================
# Stage 1: Build Admin React application
# ==========================================

FROM node:24-alpine AS build

WORKDIR /app

# Copy dependency files
COPY package*.json ./

# Install dependencies
RUN npm ci

# Copy Admin React source code
COPY src ./src
COPY public ./public

# Build optimized production files
RUN npm run build


# ==========================================
# Stage 2: Production runtime using Nginx
# ==========================================

FROM nginx:alpine AS runtime

# Upgrade Alpine packages to patched versions
RUN apk upgrade --no-cache

# Copy Admin production files from Stage 1
COPY --from=build /app/build /usr/share/nginx/html

# Copy Admin Nginx configuration
COPY default.conf /etc/nginx/conf.d/default.conf

# Expose Nginx port
EXPOSE 80

# Start Nginx in foreground
CMD ["nginx", "-g", "daemon off;"]
