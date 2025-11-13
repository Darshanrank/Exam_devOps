# FROM node:lts-alpine

# WORKDIR /app

# COPY . .
# RUN npm install

# RUN npm run build

# FROM nginx:alpine
# COPY --from=0 /app/build /usr/share/nginx/html

# EXPOSE 3000

# CMD ["nginx", "-g", "daemon off;"]

FROM node:lts-alpine AS build

WORKDIR /app
COPY package*.json ./
RUN npm ci

COPY . .

ENV NODE_OPTIONS=--openssl-legacy-provider

RUN npx browserslist@latest --update-db || true

RUN npm run build

FROM nginx:alpine AS runtime
COPY --from=build /app/build /usr/share/nginx/html

EXPOSE 80

CMD ["nginx", "-g", "daemon off;"]
