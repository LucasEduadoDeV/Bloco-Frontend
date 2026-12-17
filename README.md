# BLOCO — Frontend

Interface web do BLOCO, uma plataforma para apoiar a rotina fitness. Este repositório contém somente o frontend; a API é mantida em um repositório separado.

## Funcionalidades

- Landing page com apresentação do produto.
- Cadastro e login de usuários.
- Dashboard com dados do perfil, gasto energético estimado e hidratação.
- Página de definição da meta diária de hidratação.
- Diário de alimentação com os totais calóricos disponíveis no perfil.

O diário de alimentação usa os dados retornados pela API. A API ainda não fornece refeições individuais nem macronutrientes, então esses detalhes não são apresentados como se fossem registros reais.

## Tecnologias

- React
- TypeScript
- Vite
- Tailwind CSS
- `fetch` para comunicação com a API

## Executar localmente

Requisitos: Node.js e npm instalados, além da API do BLOCO em execução na porta `3000`.

```bash
cd FrontEnd
npm install
npm run dev
```

O servidor de desenvolvimento fica disponível no endereço informado pelo Vite, normalmente `http://localhost:5173`. O proxy do Vite encaminha chamadas `/api` para `http://localhost:3000`.

Para gerar e visualizar a versão de produção:

```bash
npm run build
npm run preview
```

Para autenticação local por HTTP, configure `AUTH_COOKIE_SECURE=false` no backend. Em produção, use HTTPS e mantenha o cookie `Secure` habilitado.

## Rotas principais

| Rota | Descrição |
| --- | --- |
| `/` | Landing page |
| `/register` | Cadastro |
| `/login` | Login |
| `/dashboard` | Dashboard |
| `/hydration-goal` | Definição da meta de hidratação |
| `/nutrition` | Diário de alimentação |

## Integração com a API

As chamadas usam `fetch` e os caminhos relativos `/api/v1/...`. A sessão de autenticação é mantida em cookie HttpOnly; o frontend não lê nem armazena o JWT. Chamadas que alteram dados incluem o token CSRF obtido da API.

## Documentação

- [Visão do produto e fluxos](FrontEnd/docs/Product.md)
- [Decisões de produto e experiência](FrontEnd/docs/Decisions.md)
- [Stack e ferramentas](FrontEnd/docs/Tools.md)

---

## English

> **Under construction:** This English version is being prepared and may change.

### BLOCO — Frontend

BLOCO's web interface, a platform designed to support fitness routines. This repository contains only the frontend; the API is maintained in a separate repository.

### Features

- Landing page introducing the product.
- User registration and login.
- Dashboard with profile data, estimated energy expenditure, and hydration.
- Daily hydration goal setup.
- Food diary showing the calorie totals available in the user profile.

The food diary uses data returned by the API. The API does not yet provide individual meals or macronutrients, so the interface does not present those details as real user records.

### Technologies

- React
- TypeScript
- Vite
- Tailwind CSS
- `fetch` for API requests

### Run locally

Requirements: Node.js and npm, plus the BLOCO API running on port `3000`.

```bash
cd FrontEnd
npm install
npm run dev
```

The development server is available at the address printed by Vite, usually `http://localhost:5173`. Vite proxies `/api` requests to `http://localhost:3000`.

To build and preview the production version:

```bash
npm run build
npm run preview
```

For local HTTP authentication, set `AUTH_COOKIE_SECURE=false` in the backend. In production, use HTTPS and keep the `Secure` cookie option enabled.

### Main routes

| Route | Description |
| --- | --- |
| `/` | Landing page |
| `/register` | User registration |
| `/login` | Login |
| `/dashboard` | Dashboard |
| `/hydration-goal` | Hydration goal setup |
| `/nutrition` | Food diary |

### API integration

Requests use `fetch` and relative `/api/v1/...` paths. Authentication is maintained in an HttpOnly cookie; the frontend does not read or store the JWT. Requests that modify data include the CSRF token obtained from the API.

### Documentation

- [Product overview and flows](FrontEnd/docs/Product.md)
- [Product and experience decisions](FrontEnd/docs/Decisions.md)
- [Frontend stack and tools](FrontEnd/docs/Tools.md)
