---
type: doc
name: project-overview
description: High-level overview of the project, its purpose, and key components
category: overview
generated: 2026-05-14
status: filled
scaffoldVersion: "2.0.0"
---

## Project Overview

`frappe_docker` é o repositório oficial de orquestração Docker do
Frappe Framework e do ERPNext. Ele não contém código de aplicação:
empacota as releases upstream em imagens, expõe um `compose.yaml`
base + biblioteca de `overrides/`, hospeda um site VitePress em
`docs/` e mantém uma suíte de testes de integração em `tests/`.

Em cima desse upstream, este fork mantém a área `nxz/`, com scripts
e overrides usados pelo time NEXUZ/AI para subir benches locais com
chaves de API rotativas e o app `payments` instalado.

## Codebase Reference

> **Semantic Snapshot**: use `context({ action: "getMap", section: "all" })`
> para gerar stack, camadas, arquivos-chave e dependências em tempo
> real. Os comentários abaixo apenas resumem o snapshot atual.

- `README.md` — ponto de entrada upstream.
- `docs/getting-started.md` (~32 KB) e o site VitePress
  `docs/01-getting-started/` … `docs/09-concepts/`.
- `docs/nxz/` — guia operacional do fork NXZ (lifecycle,
  apps-workflow, access-contract, api-access, troubleshooting).
- `CONTRIBUTING.md`, `MAINTAINERS.md`, `CODE_OF_CONDUCT.md`,
  `AGENTS.md`.

## Quick Facts

- Root: `/home/walterfrey/Documentos/code/frappe_docker`.
- Linguagens: Python, YAML, Shell, Dockerfile, Markdown.
- Licença: MIT.
- Branch principal: `main` (trunk-based, PRs revisados).
- Estilo de commit: conventional (`fix:`, `feat:`, `docs:`,
  `chore:`); o fork prefixa com escopo `nxz` quando aplicável.
- CI: GitHub Actions, 8 workflows em `.github/workflows/`.
- Imagens publicadas em `frappe/erpnext` no Docker Hub via os
  workflows de build.
- Semantic snapshot: `context({ action: "getMap", section: "all" })`.

## Entry Points

- `compose.yaml` — compose base de produção.
- `pwd.yml` — stack de demonstração (Play with Docker).
- `images/production/Containerfile` — build padrão.
- `images/custom/Containerfile` e `images/layered/Containerfile`
  — customizações downstream.
- `images/bench/Dockerfile` — imagem de desenvolvimento (bench).
- `development/installer.py` — CLI auxiliar para criar bench e site
  de desenvolvimento.
- `nxz/up.sh`, `nxz/down.sh`, `nxz/reset.sh`, `nxz/build.sh`,
  `nxz/gen-api-key.sh` — lifecycle do fork NXZ.
- `nxz/compose.create-site.yaml` — compose auxiliar para criar
  sites do NXZ.

## Key Exports

Serviços compose expostos por `compose.yaml`:
`configurator`, `backend`, `frontend`, `websocket`, `queue-short`,
`queue-long`, `scheduler`.

Helpers de teste em `tests/`:

- `Compose`, `check_url_content`, `wait_for_url` em
  `tests/utils.py`.
- `S3ServiceResult` e fixtures pytest `env_file`, `compose`,
  `frappe_setup`, `frappe_site`, `erpnext_setup`, `erpnext_site`,
  `postgres_setup`, `python_path`, `s3_service` em
  `tests/conftest.py`.
- Suíte de integração: `test_endpoints`, `test_assets_endpoint`,
  `test_files_reachable`, `test_files_html_security_headers`,
  `test_frappe_connections_in_backends`, `test_push_backup`,
  `test_https`, `TestErpnext`, `TestPostgres`,
  `test_links_in_backends` em `tests/test_frappe_docker.py`.

## File Structure & Code Organization

