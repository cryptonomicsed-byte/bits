# R-bits-01 — Inventory and proposed plan

Snapshot date: 2026-12-08. Fork `cryptonomicsed-byte/bits`, default branch `main`, commit `aca152091f` (2026-11-04, merge of upstream PR #10). Compared with `harsh071/bits`: ahead 0, behind 0. No open pull requests. Issues are disabled on the fork.

This file is the starter-row deliverable. It does not mark the checklist row done. Owner approval (Bino) is still required before the row is ticked.

## Language (checklist line is stale)

The checklist still says "now: no code language". That is out of date. GitHub's language badge can still read empty because the tree is mostly TypeScript source plus a lockfile, but the repo is a real workspace:

| Fact | Value |
| --- | --- |
| Package manager | pnpm `11.9.0` (`packageManager` in root `package.json`) |
| Language | TypeScript `7.0.2` at the root; desktop shell is plain JavaScript |
| Runtime | Node `>=24` (built-in SQLite called out in the README) |
| Workspace | `apps/*` and `packages/*` (`pnpm-workspace.yaml`) |
| License | MIT (README) |
| Data on a machine | `~/.bits` (override `BITS_HOME`) |

## What is in the tree

| Path | Package | Role |
| --- | --- | --- |
| `apps/daemon` | `@bits/daemon` `0.1.0` | Always-on agent: queue, durable turns, Sentinel, memory, routines, connectors, voice, HTTP/SSE. Dev and start use `node --env-file-if-exists=../../.env`. Tests: `node --test test/*.test.ts`. |
| `apps/web` | `@bits/web` `0.1.0` | React 19 + Vite chat, generative UI, memory view, voice, quick-ask overlay. |
| `apps/desktop` | `@bits/desktop` `0.1.0` | Electron 45 tray, global hotkey, notifications. No typecheck (plain JS). |
| `packages/protocol` | `@bits/protocol` `0.1.0` | Shared message, event, and UI-catalog types. |
| `packages/computer` | `@bits/computer` `0.1.0` | Browser control over CDP; holds outgoing writes for review. Has tests. |
| `docs/ARCHITECTURE.md` | — | How the agent is put together. |
| `docs/api.md` | — | Daemon REST + SSE contract. |
| `scripts/` | — | `service:install` / `service:uninstall` (`scripts/install-service.mjs`). |
| `vendor/` | — | Local tarball `@agentable-ui/motion` `0.1.0`. |
| `.env.example` | — | Names of model keys only. Do not commit a filled `.env`. |

Root scripts: `pnpm dev` (daemon on port 7077 and web on 5320), `pnpm dev:desktop`, `pnpm build`, `pnpm test`, `pnpm typecheck`.

Daemon dependencies worth naming (versions pinned in `apps/daemon/package.json`): AI SDK `ai` `7.0.148`, Anthropic and OpenAI providers, MCP SDK `1.32.1`, Hono, workspace packages `@bits/computer` and `@bits/protocol`.

## How it behaves today (from the README, not re-run here)

- A background daemon keeps working when the app is closed. Turns are saved step by step so a crash can resume and finished tools do not run twice.
- Risky actions go through Sentinel. Memory is Markdown under `~/.bits` plus SQLite search.
- Models: Anthropic, OpenAI, or local via Ollama / LM Studio. Apps connect with MCP (OAuth or a pasted key). Secrets stay in `~/.bits/secrets.enc`. The key file, when used, is mode 0600. This inventory does not open that file.
- Optional Telegram pairing and a morning-brief routine. Tests documented as `pnpm --filter @bits/daemon test`.

## Proposed plan

Stay docs-and-fork hygiene until Bino accepts this inventory. Do not merge this pull request from the overseer seat, and do not tick `R-bits-01` in Eco Control Center from this change.

1. **Record the language.** Treat bits as a pnpm/TypeScript workspace (desktop JS is the one exception). Drop "no code language" from the checklist wording when the row is closed.
2. **Keep the fork identical to upstream until there is a local change.** `main` matches `harsh071/bits` at `aca152091f`. Later product work branches from that commit. Do not rewrite history.
3. **First code slice, only after approval.** Run the existing daemon and computer tests on Node 24 (`pnpm --filter @bits/daemon test` and `pnpm --filter @bits/computer test`) and file the result. No new features in that slice.
4. **Second slice, only if tests pass.** A short operator note in `docs/` for `pnpm dev` (ports 7077 and 5320, `BITS_HOME`, secrets stay out of git). Product changes (voice, Sentinel, MCP) wait for a later checklist row.
5. **Out of scope for this fork's starter row.** Service restarts, deploys, host edits, payments, trading, on-chain writes, and any Eco Control Center gate files (`C-05`, `agent-layer/ecc-gate` integration or writes).

## Acceptance still open

Written here: inventory and plan. Still missing: Bino's approval. Evidence for the row is this document's pull request link.
