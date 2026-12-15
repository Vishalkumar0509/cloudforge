FROM node:24-alpine AS builder

WORKDIR /app

COPY package.json package-lock.json ./
RUN npm ci

COPY . .

ARG VITE_API_URL=
ENV VITE_API_URL=$VITE_API_URL

RUN npm run build

FROM node:24-alpine AS runtime

WORKDIR /app

RUN npm install --global serve@14.2.7 \
    && npm cache clean --force

COPY --from=builder --chown=node:node /app/build ./build

USER node

EXPOSE 3000

CMD ["serve", "-s", "build", "-l", "3000"]
