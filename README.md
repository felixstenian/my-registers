# my-registers

Aplicação web **Full Stack (monorepo)** para registro diário de alimentação, hidratação e atividade física por meio de chat com **IA multimodal** (Anthropic Claude via `tool_use`).

> **Status do projeto:** MVP funcional completo. O projeto esteve hospedado anteriormente em VPS com Docker, Nginx e TLS (Certbot) e é mantido público para consulta de código e portfólio.

---

## Destaques de Engenharia

* **IA Multimodal Estruturada:** Integração com Anthropic Claude (`claude-sonnet-4-6`) utilizando `tool_use` para interpretar linguagem natural e mídia (imagens), convertendo em registros estruturados.
* **Back-end Assíncrono & Seguro:** API em **FastAPI** com arquitetura em camadas (`routes → services → repositories → models`), **SQLAlchemy 2.0 (async)**, migrations com **Alembic** (10 versões), hash de senha com **Argon2** e autenticação via **JWT** em cookies.
* **PWA Offline-First:** Front-end em **Next.js (App Router)** + **React 19** + **Serwist** (Service Worker com estratégias `NetworkOnly` para `/api/*`, `NetworkFirst` com fallback `/offline` para HTML e `StaleWhileRevalidate` para estáticos).
* **Infraestrutura Containerizada:** Ambiente isolado com **Docker Compose** (local, E2E e produção), **PostgreSQL 16**, **MinIO (S3-compatible)**, proxy reverso **Nginx** com HTTPS/OCSP stapling e scripts de backup/restore.
* **Qualidade & CI/CD:** Pipeline no **GitHub Actions** executando `ruff`, `mypy`, `pytest`, `typecheck`, `lint`, build, verificação estática do Service Worker (`verify:sw`) e testes **E2E com Playwright**, além de deploy automatizado via SSH com smoke test em `/api/health`.
* **Spec-Driven Development:** Documentação técnica e decisões arquiteturais organizadas em `.specify/` e `specs/`.

---

## Stack Técnica

* **Frontend (`apps/web`):** Next.js (App Router), React 19, TypeScript, Tailwind CSS, Serwist (PWA), Playwright (E2E).
* **Backend (`apps/api`):** Python 3.12 (`uv`), FastAPI, Pydantic v2, SQLAlchemy 2.0 (asyncpg), Alembic, Argon2, JWT (`python-jose`), Anthropic SDK, boto3, Pillow, Typer (CLI).
* **Dados & Storage:** PostgreSQL 16 e MinIO (S3-compatible).
* **Infra & DevOps:** Docker, Docker Compose, Nginx, Certbot (Let's Encrypt), GitHub Actions (CI/CD).

---

## Arquitetura do Monorepo

Gerenciado com **pnpm workspaces** (`pnpm@10.12.1`):

```text
.
├── .github/workflows/    # CI (api, web, e2e) e CD (deploy SSH + smoke test)
├── .specify/memory/      # Princípios e constituição do projeto
├── apps/
│   ├── api/              # FastAPI (routes, services, repositories, models, alembic, cli)
│   └── web/              # Next.js App Router + PWA (login, chat, day, weekly, offline)
├── docs/                 # Navegação e documentação arquitetural
├── infra/                # Configurações Nginx (TLS 1.2/1.3, headers de segurança)
├── scripts/              # Bootstrap, backups (Postgres/MinIO), restore e checks
├── specs/                # Especificações (spec.md, plan.md, tasks.md, research.md)
└── app_plan.md           # Design técnico canônico
```

### Principais Rotas da Aplicação
* **Web:** `/login`, `/chat`, `/day`, `/weekly`, `/offline`
* **API:** `health`, `auth`, `media`, `chat`, `records`, `days`, `weekly`, `nutrient_facts`

---

## Capturas de Tela

> *Adicione aqui 2 ou 3 prints da aplicação (`/chat`, `/day`, `/weekly`) em `docs/screenshots/` para quem visitar o repositório visualizar a interface mesmo sem deploy ativo.*

---

## Desenvolvimento Local

### Pré-requisitos
* **Docker** e **Docker Compose**
* **uv** (`brew install uv`)
* **Node.js 20+** e **pnpm**

### Modo recomendado (macOS / loop rápido)
Sobe a infraestrutura (`PostgreSQL` + `MinIO`) em Docker e executa API e Web diretamente no host:

```bash
# 1) Subir infraestrutura (Postgres + MinIO)
pnpm infra:up

# 2) Backend (em outro terminal)
cd apps/api
cp .env.example .env    # Configure ANTHROPIC_API_KEY para usar o chat com IA
uv sync
uv run alembic -c alembic.ini upgrade head
uv run python -m app.cli bootstrap
uv run uvicorn app.main:app --reload

# 3) Frontend (em outro terminal)
cd apps/web
pnpm install
NEXT_PUBLIC_API_URL=http://localhost:8000 pnpm dev
```

### Modo alternativo (tudo em Docker)
```bash
cp .env.example .env
pnpm compose:up
```

### Atalhos úteis (raiz do projeto)
| Script | O que faz |
| :--- | :--- |
| `pnpm infra:up` | Sobe Postgres e MinIO em background |
| `pnpm infra:down` | Para os containers |
| `pnpm infra:reset` | Para os containers e apaga volumes (reset do banco) |
| `pnpm dev:api` | Inicia o Uvicorn com hot reload |
| `pnpm dev:web` | Inicia o servidor de desenvolvimento do Next.js |
| `pnpm db:migrate` | Executa `alembic upgrade head` |
| `pnpm db:bootstrap` | Executa o seed/bootstrap administrativo idempotente |

### Portas locais
| Serviço | URL |
| :--- | :--- |
| Frontend | `http://localhost:3000` |
| API (Swagger Docs) | `http://localhost:8000/docs` |
| API (Health Check) | `http://localhost:8000/health` |
| MinIO S3 | `http://localhost:9000` |
| MinIO Console | `http://localhost:9001` |
| PostgreSQL | `localhost:5432` |

*Credenciais padrão de desenvolvimento:* MinIO `minio_dev` / `minio_dev_secret` | Admin `admin@example.com` / `adminadmin`.

---

## Testes e Qualidade

* **API:** `ruff check`, `ruff format --check`, `mypy` e `pytest` (`pytest-asyncio`)
* **Web:** `tsc --noEmit`, ESLint 9, build e `pnpm --filter web verify:sw`
* **E2E:** Stack isolada via `docker-compose.e2e.yml` executando **Playwright** (`pnpm --filter web test:e2e`)

---

## Documentação de Referência (Spec-Driven Development)

Para entender as decisões técnicas e invariantes do sistema, consulte na ordem:
1. `.specify/memory/constitution.md` — princípios inegociáveis
2. `specs/001-mvp-registro-diario/spec.md` — requisitos e invariantes
3. `specs/001-mvp-registro-diario/plan.md` — plano técnico
4. `specs/001-mvp-registro-diario/tasks.md` — tarefas atômicas por fase
5. `specs/001-mvp-registro-diario/research.md` — ADRs
6. `app_plan.md` e `docs/architecture.md` — design técnico completo e visão geral