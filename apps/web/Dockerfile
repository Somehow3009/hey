# # --- Stage build ---
# FROM node:20-alpine AS builder
# WORKDIR /app

# # Cài pnpm
# RUN npm install -g pnpm

# # Copy root workspace files
# COPY pnpm-workspace.yaml package.json pnpm-lock.yaml ./

# # Copy package manifests (web + deps)
# COPY apps/web/package.json apps/web/
# COPY packages ./packages

# # Cài dependencies cho toàn monorepo
# RUN pnpm install --frozen-lockfile

# # Copy toàn bộ source code
# COPY . .

# # Build web
# WORKDIR /app/apps/web
# RUN pnpm build


# # --- Stage runtime ---
# FROM node:20-alpine
# WORKDIR /app

# RUN npm install -g pnpm

# # Copy build output
# COPY --from=builder /app/apps/web/dist ./dist
# COPY --from=builder /app/apps/web/public ./public
# COPY --from=builder /app/apps/web/package.json ./
# COPY --from=builder /app/node_modules ./node_modules

# # Non-root user
# RUN addgroup -S app && adduser -S app -G app
# USER app

# ENV NODE_ENV=production
# EXPOSE 3001

# # Vite preview server
# CMD ["pnpm", "preview", "--port", "3001", "--host"]


# Stage runtime - chỉ dùng dist
FROM nginx:alpine

# Copy build đã có sẵn (dist) vào nginx
COPY dist /usr/share/nginx/html

# Expose port
EXPOSE 80

# Run nginx
CMD ["nginx", "-g", "daemon off;"]
