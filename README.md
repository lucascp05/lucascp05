<h1 align="center">Lucas Assis da Costa Pereira</h1>

<p align="center">
  <strong>Desenvolvedor Back-end · Node.js, TypeScript, NestJS e PostgreSQL</strong><br>
  Estudante de Bacharelado em Tecnologia da Informação na UFERSA · Pau dos Ferros (RN)
</p>

<p align="center">
  <a href="mailto:lucasassiscostap03@gmail.com"><img src="https://img.shields.io/badge/E--mail-lucasassiscostap03%40gmail.com-D14836?style=flat-square&logo=gmail&logoColor=white" alt="E-mail"></a>
  <a href="https://www.linkedin.com/in/lucasassis-dev/"><img src="https://img.shields.io/badge/LinkedIn-Lucas%20Assis-0A66C2?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn"></a>
  <a href="https://github.com/lucascp05"><img src="https://img.shields.io/badge/GitHub-lucascp05-181717?style=flat-square&logo=github&logoColor=white" alt="GitHub"></a>
</p>

---

## Sobre mim

Sou desenvolvedor com foco em **back-end** e atuo também no **front-end** quando o projeto pede. No dia a dia trabalho com **NestJS, Node.js e TypeScript** na API, **PostgreSQL** com **Prisma** ou **TypeORM** na persistência e **React** na interface.

Gosto de bancos de dados e de regras de negócio bem modeladas: transações, restrições de unicidade, controle de concorrência e permissões verificadas no servidor. Procuro entregar projetos com **testes de integração**, **containers Docker**, **deploy real** e **documentação** que outra pessoa consiga seguir.

Trabalho em equipe com **branches por funcionalidade, Pull Requests, code review e Conventional Commits**, com tarefas organizadas em Kanban (Taiga e Trello).

**Hoje estou:** buscando estágio em back-end, full stack ou dados · aprofundando arquitetura de software, testes e AWS · estudando modelagem de dados e SQL avançado.

---

## Projetos em destaque

### 📐 [Agenda do Engenheiro Civil](https://github.com/lucascp05/agenda-engenheiro-civil)

Sistema de agendamento desenvolvido para um engenheiro civil e topógrafo autônomo (serviços de topografia, CAR, INCRA e projetos). O cliente abre um pedido descrevendo o serviço e como chegar ao imóvel; o profissional analisa, pede informações quando necessário e marca a visita; o cliente acompanha tudo em **Meus pedidos**.

- **Arquitetura em três camadas:** React + TypeScript (servido por Nginx) → API NestJS → PostgreSQL 17 via Prisma, cada camada em seu contêiner com Docker Compose e rede interna isolada para o banco
- **Autenticação própria:** JWT vinculado a sessões revogáveis no banco (8 h), versão de sessão por conta, hash de senha com **scrypt**, troca obrigatória de senha no primeiro acesso e integração com **AWS Cognito**
- **Autorização no servidor:** papéis `CLIENTE` e `ENGENHEIRO`; respostas **401 / 403 / 404** testadas para acesso sem sessão, papel errado e pedido de outro cliente
- **Regras de negócio no banco:** marcação de visita e mudança de status na **mesma transação**, unicidade de horário no PostgreSQL e **409** quando duas marcações disputam o mesmo horário (com teste concorrente)
- **Segurança:** Helmet, CORS restrito por origem, rate limiting nas rotas de acesso, validação com class-validator
- **Infraestrutura na AWS:** EC2 com Caddy como proxy reverso e TLS automático, DNS no **Route 53**, operação via **Systems Manager**, backup e restauração do banco com `pg_dump` / `pg_restore`
- **Qualidade:** 3 suítes de integração (fluxo completo, segurança e profissionais), 7 migrações versionadas, 17 PRs e documentação de arquitetura, API e operação

