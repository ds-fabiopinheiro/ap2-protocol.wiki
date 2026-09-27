# Ambiente de homologação do AP2

Fork de `google-agentic-commerce/AP2` usado para homologar o protocolo AP2. O branch publicado é `homolog-deploy`; o `main` não é alterado.

Esta Wiki é um índice. O conteúdo fica nos arquivos do repositório, para que as mudanças passem por PR e revisão.

## Onde está cada informação

| Assunto | Onde |
|---|---|
| Regras do ambiente, estado dos PRs e limitações conhecidas | [`CLAUDE.md`](https://github.com/ds-fabiopinheiro/ap2-protocol/blob/homolog-deploy/CLAUDE.md) |
| Publicação (Space, Vercel, Supabase) | [`deploy/README.md`](https://github.com/ds-fabiopinheiro/ap2-protocol/blob/homolog-deploy/deploy/README.md) |
| Backlog v3–v6 (épicos, features, PBIs, tasks e estimativas) | [`docs/backlog/README.md`](https://github.com/ds-fabiopinheiro/ap2-protocol/blob/homolog-deploy/docs/backlog/README.md) |
| Cenários de teste (BDD) | [`docs/backlog/out/bdd`](https://github.com/ds-fabiopinheiro/ap2-protocol/tree/homolog-deploy/docs/backlog/out/bdd) |
| Issues da v3 | [Milestone v3](https://github.com/ds-fabiopinheiro/ap2-protocol/milestone/1) (issues #10 a #38) |
| Quadro do backlog | [Project "AP2 homologação — backlog"](https://github.com/users/ds-fabiopinheiro/projects/2) (privado) |

## Ambiente publicado (v2)

| Componente | Serviço |
|---|---|
| Frontend (web client) | Vercel, projeto `ap2-homolog-frontend` |
| Backend (Shopping Agent v2, merchant simulado) | Hugging Face Space `ds-fabiopinheiro/ap2-homolog-backend` |
| Banco (estado e logs) | Supabase, projeto `ap2-homolog-db` |

## Versões

| Versão | Branch | Situação |
|---|---|---|
| v2 | `homolog-deploy` | Publicada |
| v3 | `homolog-v3` | Planejada (milestone v3) |
| v4–v6 | `homolog-v4` … `homolog-v6` | Planejadas no backlog; issues ainda não criadas |