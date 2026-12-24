FROM node:26-alpine
RUN apk upgrade --no-cache
WORKDIR /app

COPY COPY package.json package-lock.json ./

RUN npm ci --omit=dev

COPY src/ ./src/

ENV NODE_ENV=production

ARG APP_VERSION=dev
ENV APP_VERSION=${APP_VERSION}

USER node

EXPOSE 3000

CMD ["node", "src/server.js"]
