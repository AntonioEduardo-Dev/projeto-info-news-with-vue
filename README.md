# PROJETO ESCOLAR DE 2017 - REFEITO

Projeto refeito com Vue 3, Vue Router, Vite, Bootstrap e Tailwind CSS.

## Pré-requisitos

- [Node.js](https://nodejs.org/) 18 ou superior
- npm (já vem com o Node.js)

## Como subir o projeto

1. Clone o repositório e entre na pasta:

   ```bash
   git clone <url-do-repositorio>
   cd projeto-info-news-with-vue
   ```

2. Instale as dependências:

   ```bash
   npm install
   ```

3. Suba o servidor de desenvolvimento:

   ```bash
   npm run dev
   ```

4. Abra no navegador: http://localhost:8000

   A porta 8000 está fixa em `vite.config.js` (`strictPort: true`). Se ela já estiver em uso, o Vite falha em vez de trocar de porta. Libere a porta ou altere `server.port` no arquivo.

   Para acessar pela rede local (outro dispositivo), use:

   ```bash
   npm run dev -- --host
   ```

## Subir com Docker

Pré-requisito: [Docker](https://docs.docker.com/get-docker/) com Docker Compose.

1. Na raiz do projeto, suba o container:

   ```bash
   docker compose -f docker/docker-compose.yml up --build
   ```

2. Abra no navegador: http://localhost:8000

Para parar, pressione `Ctrl+C` ou rode `docker compose -f docker/docker-compose.yml down`.

O código é montado no container, então alterações em `src/` aparecem com hot reload. As dependências são instaladas na imagem; se mudar `package.json`, rode novamente com `--build`.

## Outros comandos

| Comando | Descrição |
| --- | --- |
| `npm run build` | Gera a versão de produção em `dist/` |
| `npm run preview` | Serve localmente a build gerada |
| `npm start` | Gera a build e serve `dist/` na porta 8000 (requer o pacote `serve`) |

## Estrutura

- `src/` — código-fonte da aplicação Vue
- `public/` — arquivos estáticos
- `index.html` — ponto de entrada do Vite
- `vite.config.js` — configuração do Vite (porta e plugins)
- `postcss.config.js` — configuração do PostCSS (Tailwind)