[Site no ar](https://lucas.grupo-04.sd.ufersa.dev.br/) · [Health check da API](https://api.lucas.grupo-04.sd.ufersa.dev.br/saude) · [Arquitetura](https://github.com/lucascp05/agenda-engenheiro-civil/blob/main/docs/arquitetura.md) · [Referência da API](https://github.com/lucascp05/agenda-engenheiro-civil/blob/main/docs/api.md)

### 🧵 [CosturaOS](https://github.com/Gil4s/Project-Eng-Soft) — *produto entregue a uma empresa real · equipe de 5 pessoas*

Sistema de ordens de serviço vendido para uma oficina de conserto e manutenção de máquinas de costura e bordar. Substituiu o controle em papel (talão, caderno e etiqueta colada na máquina) por um **app desktop para o balcão** e um **portal web** em que o cliente acompanha o serviço pelo celular, sem login.

- **O problema resolvido:** acessórios perdidos na devolução, bancada superlotada, fila única que travava consertos rápidos (~40 min) atrás de complexos (~4 h), clientes ligando para saber se a máquina estava pronta e falta de histórico técnico
- **Funcionalidades:** clientes e máquinas com histórico pelo número de série, abertura de OS com número único e checklist de acessórios, triagem por tempo de serviço, bancada Kanban com 8 estados auditados, orçamento em centavos, agenda de capacidade em mapa de calor, aviso de retirada por WhatsApp, pagamento e termo de garantia de 90 dias
- **Minha atuação — back-end e regras de negócio:** casos de uso e camada de acesso a dados (`application/` e `infrastructure/`), abertura de OS, transições de status e histórico, cálculo de orçamento, mensagem do WhatsApp, pagamento e garantia, com testes unitários usando mocks do Supabase
- **Arquitetura:** monorepo npm em camadas (Clean Architecture simplificada) com domínio compartilhado entre desktop e portal, 11 ADRs e modelagem UML/DER
- **Dados e segurança:** Supabase (PostgreSQL) com 11 migrações, Row Level Security, triggers, RPCs para gravação atômica da OS, Realtime e rate limit por IP no portal
- **Entrega:** instalador Windows com atualização automática assinada (Ed25519), CI/CD no GitHub Actions e Conventional Commits

**Stack:** TypeScript, React 19, Tauri v2 (Rust), Supabase, PostgreSQL, TanStack Query, React Hook Form, Zod, Tailwind CSS, shadcn/ui, Vitest, Vercel · [Portal no ar](https://costuraos-portal.vercel.app)

### 🐾 [Unidos por Patinhas](https://github.com/carcaraufersa/partinhas) — *em desenvolvimento · equipe*

Plataforma para uma ONG que trabalha com **doação de ração e adoção de animais**. Conecta quem quer adotar aos animais disponíveis e organiza o processo de adoção, da solicitação à aprovação.

- **Domínio:** usuários com papéis (`OWNER`, `ADMIN`, `USER`), animais com status (disponível, em processo, adotado) e solicitações de adoção com fluxo de análise (pendente, em análise, aprovada, recusada)
- **Minha atuação — back-end:** PostgreSQL com Docker e variáveis de ambiente, modelagem do banco e integração do Prisma ao NestJS, módulo de adoção, cadastro de adotante, perfil e troca de senha autenticados, DTOs de resposta que não expõem dados sensíveis, `ValidationPipe` global e testes de endpoint
- **Processo:** cada tarefa nasce em um card no Taiga, com branch própria, Pull Request e code review antes de entrar na `main`

**Stack:** NestJS, TypeScript, Prisma, PostgreSQL, JWT, Passport, bcrypt, class-validator, Jest, Docker · app em React Native (Expo)

---

## Outros projetos

| Projeto | Descrição | Stack |
| --- | --- | --- |
| [**Placar360**](https://github.com/lucascp05/placar360) | Central de futebol com placares ao vivo, calendário, páginas de partidas e times e alertas de gols. Agrega OpenLigaDB, ESPN e API-Football, com cache em disco e atualização em tempo real por **Server-Sent Events** | Node.js (`node:http`), JavaScript, HTML, CSS, SSE, GitHub Actions, Render |
| [**Pac Arena**](https://github.com/lucascp05/jogonline-sd) | Jogo multiplayer estilo Pac-Man com estado mantido no servidor e eventos publicados em fila na AWS | Node.js, Express, Socket.IO, AWS SQS, Docker, ECS |
| [**Todo Backend**](https://github.com/lucascp05/todo-backend) | API REST de tarefas com DTOs validados e testes; migrada de Prisma para TypeORM | NestJS, TypeORM, PostgreSQL, class-validator, Jest |
| [**Todo Frontend**](https://github.com/lucascp05/todo-frontend) | Quadro Kanban com arrastar e soltar entre colunas, edição, barra de progresso e animações | React, TypeScript, Vite, Tailwind CSS, dnd-kit, Framer Motion, Axios |
| [**Acerte o Número**](https://github.com/lucascp05/memoria-cluster) | Jogo de adivinhação empacotado em imagem Docker **multi-stage** servida pelo Nginx | React, TypeScript, Vite, Docker, Nginx |
| [**Arquitetura Distribuída**](https://github.com/lucascp05/arquitetura-distribuida) | Cliente React consumindo API REST pública, publicado no AWS Amplify | React, Vite, AWS Amplify |
| [**Maratona Java**](https://github.com/lucascp05/maratona-java) | Exercícios e anotações de estudo em Java | Java |
| [**Jogo do Dado**](https://github.com/lucascp05/jogo-do-dado) | Jogo de dados em linha de comando | C |

---

## Tecnologias

**Linguagens**

<p>
  <img src="https://skillicons.dev/icons?i=ts,js,java,c,python,html,css&theme=dark" alt="TypeScript, JavaScript, Java, C, Python, HTML, CSS">
</p>

**Back-end**

<p>
  <img src="https://skillicons.dev/icons?i=nodejs,nestjs,express,prisma&theme=dark" alt="Node.js, NestJS, Express, Prisma">
</p>

NestJS · Node.js · Express · APIs REST · Prisma · TypeORM · class-validator · JWT · Passport · bcrypt / scrypt · Socket.IO · Server-Sent Events · Helmet · rate limiting

**Bancos de dados**

<p>
  <img src="https://skillicons.dev/icons?i=postgres,mysql,supabase&theme=dark" alt="PostgreSQL, MySQL, Supabase">
</p>

PostgreSQL · MySQL · SQL · Supabase · modelagem relacional · migrações · transações e restrições de integridade

**Front-end**

<p>
  <img src="https://skillicons.dev/icons?i=react,vite,tailwind&theme=dark" alt="React, Vite, Tailwind CSS">
</p>

React · React Native (Expo) · Vite · Tailwind CSS · Axios · dnd-kit · Framer Motion

**Testes e qualidade**

<p>
  <img src="https://skillicons.dev/icons?i=jest,vitest&theme=dark" alt="Jest, Vitest">
</p>

Jest · Vitest · Supertest · testes de integração e de segurança · ESLint · Prettier

**DevOps e nuvem**

<p>
  <img src="https://skillicons.dev/icons?i=docker,nginx,aws,githubactions,linux,vercel&theme=dark" alt="Docker, Nginx, AWS, GitHub Actions, Linux, Vercel">
</p>

Docker · Docker Compose · Nginx · Caddy · GitHub Actions · Linux · Render · Vercel  
**AWS:** EC2, Route 53, Cognito, SQS, ECS, ECR, S3, Lambda, API Gateway, Amplify, Systems Manager

**Ferramentas e processo**

<p>
  <img src="https://skillicons.dev/icons?i=git,github,vscode,postman,notion&theme=dark" alt="Git, GitHub, VS Code, Postman, Notion">
</p>

Git · GitHub · Pull Requests e code review · Conventional Commits · Taiga · Trello · Postman

---

## Formação

**Bacharelado em Tecnologia da Informação** — Universidade Federal Rural do Semi-Árido (UFERSA), campus Pau dos Ferros (RN) · *em andamento*

---

<p align="center">
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=lucascp05&layout=compact&hide_border=true&theme=github_dark&langs_count=8" alt="Linguagens mais usadas" height="160">
</p>

<p align="center"><sub>Aberto a oportunidades de estágio · respondo por e-mail ou LinkedIn</sub></p>
