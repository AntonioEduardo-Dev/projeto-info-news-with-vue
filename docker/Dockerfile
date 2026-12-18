FROM node:20-alpine

WORKDIR /app

# Instala as dependências primeiro para aproveitar o cache de camadas
COPY package.json package-lock.json ./
RUN npm ci

# Copia o restante do projeto
COPY . .

EXPOSE 8000

# --host expõe o servidor fora do container; a porta 8000 vem do vite.config.js
CMD ["npm", "run", "dev", "--", "--host"]
