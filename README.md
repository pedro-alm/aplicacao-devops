Aplicação Node.js + Express
Descrição do projeto

Este projeto é uma aplicação simples desenvolvida com Node.js e Express.js, com o objetivo de praticar a criação de servidores, rotas e versionamento com Git/GitHub.

A aplicação possui rotas básicas que retornam informações simples diretamente no navegador.

Tecnologias utilizadas
Node.js
Express.js
Git / GitHub

Estrutura do projeto
aplicacao-devops/
│
├── server.js
├── package.json
├── package-lock.json
└── README.md

Como executar o projeto
1. Clonar o repositório
git clone https://github.com/pedro-alm/aplicacao-devops.git
2. Acessar a pasta do projeto
cd aplicacao-devops
3. Instalar dependências
npm install
4. Executar o servidor
node server.js



🌐 Rotas da aplicação
📍 Rota principal
GET /

Resposta: mensagem indicando que o servidor está funcionando.

📍 Rota integrantes
GET /integrantes

Resposta: lista ou mensagem com os integrantes do grupo.

 Configuração do servidor (server.js)

A aplicação roda na porta:

3000
