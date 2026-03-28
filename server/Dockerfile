FROM node:18-alpine

WORKDIR /app

# Install production dependencies first to leverage layer caching
COPY package*.json ./
RUN npm ci --only=production

# Copy app source
COPY . .

EXPOSE 5000

CMD ["node", "server.js"]
