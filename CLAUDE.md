# Katsuflow (repo: dojoflow)

Gestão de mensalidades e graduações para academias de artes marciais.

## Stack
- Backend: Python 3, FastAPI, SQLAlchemy 2 (async), Alembic, PostgreSQL 17
  (psycopg 3), Celery 5 + Redis, pwdlib/argon2, PyJWT. Gerenciador: Poetry
- Frontend (`frontend/`): React 19, Vite 8, TypeScript 6, Tailwind 4,
  shadcn/radix, react-router 8, react-hook-form + zod, openapi-fetch. npm
- CI: `.github/workflows/backend.yml` (ruff, typos, migrações, pytest)

## Comandos
Backend (raiz):
- Banco: `docker compose up -d postgres` (Postgres :5434, Redis :6380)
- Migrações: `poetry run alembic upgrade head` (após cada git pull)
- Dev API: `poetry run task run` (:8000)
- Testes: `poetry run task test` (pytest -n auto); cobertura: `task cov`
- Lint/format: `poetry run task lint` / `task format` / `task fix`; `task typos`
- Dados de teste: `poetry run python -m dojoflow.commands.seed_demo --help`
Frontend (`frontend/`):
- Dev: `npm run dev` (:5173, repassa /api para :8000); schema: `npm run gen:api`
- Build: `npm run build`; lint: `npm run lint`; tipos: `npx tsc -b`
- e2e: Playwright está nas dependências, mas ainda não há testes nem config
Produção: `docker compose -f compose.prod.yml up -d --build`

## Estrutura
- src/dojoflow/api/routes/ — rotas FastAPI, uma por domínio
- src/dojoflow/services/ — regras de negócio
- src/dojoflow/repositories/ — acesso ao banco
- src/dojoflow/models/ e schemas/ — tabelas SQLAlchemy e schemas Pydantic
- src/dojoflow/integrations/ — InfinitePay, e-mail, CEP
- src/dojoflow/worker/ e jobs/ — Celery e tarefas agendadas
- src/dojoflow/commands/ — create_academy, seed_demo
- migrations/versions/ — migrações Alembic
- tests/ — espelha src (api, services, repositories, worker...)
- devtools/ — factories e seeds; deploy/ — Caddyfile e env de produção
- frontend/src/features/<dominio>/ — api.ts, hooks.ts, schemas.ts, components/, pages/
- frontend/src/components/ — componentes compartilhados; ui/ = shadcn
- specs/  — requisitos, design e tasks por feature. Congela depois de implementado.
- design/ — telas HTML para aprovação. Quem implementa lê como especificação, não edita.
- docs/seguranca/ — relatórios de pentest local (`AAAA-MM-DD-<spec>.md`)

## Convenções
- Python: ruff, linha de 79 colunas, aspas simples, imports ordenados
- Código e commits em inglês (`feat:`, `fix:`, `chore:`); UI, comentários e specs em pt-BR
- Backend em camadas: route → service → repository; um arquivo por entidade
- Schemas de API em `*_api.py`; schemas de domínio sem sufixo
- Testes de backend precisam do Postgres (cada worker xdist usa seu próprio banco)
- Frontend: nunca escrever arquivos com `cat >` enquanto o Vite roda (use Edit/Write)
- Branches `feat/*`, `fix/*`, `chore/*`, com PR; commits e PRs sem assinatura do Claude

## Limites
- Quem desenha escreve só em design/. Quem implementa escreve só no código.
- Nunca editar spec já marcada como implementada.
- Nunca commitar direto na main.
- Ao subir a major de uma dependência listada em Stack, atualize a linha dela aqui.

## Ao terminar qualquer tarefa
Atualize CONTEXTO.md: sobrescreva o que mudou, não acrescente histórico.
Se o arquivo passar de 40 linhas, você está logando em vez de resumindo.
