# Projeto Loja Virtual (Node.js/Express) — em desenvolvimento

Back-end de uma loja virtual simples, com Node.js e Express, usando MongoDB (via Mongoose) para persistir usuários. O front-end é HTML/CSS/JS puro, servido como arquivos estáticos pelo próprio Express.

**Status:** incompleto / projeto de estudo.

## Funcionalidades implementadas

* API de produtos: listar (`GET /api/produtos`) e adicionar (`POST /api/produtos`) — atualmente em memória (lista fixa no `server.js`, não persistida no banco).
* API de usuários com MongoDB/Mongoose: cadastro (`POST /api/users/cadastro`) e login (`POST /api/users/login`), com papel de usuário (`role`: `comprador` ou `vendedor`).
* Front-end básico (`public/`) com menu, formulários de login/cadastro/produto e um carrinho de compras salvo no `localStorage` do navegador.

## Tecnologias utilizadas

* **Node.js** + **Express** — servidor HTTP e API REST.
* **Mongoose** — modelagem e conexão com **MongoDB**.
* **body-parser** — parsing do corpo das requisições.
* **HTML/CSS/JavaScript puro** — front-end.

## Estrutura do projeto

* `server.js` — ponto de entrada da aplicação Express, rotas de produtos e conexão com o MongoDB.
* `models/user.js` — schema Mongoose do usuário (`nome`, `email`, `senha`, `role`).
* `routes/userRoutes.js` — rotas de cadastro e login de usuário.
* `public/` — front-end estático (`index.html`, `script.js`, `style.css`).

## Instalação e execução

```bash
cd projeto-loja
npm install
npm start
```

Acesse `http://localhost:3000` no navegador.

## Limitações conhecidas / próximos passos

* As senhas de usuário são comparadas em texto puro em `routes/userRoutes.js` — diferente do `projeto-login`, este projeto ainda **não** faz hash de senha (ex.: com bcrypt). É o próximo passo natural de segurança.
* O token retornado no login é um valor fixo de exemplo (`'seu_token_de_autenticacao'`), não um JWT real — não há verificação de sessão nas rotas.
* Os produtos vivem em um array em memória no `server.js`, então são perdidos a cada reinício do servidor (ainda não usam o MongoDB).

## Aviso de segurança

A string de conexão do MongoDB Atlas em `server.js` está com usuário e senha embutidos diretamente no código-fonte. Isso **não é seguro** para um repositório público: qualquer pessoa com acesso ao código consegue ler as credenciais do banco. Recomenda-se fortemente trocar a senha desse usuário no MongoDB Atlas e, em seguida, mover a string de conexão para uma variável de ambiente (ex.: usando um pacote como `dotenv` e um arquivo `.env` não versionado), lendo o valor via `process.env.MONGO_URI` em vez de deixá-lo fixo no código.
