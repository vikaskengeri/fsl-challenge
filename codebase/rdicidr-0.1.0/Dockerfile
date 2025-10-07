FROM node:15-alpine AS builder

WORKDIR /app

COPY package*.json ./

RUN npm ci

COPY . .

RUN npm run build

FROM node:15-alpine

WORKDIR /app

COPY --from=builder /app/build ./build

EXPOSE 8080

CMD ["npm", "start"]