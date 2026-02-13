# Dockerfile for Server (Node.js Express)
FROM node:20-alpine
WORKDIR /app
COPY server/package.json server/package-lock.json* ./
RUN npm install --frozen-lockfile || npm install
COPY server/ .
EXPOSE 5000
CMD ["npm", "start"]
