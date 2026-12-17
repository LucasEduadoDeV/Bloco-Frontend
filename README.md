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