```
frappe_docker/
├── compose.yaml             # compose base de produção
├── pwd.yml                  # demo Play-with-Docker
├── docker-bake.hcl          # spec buildx para todas as imagens
├── example.env              # variáveis de referência
├── install_x11_deps.sh      # helper X11 para containers de dev
├── images/                  # 4 variantes de imagem
│   ├── production/Containerfile
│   ├── custom/Containerfile
│   ├── layered/Containerfile
│   └── bench/Dockerfile
├── overrides/               # 17 overrides compose
├── docs/                    # site VitePress (seções 01-09 + nxz/)
├── tests/                   # suíte de integração pytest
├── development/             # installer.py + devcontainer VS Code
├── devcontainer-example/    # devcontainer standalone
├── resources/               # helpers usados por imagens/overrides
├── nxz/                     # fork NXZ: scripts de lifecycle + apps.json
└── .github/workflows/       # 8 workflows de CI
```

## Technology Stack Summary

- Docker Engine + `docker compose` v2.
- Docker Buildx + `docker-bake.hcl` para builds multi-target.
- Python 3.10.6 (lint CI), 3.11.6 (imagem v15), 3.14.2 (imagem v16).
- Node.js 20.19.2 (imagem v15), 24.12.0 (imagem v16).
- VitePress + pnpm para o site (`docs/package.json`,
  `docs/pnpm-lock.yaml`).
- Pre-commit: black, isort, pyupgrade, prettier, codespell,
  shellcheck, shfmt.
- GitHub Actions com workflow reutilizável `docker-build-push.yml`.
- Pytest + httpx/requests para testes de integração.

## Core Framework Stack

- **Runtime de imagens:** Debian Bookworm (slim) com bench, gunicorn,
  socketio e nginx empacotados pelo Frappe upstream.
- **Banco:** MariaDB (default) ou Postgres, selecionados via
  overrides `mariadb*.yaml` ou `postgres.yaml`.
- **Cache/fila:** Redis (override `redis.yaml`), com filas separadas
  para queue-short e queue-long.
- **Reverse proxy:** Traefik (`traefik*.yaml`) ou nginx-proxy
  (`nginxproxy*.yaml`), com opção `noproxy.yaml`.

## UI & Interaction Libraries

- O site `docs/` usa VitePress com tema padrão; assets em
  `docs/.vitepress/` e `docs/public/`.
- `install_x11_deps.sh` instala dependências X11 para containers de
  dev que rodam o cliente do VS Code com GUI.

## Development Tools Overview

- `development/installer.py` — cria bench, instala apps e gera site
  de desenvolvimento.
- `development/vscode-example/` — devcontainer pronto para abrir o
  bench no VS Code.
- `nxz/up.sh`, `nxz/down.sh`, `nxz/reset.sh` — lifecycle do fork
  NXZ; `nxz/gen-api-key.sh` rotaciona `api_key`/`api_secret`.
- Ver `tooling.md` para a referência completa de comandos.

## Getting Started Checklist

1. Instalar Docker Engine e Docker Compose v2.
2. Clonar o repo e copiar `example.env` para `.env`; revisar
   `ERPNEXT_VERSION`, `DB_PASSWORD` e variáveis de proxy.
3. Subir a demo: `docker compose -f pwd.yml up -d`.
4. Ler `docs/getting-started.md` para um passo a passo de produção.
5. Compor overrides de proxy e DB de `overrides/` com o `compose.yaml`
   base conforme a topologia desejada.
6. (Opcional) Abrir o repo no VS Code com o devcontainer em
   `development/vscode-example/` para desenvolvimento via bench.
7. (NXZ) Rodar `nxz/up.sh` para subir o bench local; usar
   `nxz/gen-api-key.sh <usuario>` para gerar credenciais.

## Next Steps

- Arquitetura: `.context/docs/architecture.md`.
- Topologia de requests e serviços: `.context/docs/data-flow.md`.
- Processo e branching: `.context/docs/development-workflow.md`.
- Testes: `.context/docs/testing-strategy.md`.
- Superfície de segurança: `.context/docs/security.md`.
- Tooling: `.context/docs/tooling.md`.
- Glossário: `.context/docs/glossary.md`.
