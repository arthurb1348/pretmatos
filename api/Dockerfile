FROM node:26.15.1-alpine3.25 AS builder
RUN apk upgrade --no-cache
WORKDIR /app

COPY package.json package-lock.json ./

RUN npm ci --omit=dev

FROM alpine:3.25

RUN apk upgrade --no-cache \
    && apk add --no-cache libstdc++ libatomic \
    && addgroup -S node \
    && adduser -S -G node node

WORKDIR /app
COPY --from=builder /usr/local/bin/node /usr/local/bin/node
COPY --from=builder /app/node_modules ./node_modules
COPY package.json ./
COPY src/ ./src/

ENV NODE_ENV=production

ARG APP_VERSION=dev
ENV APP_VERSION=${APP_VERSION}

USER node

EXPOSE 3000

CMD ["node", "src/server.js"]
