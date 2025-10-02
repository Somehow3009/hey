# # Base image
# FROM node:20-alpine

# # Thư mục làm việc
# WORKDIR /app

# # Cài công cụ cần thiết
# RUN npm install -g pnpm tsx

# # Copy toàn bộ repo (monorepo cần đủ packages)
# COPY . .

# # Cài dependencies (dùng frozen lockfile để chắc chắn)
# RUN pnpm install --frozen-lockfile

# # Tạo user không phải root để tăng bảo mật
# RUN addgroup -S app && adduser -S app -G app
# USER app

# # Biến môi trường
# ENV NODE_ENV=production

# # Port API
# EXPOSE 3000

# # Chạy trực tiếp bằng tsx (production: không cần watch)
# CMD ["tsx", "apps/api/src/index.ts"]

FROM node:20-alpine
WORKDIR /app

# Cài pnpm
RUN npm install -g pnpm

# Copy workspace configs
COPY pnpm-workspace.yaml pnpm-lock.yaml package.json ./

# Copy toàn bộ source
COPY . .

# Cài dependencies (cả root lẫn api)
RUN pnpm install --frozen-lockfile

# Set env
ENV NODE_ENV=production

EXPOSE 4000

# Run bằng tsx (vì dự án không build ra dist)
CMD ["pnpm", "--filter", "api", "start"]

