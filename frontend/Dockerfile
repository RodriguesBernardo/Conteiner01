# ---- Stage 1: build do React (Node 18) ----
FROM node:18-alpine AS build
WORKDIR /app

# URL do backend usada em BUILD-TIME pelo React (process.env.REACT_APP_BACKEND_URL).
# "/api" casa com o location /api/ do nginx (mesma origem, sem CORS).
ARG REACT_APP_BACKEND_URL=/api
ENV REACT_APP_BACKEND_URL=$REACT_APP_BACKEND_URL

# Dependencias primeiro (cache de camada)
COPY package*.json ./
RUN npm ci

# Codigo e build de producao
COPY . .
RUN npm run build

# ---- Stage 2: nginx servindo o build + atuando como proxy reverso ----
FROM nginx:alpine

# Config com proxy reverso + balanceamento + roteamento SPA
COPY nginx.conf /etc/nginx/conf.d/default.conf

# Arquivos estaticos gerados no stage de build
COPY --from=build /app/build /usr/share/nginx/html

EXPOSE 80
CMD ["nginx", "-g", "daemon off;"]
