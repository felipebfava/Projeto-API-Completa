### Introdução
Este repositório serve para testes e aprendizado, o conhecimento aqui foi retirado dos vídeos de referência:


Sujeito programador, Criando API completa com NODEJS + TypeScript e MongoDB #backaofront 01. YouTube, 31 out. 2023. Disponível em: <https://www.youtube.com/watch?v=XuTfN_84rcU>. Acesso em: 13 jun. 2026.


Sujeito programador, Criando projeto do Backend ao Frontend com React JS + TypeScript #backaofront 02. YouTube, 02 nov. 2023. Disponível em: <https://www.youtube.com/watch?v=JlYrbEBZ3PE>. Acesso em: 13 jun. 2026.

### Comandos Terminal
#### Backend
Dentro da pasta backend: npm init -y para usar node.js e npm install typescript --save-dev para instalar o typescript como ambiente de produção.

Para iniciar o typescript, usei a instalação globalmente npm install -g typescript e depois tsc --init

Usaremos o fastify então: npm install fastify @fastify/cors

Para converter um arquivo typescript para javascript usaremos a biblioteca tsx: npm install tsx e mais isso aqui: npm install @types/node --save-dev

Usaremos o banco de dados não relacional MongoDB

Usaremos o ORM Prisma para comunicação MongoDB e nosso Backend

Para a instalação e inicialização do Prisma siga o seu próprio tutorial na web

Camada Services se comunica, salva e manipula o banco de dados

Camada Controller, a rota (da API) irá chamar passando os parâmetros, faz uma validação (se houver) e passa para o Services que irá ter comunicação com o banco de dados

Use isso npm run dev para rodar o backend e frontend nas respectivas pastas de origem

Para ver o banco pelo Prisma:
npx prisma studio

#### Frontend
Para o Frontend usaremos Vite junto de typescript, React.js e Tailwindcss

Para lidar com as rotas da API usaremos o Axios

#### Rotas
Para o teste das rotas da API enquanto em produção, foi usado o Insomnia. 

Logo, caso queria testar as rotas do projeto, use como base o arquivo do insomnia na pasta docs/insomnia

#### Observação
Sobre o erro do arquivo em frontend/src/App.tsx é pelo motivo de que o import FormEvent está deprecated e foi substituída por uma outra maneira ainda não conhecida por mim, porém, mesmo assim, o projeto funcionará normalmente.