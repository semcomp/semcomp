# Semcomp — Site Público, Backoffice e Backend

Plataforma oficial da **Semcomp** (Semana da Computação do ICMC-USP). Este repositório, na branch `new-site`, concentra tudo o que roda por trás do evento: o **site do participante**, o **painel administrativo (backoffice)** e a **API** que alimenta os dois.

O que a plataforma resolve:

- divulgação do evento (home, patrocinadores, equipe, FAQ, cronograma);
- cadastro e login de participantes, com verificação de e-mail;
- inscrição em atividades com vagas limitadas e **fila de espera**;
- **loja** de kits, coffees e combos com pagamento via **PIX (Mercado Pago)**;
- controle de **presença** por QR Code e cálculo automático da taxa de presença;
- jogo de enigmas (**Riddle**) em equipes;
- operação do evento: permissões por seção, entregas de kits/crachás, avisos, dashboard de métricas.

---

## Sumário

- [Arquitetura](#arquitetura)
- [Estrutura do repositório](#estrutura-do-repositório)
- [Início rápido](#início-rápido)
- [Variáveis de ambiente](#variáveis-de-ambiente)
- [Backend (API)](#backend-api)
- [Front-site (participante)](#front-site-participante)
- [Front-backoffice (administração)](#front-backoffice-administração)
- [Autenticação e permissões](#autenticação-e-permissões)
- [Comandos do Makefile](#comandos-do-makefile)
- [Ferramentas auxiliares (`tools/`)](#ferramentas-auxiliares-tools)
- [Deploy e CI](#deploy-e-ci)
- [Convenções de contribuição](#convenções-de-contribuição)
- [Limitações conhecidas](#limitações-conhecidas)
- [Documentação complementar](#documentação-complementar)

---

## Arquitetura

```mermaid
flowchart LR
    P([Participante]) --> FS["front-site<br/>React + Vite<br/>:5173"]
    A([Organização]) --> BO["front-backoffice<br/>React + Vite<br/>:5174/admin"]
    FS -->|"REST + JWT do site"| API
    BO -->|"REST + JWT do backoffice"| API
    API["backend<br/>Go + Gin + GORM<br/>:4000"] --> DB[("PostgreSQL 15")]
    API -->|"PIX + webhook"| MP[Mercado Pago]
    API -->|"SMTP"| MAIL[Servidor de e-mail]
    API --> UP[("uploads/<br/>volume Docker")]
```

| Pacote             | Stack principal                                     | Porta (dev)           | Papel                              |
| ------------------ | --------------------------------------------------- | --------------------- | ---------------------------------- |
| `backend`          | Go 1.25, Gin, GORM, PostgreSQL 15, JWT              | `4000`                | API REST, regras de negócio, dados |
| `front-site`       | React 19, TypeScript, Vite 7, Tailwind 4            | `5173`                | Site público e área do participante |
| `front-backoffice` | React 19, TypeScript, Vite 8, Tailwind 4, shadcn/ui | `5174` (base `/admin`) | Painel administrativo              |

Em produção, o `nginx` do `front-site` serve o SPA e faz proxy de `/api/` para o container do backend. O backoffice é servido sob `/admin/`.

---

## Estrutura do repositório

```
.
├── new-site/
│   └── packages/
│       ├── backend/            # API (Go)
│       │   ├── cmd/api/        # entrypoint da API (main.go: migrations, DI, rotas)
│       │   ├── cmd/seed/       # binário de seed de dados de exemplo
│       │   ├── internal/       # módulos de domínio (handler → service → repository)
│       │   ├── docs/           # Swagger gerado pelo swag (não editar à mão)
│       │   └── scripts/        # unseed.sql
│       ├── front-site/         # site do participante (React)
│       ├── front-backoffice/   # painel admin (React)
│       ├── .context_brain/     # wiki interna (vault Obsidian) com a documentação detalhada
│       ├── docker-compose.yml
│       └── Makefile
├── tools/                      # scripts Python: crachás, e-mails, exportação de tabelas
├── .github/                    # workflows e templates de issue
├── commitlint.config.js        # Conventional Commits
└── README.md
```

> **Atenção:** o código vive em `new-site/packages/`. Todos os comandos `make` e `docker compose` abaixo devem ser executados a partir desse diretório.

---

## Início rápido

### Pré-requisitos

| Ferramenta       | Necessária para                  | Observação                                   |
| ---------------- | -------------------------------- | -------------------------------------------- |
| Docker + Compose | Subir o stack inteiro            | Caminho recomendado                          |
| Go 1.25+         | Rodar o backend fora do Docker   | Só no desenvolvimento local                  |
| Node.js + npm    | Rodar os frontends fora do Docker | O Dockerfile usa Node 20                     |
| PostgreSQL       | Banco de dados                   | Incluído no Compose (imagem `postgres:15`)   |

### Com Docker (recomendado)

```bash
git clone -b new-site https://github.com/semcomp/semcomp.git
cd semcomp/new-site/packages

cp backend/.env.example backend/.env      # preencha os valores (veja a seção de variáveis)
cp front-site/.env.example front-site/.env
cp front-backoffice/.env.example front-backoffice/.env

make build                                 # sobe db, backend, site e backoffice
```

| Serviço    | URL                                         |
| ---------- | ------------------------------------------- |
| Site       | http://localhost:5173                       |
| Backoffice | http://localhost:5174/admin                 |
| API        | http://localhost:4000                       |
| Swagger    | http://localhost:4000/swagger/index.html    |

No primeiro start o backend cria o admin padrão a partir de `ADMIN_EMAIL` / `ADMIN_PASSWORD`; use essas credenciais para entrar no backoffice.

Para popular o banco com dados de exemplo (usuários, eventos, produtos, vendas, riddles...):

```bash
make seed      # insere dados [SEED]; usuários de teste usam a senha senha123
make unseed    # remove tudo que o seed criou
```

### Sem Docker (desenvolvimento)

**1. Banco de dados.** Use um PostgreSQL local:

```bash
sudo -u postgres psql -c "CREATE USER semcomp WITH PASSWORD '123456';"
sudo -u postgres psql -c "CREATE DATABASE semcompdb OWNER semcomp;"
```

> O serviço `db` do `docker-compose.yml` **não publica a porta 5432** no host. Por isso, rodar só o `db` via Compose não basta para um backend executado fora do Docker, a não ser que você adicione `ports: ["5432:5432"]` ao serviço localmente.

**2. Backend** (`DB_HOST=localhost` no `.env`):

```bash
cd backend
cp .env.example .env
go run cmd/api/main.go          # http://localhost:4000
```

**3. Front-site:**

```bash
cd front-site
cp .env.example .env            # VITE_DEBUG_MODE=true
npm install
npm run dev                     # http://localhost:5173
```

**4. Front-backoffice:**

```bash
cd front-backoffice
cp .env.example .env
npm install
npm run dev                     # http://localhost:5174/admin/
```

---

## Variáveis de ambiente

Os segredos são compartilhados internamente pela equipe de desenvolvimento. Nunca faça commit de `.env`.

### Backend — `backend/.env`

| Variável                                     | Descrição                                                          | Exemplo                                   |
| -------------------------------------------- | ------------------------------------------------------------------ | ----------------------------------------- |
| `DB_HOST`                                    | Host do PostgreSQL (`db` no Docker, `localhost` fora dele)         | `db`                                      |
| `DB_PORT`                                    | Porta do PostgreSQL                                                | `5432`                                    |
| `DB_USER` / `DB_PASSWORD` / `DB_NAME`        | Credenciais e nome do banco                                        | `semcomp` / `123456` / `semcompdb`        |
| `JWT_SECRET`                                 | Segredo para assinar JWT (HS256)                                   | —                                         |
| `JWT_EXPIRES_IN_HOURS`                       | Validade do token                                                  | `24`                                      |
| `ADMIN_EMAIL` / `ADMIN_PASSWORD`             | Admin padrão, criado no startup se não existir                     | —                                         |
| `FRONTEND_URL`                               | URL do site, usada nos links dos e-mails                           | `http://localhost:5173`                   |
| `BACKEND_URL`                                | URL pública da API                                                 | `http://localhost:4000`                   |
| `SMTP_HOST` / `SMTP_PORT`                    | Servidor SMTP                                                      | `smtp.example.com` / `587`                |
| `SMTP_USER` / `SMTP_PASSWORD` / `SMTP_FROM`  | Credenciais e remetente                                            | —                                         |
| `EMAIL_VERIFICATION_TOKEN_EXPIRES_IN_HOURS`  | Validade do token de verificação de e-mail                         | `24`                                      |
| `EMAIL_VERIFICATION_RESEND_COOLDOWN_SECONDS` | Intervalo mínimo entre reenvios                                    | `60`                                      |
| `EMAIL_VERIFICATION_MAX_RESENDS_PER_DAY`     | Máximo de reenvios por dia                                         | `5`                                       |
| `MERCADOPAGO_ACCESS_TOKEN`                   | Token de acesso do Mercado Pago (PIX)                              | `APP_USR-...`                             |
| `MERCADOPAGO_WEBHOOK_SECRET`                 | Segredo de validação do webhook                                    | —                                         |
| `CACHE_TTL_SECONDS`                          | TTL do cache em memória das rotas públicas (padrão `300`)          | `300`                                     |

Sem `SMTP_*` o envio de e-mail falha, mas o restante da API funciona. Sem `MERCADOPAGO_*` os fluxos de pagamento não funcionam.

### Frontends — `front-site/.env` e `front-backoffice/.env`

| Variável          | Descrição                                       | Dev    | Produção |
| ----------------- | ----------------------------------------------- | ------ | -------- |
| `VITE_DEBUG_MODE` | Escolhe a base URL da API usada pelo frontend   | `true` | ausente/`false` |

Com `VITE_DEBUG_MODE=true` as chamadas vão para `http://localhost:4000`; caso contrário, para `https://semcomp.icmc.usp.br/api`. A lógica está em `src/constants/ApiURL.tsx` de cada frontend.

> **`DB_HOST`:** use `db` quando o backend roda via Docker Compose e `localhost` quando roda direto na máquina.

---

## Backend (API)

**Stack:** Go 1.25 · Gin · GORM + driver pgx · PostgreSQL 15 · `golang-jwt/v5` · bcrypt (`x/crypto`) · `gomail` · `swaggo` (Swagger) · `gin-contrib/cors`.

### O que acontece no startup

`cmd/api/main.go` conecta ao Postgres (10 tentativas, 3 s entre elas), executa o `AutoMigrate`, garante a extensão `unaccent` (busca sem acento), cria as tabelas do jogo de enigmas via SQL manual, inicializa o admin padrão, semeia as permissões de todos os usuários e os pesos de presença, e recalcula as taxas de presença. Também inicia um *sweeper* que, a cada minuto, expira PIX pendentes vencidos.

### Padrão de módulos

Cada módulo de `internal/` segue `model → repository → service → handler`, com injeção de dependências manual (a fiação fica toda em `main.go`) e erros unificados via `apierrors.APIError`. Listagens paginadas usam o padrão `ListQuery` / `ListResult` (limit, offset, ordenação e busca).

| Módulo                                      | Responsabilidade                                                                                           |
| ------------------------------------------- | ---------------------------------------------------------------------------------------------------------- |
| `auth` / `authBackoffice`                   | Login do participante e do admin (admin devolve também as permissões)                                      |
| `user` / `userBackoffice`                   | Participantes (cadastro, perfil, verificação de e-mail, reset de senha, PAPFE, entrega de crachás) e admins |
| `event`                                     | Eventos (PK composta `name` + `init_date`)                                                                 |
| `signinEvent`                               | Inscrição em eventos, fila de espera, rotação e confirmação presencial                                     |
| `presence` / `presencesettings` / `presencerate` | Presenças, pesos por tipo de evento e cálculo automático da taxa de presença                          |
| `absenceJustification`                      | Justificativas de ausência com anexo e fluxo de aprovação                                                  |
| `product` / `sales`                         | Catálogo (KIT, COFFEE, COMBO), vendas, PIX via Mercado Pago, webhook, SSE de status, retirada de itens     |
| `riddle`                                    | Jogo de enigmas em sequência, equipes de até 5 pessoas e ranking                                           |
| `sponsor`                                   | Patrocinadores, pacotes por ano e contagem de cliques                                                      |
| `notice`                                    | Mural de avisos                                                                                            |
| `permission`                                | RBAC por seção (`R` / `RW`)                                                                                |
| `pages`                                     | Feature flags de páginas do site                                                                           |
| `dashboardbackoffice`                       | Métricas agregadas para o painel                                                                           |
| `sitestat`                                  | Contador de visitas                                                                                        |
| `log`                                       | Auditoria: toda requisição gera um `AuditLog`                                                              |
| `cache` / `middleware` / `providers` / `mailer` / `database` | Infra transversal                                                                         |

### Rotas

A montagem completa está em `cmd/api/main.go`. Em resumo:

- **Públicas:** `/register`, `/login`, `/forgot-password`, `/reset-password`, `/verify-email`, `/resend-verification`, `/events`, `/sponsors`, `/visit`, `/stats`, `/pages/availability`, `/webhook/mercadopago`.
- **Participante** (`/api/*`, JWT do site): perfil, PAPFE, justificativas, avisos, inscrições (`/signin-events`), produtos, vendas (`/sales`) e jogo (`/riddles`).
- **Backoffice** (`/admin/*`, JWT do backoffice + permissão por seção): CRUDs de usuários, eventos, presenças, inscrições, produtos, vendas, patrocinadores, avisos, riddles, permissões e páginas, além de `/admin/dashboard`.

Rotas públicas de leitura (`/events`, `/event/...`, `/sponsors`) passam por cache em memória, invalidado automaticamente quando um admin escreve no recurso.

### Regras de negócio que vale conhecer

- **Inscrições com vagas:** eventos com `has_signin` aceitam inscrições até `max_participants` (0 = sem limite). Acima disso o participante entra na fila de espera. Os status são `Inscrito`, `Lista de Espera`, `Aguardando Aprovação` e `Cancelado`.
- **Taxa de presença:** cada tipo de evento tem um peso configurável (padrão: Palestra = 1,0 e Vitrine = 0,5). Presença em evento não contável credita os eventos contáveis concomitantes. O recálculo é disparado a cada mudança em presenças, eventos, pesos ou justificativas.
- **Compra única:** coffees e combos travam o item por usuário (`consumed_items`); a trava é liberada quando o PIX expira ou a venda é cancelada.
- **Status de venda:** `PENDENTE`, `PAGO`, `REJEITADO`, `CANCELADO`, `REEMBOLSADO`, `EXPIRADO`. O status muda via webhook do Mercado Pago ou pelo sweeper, e o site acompanha por SSE (`/api/sales/:id/events`).
- **Presença em coffee** exige a compra do coffee daquele horário.
- **Uploads:** logos de patrocinadores são públicos (`/uploads/sponsors`). Comprovantes PAPFE e anexos de justificativa só saem por endpoints autenticados, e o nginx bloqueia o acesso direto.

### Documentação da API e testes

- **Swagger** em `/swagger/index.html`, protegido pela autenticação do backoffice. Gerado pelo `swag` a partir das anotações `@Summary` / `@Router` dos handlers.
- Vários módulos têm um `DOCS.md` próprio em `internal/<módulo>/`.

```bash
cd backend
go test ./...
```

Há testes em `auth`, `user`, `presence`, `presencerate`, `riddle`, `providers` e `middleware`.

### Adicionando um módulo

1. Crie `internal/meurecurso/{model,repository,service,handler}.go` seguindo o padrão acima.
2. Registre a entidade no `AutoMigrate` em `cmd/api/main.go`.
3. Instancie `repo → service → handler` em `main.go`.
4. Registre as rotas no grupo adequado, usando `pageMW(...)` (feature flag) e/ou `permMW(...)` (RBAC).
5. Se for uma seção nova do backoffice, inclua o nome em `permission.KnownSections`.
6. Valide pelo Swagger e com `go test ./...`.

---

## Front-site (participante)

**Stack:** React 19 · TypeScript · Vite 7 · Tailwind CSS 4 · React Router 7 (lazy routes) · Axios · GSAP, Framer Motion e Lenis (animações e scroll) · Embla Carousel · `react-qr-code` · componentes estilo shadcn/ui (Radix) · fontes via `@fontsource`.

### Páginas

| Rota                 | Conteúdo                                                                                         | Guards                  |
| -------------------- | ------------------------------------------------------------------------------------------------ | ----------------------- |
| `/`                  | Home: sobre, patrocinadores, equipe, FAQ, números, patrocinadores anteriores, contato           | —                       |
| `/cronograma`        | Programação do evento                                                                            | flag `cronograma`       |
| `/login`             | Login e cadastro                                                                                 | flag `login`            |
| `/reset-password`    | Redefinição de senha                                                                             | flag `login`            |
| `/verify-email`      | Confirmação de e-mail                                                                            | —                       |
| `/profile`           | QR Code de presença, inscrições, compras, PAPFE, justificativa de ausência e mural de avisos    | login + flag `login`    |
| `/loja`              | Catálogo de kits, coffees e combos                                                               | login + flag `loja`     |
| `/loja/carrinho`     | Carrinho                                                                                         | login + flag `loja`     |
| `/loja/checkout`     | Pagamento PIX (QR Code + acompanhamento do status)                                               | login + flag `loja`     |
| `/loja/pagamentos`   | Pagamentos pendentes                                                                             | login + flag `loja`     |
| `/riddle`            | Jogo de enigmas: criar/entrar em equipe e resolver em ordem                                      | login + flag `riddle`   |
| `*`                  | 404                                                                                              | —                       |

### Estrutura de `src/`

```
src/
├── api/          # client axios + um arquivo por domínio (auth, events, sales, riddle, ...)
├── assets/       # imagens (webp/avif com fallback) e fontes
├── components/   # componentes compartilhados + components/ui (primitivos)
├── contexts/     # Auth, Theme, Cart, Notification, FeatureFlags
├── hooks/        # hooks utilitários
├── lib/          # RequireAuth, setup do GSAP, constantes de domínio, utils
├── pages/        # uma pasta por página
├── routes/       # Routes.tsx (createBrowserRouter)
├── types/        # tipos TS compartilhados
└── main.tsx      # bootstrap
```

- **Alias:** `@/*` aponta para `src/*`.
- **Providers:** `FeatureFlagsProvider` em `main.tsx` (precisa existir antes do router); `Notification > Theme > Auth > Cart` em `App.tsx`.
- **Sessão:** JWT em `localStorage["semcomp-site-token"]`; tema em `localStorage["semcomp-theme"]` (claro/escuro).
- **Feature flags:** chaves `home`, `login`, `cronograma`, `profile`, `riddle`, `loja`, lidas de `GET /pages/availability`. A `home` é sempre ativa e, se a API falhar, o padrão é tudo habilitado.
- **Performance:** rotas e seções da Home com lazy loading, `manualChunks` no Vite, imagens responsivas, e nginx com gzip e cache longo para `/assets/`.

### Scripts

```bash
npm run dev              # servidor de desenvolvimento
npm run build            # tsc -b && vite build
npm run preview          # pré-visualiza o build
npm run images:convert   # converte imagens para webp/avif (scripts/convert-images.mjs)
```

### Adicionando uma página

1. Crie `src/pages/MinhaPagina/index.tsx` com `export default`.
2. Se puder ser ligada/desligada remotamente, adicione a chave em `types/FeatureKeyType.ts` e em `defaultFlags` (`FeatureFlagsContext.tsx`), e registre a flag no backend (`pages.NewService` em `main.go`).
3. Registre a rota em `routes/Routes.tsx` com lazy import, envolvendo em `RequireAuth` e/ou `FeatureGuard` conforme o caso.
4. Crie as chamadas em `src/api/` e os tipos em `src/types/`.
5. Se deve aparecer no menu, atualize `components/Header.tsx`.

---

## Front-backoffice (administração)

**Stack:** React 19 · TypeScript · Vite 8 · Tailwind CSS 4 · React Router 7 · Axios · Radix/shadcn · Recharts (dashboard) · `qr-scanner` (leitura de QR Code pela câmera).

Servido sob `/admin` (`base: '/admin/'` no Vite e `basename: "/admin"` no router).

### Seções

A tela `/home` mostra um card para cada seção em que o admin logado tem alguma permissão. Cada rota exige `RequireAuth` e `RequirePermission(section)`.

| Seção                        | Rota                      | O que faz                                                          |
| ---------------------------- | ------------------------- | ------------------------------------------------------------------ |
| Eventos                      | `/events`                 | CRUD de eventos e leitor de QR Code de presença por evento         |
| Usuários Semcomp             | `/semcomp-users`          | Participantes                                                      |
| Usuários Backoffice          | `/backoffice-users`       | Contas de administradores                                          |
| Participações                | `/participation`          | Presenças registradas                                              |
| Configurações Presença       | `/presence-settings`      | Peso de cada tipo de evento na taxa de presença                    |
| Inscrições                   | `/event-registration`     | Inscrições e filas de espera por evento                            |
| Confirmações de Inscrição    | `/confirm-registrations`  | Confirmação presencial de inscrições pendentes                     |
| Produtos                     | `/products`               | Kits, coffees e combos (criação em lote)                           |
| Vendas                       | `/sales`                  | Vendas e pagamentos                                                |
| Entregas                     | `/deliveries`             | Retirada de kits e entrega de crachás                              |
| PAPFE                        | `/papfe-documents`        | Revisão de comprovantes                                            |
| Justificativas de Ausência   | `/absence-justifications` | Análise de justificativas e anexos                                 |
| Patrocinadores               | `/sponsors`               | Patrocinadores e pacotes por ano                                   |
| Avisos                       | `/notices`                | Mural de avisos do site                                            |
| Riddles                      | `/riddles`                | Enigmas (inclui upload por CSV) e ranking de equipes               |
| Páginas                      | `/pages-availability`     | Liga/desliga páginas do site em tempo real                         |
| Permissões                   | `/permissions`            | Matriz de permissões por admin e seção                             |
| Dashboard ("Dados")          | `/dashboard`, `/dashboard/presence` | Métricas de participantes, presença, kits, coffees e vendas |

### Pontos de arquitetura

- **`CrudTable`** (`components/CrudTable.tsx`) é a tabela genérica usada na maior parte das páginas: busca, ordenação, paginação e modais de criar/editar/excluir, dirigida por uma lista de campos em `src/data/*CrudField.ts`. Funciona em modo client-side ou server-side.
- **Permissões na UI:** `useHasPermission(section, "R" | "RW")` controla o acesso à rota e a exibição dos botões de escrita (`canWrite`).
- **Sessão:** JWT em `localStorage["semcomp-backoffice-token"]`, com usuário e permissões também persistidos; as permissões são ressincronizadas com `GET /admin/permissions/me` ao restaurar a sessão.
- Não há dark mode nem feature flags no backoffice.

### Adicionando uma página CRUD

1. Garanta que a seção existe em `permission.KnownSections` (backend) e que há endpoints REST.
2. Crie `src/api/meuRecurso.ts` e exporte pelo barrel `src/api/index.ts`.
3. Defina o tipo em `src/types/` e os campos em `src/data/meuRecursoCrudField.ts`.
4. Adicione a entrada em `src/constants/Tabs.tsx` (o campo `section` deve ser **idêntico** ao nome no backend).
5. Crie `src/pages/MeuRecurso/index.tsx` seguindo `pages/Events/index.tsx`.
6. Registre a rota em `routes/Routes.tsx`, dentro de `RequireAuth`, envolvida por `RequirePermission`.

---

## Autenticação e permissões

Há dois fluxos JWT (HS256) totalmente isolados:

| Fluxo      | Login                | Token no `localStorage`    | Rotas protegidas |
| ---------- | -------------------- | -------------------------- | ---------------- |
| Site       | `POST /login`        | `semcomp-site-token`       | `/api/*`         |
| Backoffice | `POST /admin/login`  | `semcomp-backoffice-token` | `/admin/*`       |

O cadastro do participante exige **verificação de e-mail** (com limite de reenvios), e há fluxo de recuperação de senha por e-mail.

**RBAC do backoffice:** cada admin tem, para cada seção, nenhum acesso, `R` (leitura) ou `RW` (leitura e escrita). A lista de seções é fixa em `permission.KnownSections` e hoje cobre: Eventos, Usuários Backoffice, Usuários Semcomp, Participações, Configurações Presença, Permissões, Produtos, Páginas, Patrocinadores, Vendas, PAPFE, Riddles, Avisos, Justificativas de Ausência, Inscrições, Dashboard, Confirmações de Inscrição e Entregas. Seções novas são semeadas automaticamente para os admins existentes no startup.

Toda requisição é registrada pelo `AuditMiddleware`.

---

## Comandos do Makefile

Executar em `new-site/packages/`.

| Comando                  | Descrição                                                    |
| ------------------------ | ------------------------------------------------------------ |
| `make up`                | Sobe os containers sem rebuild                               |
| `make build`             | Sobe com rebuild das imagens                                 |
| `make down`              | Para e remove os containers                                  |
| `make restart`           | `down` + rebuild + `up`                                      |
| `make restart-fs`        | Recria apenas o `front-site`                                 |
| `make reset`             | Remove containers **e volumes** (apaga o banco) e reconstrói |
| `make ps`                | Status dos containers                                        |
| `make logs`              | Logs de todos os serviços                                    |
| `make logs-front` / `logs-backoffice` / `logs-backend` / `logs-db` | Logs por serviço       |
| `make bash-front` / `bash-backoffice` / `bash-backend` | Shell dentro do container              |
| `make psql`              | Cliente `psql` no container do banco                         |
| `make seed`              | Popula o banco com dados de exemplo (Semcomp 29)             |
| `make unseed`            | Remove os dados de seed                                      |

O `make seed` exige containers de pé; o `make unseed` exige só o `db`. Detalhes em [`backend/cmd/seed/README.md`](new-site/packages/backend/cmd/seed/README.md).

---

## Ferramentas auxiliares (`tools/`)

Scripts Python para operação do evento. Usam as credenciais de `backend/.env`.

```bash
cd tools
./setup.sh        # cria o venv e instala requirements (Pillow, qrcode, python-dotenv)
```

| Script                       | Uso                                                                                          |
| ---------------------------- | -------------------------------------------------------------------------------------------- |
| `exportar_tabela.py`         | Exporta uma tabela do Postgres (via `docker exec`) para JSON, ignorando colunas sensíveis    |
| `crachas/generate_crachas.py` | Gera crachás em massa (com QR Code) a partir de um JSON de usuários e do template `Cracha.png` |
| `emails/envio_emails.py`     | Envia e-mails individuais a partir de uma lista `.txt`, com modo de teste e log de enviados  |

Os arquivos `.json` e logs gerados são ignorados pelo Git por conterem dados pessoais.

---

## Deploy e CI

Workflows em `.github/workflows/`, executados em runner **self-hosted**:

| Workflow                | Gatilho                   | O que faz                                                                                         |
| ----------------------- | ------------------------- | ------------------------------------------------------------------------------------------------- |
| `sync-vm.yml`           | push em `new-site`        | Atualiza o clone na VM (`git reset --hard origin/new-site`) e roda `make restart` em `new-site/packages/` |
| `deploy-backend.yml`    | push em `main`            | Fluxo legado (`packages/server`)                                                                  |
| `deploy-frontend.yml`   | push em `main`            | Fluxo legado (`packages/app`)                                                                     |

Em produção o site fica em `https://semcomp.icmc.usp.br`, com a API atrás de `/api`.

---

## Convenções de contribuição

- **Commits:** [Conventional Commits](https://www.conventionalcommits.org/) (`feat:`, `fix:`, `chore:`...), validados via `commitlint`.
- **Issues:** use os templates em `.github/ISSUE_TEMPLATE/` (bug, feature, task, visual design).
- **Imports no frontend:** use o alias `@/...` em vez de caminhos relativos longos.
- **Backend:** mantenha as camadas `handler → service → repository`, retorne erros via `apierrors` e anote handlers novos com `@Summary` / `@Router` para o Swagger.

---

## Limitações conhecidas

- **Feature flags em memória:** o estado vive no processo Go e volta para "tudo habilitado" a cada restart do backend.
- **Carrinho em memória:** o `CartContext` não persiste; recarregar a página limpa o carrinho.
- **`POST /visit` sem rate limit:** o contador de visitas pode ser inflado por bots.
- **Riddle:** o struct `Riddle` carrega a resposta e só deve ser usado nas rotas de admin; endpoints do participante devem usar `PublicRiddle`. O upload por CSV substitui a fila inteira e é bloqueado enquanto houver equipes em andamento.
- **Compose:** o serviço `db` não expõe a porta 5432 no host (ver [Sem Docker](#sem-docker-desenvolvimento)).

---

## Documentação complementar

A pasta [`new-site/packages/.context_brain/`](new-site/packages/.context_brain/) é uma wiki (vault Obsidian) com o detalhamento por feature: arquitetura do backend, modelos de dados, providers, contextos do frontend, integração de API, loja e pagamentos, inscrições, PAPFE, riddle, dashboard, seed e mais. O ponto de entrada é `_wiki/index.md`.

Outros documentos úteis:

- [`new-site/packages/backend/README.md`](new-site/packages/backend/README.md) — mapa de módulos e execução local do backend
- [`new-site/packages/front-site/README.md`](new-site/packages/front-site/README.md) — detalhes do site
- [`new-site/packages/front-backoffice/README.md`](new-site/packages/front-backoffice/README.md) — detalhes do backoffice
- `new-site/packages/backend/internal/*/DOCS.md` — contratos de rotas por módulo