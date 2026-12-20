# OpenAgentic SDK (TypeScript)

Tool-first agent runtime for **TypeScript**, designed to run with consistent semantics in:

- Browsers (OPFS shadow workspace)
- Servers (with sandboxed host-native tool execution)

![OpenAgentic Demo Screenshot](./screenshot.png)

This repo is a TS port of the Python `openagentic-sdk`, but focuses on the smallest set of building blocks needed to run an agent end-to-end:

- event-sourced sessions (JSONL)
- multi-turn chat
- tool calling
- sandboxed tool execution via a **shadow workspace**
- streaming (provider deltas)

## Status

- v1: core primitives (events, sessions, tools, workspace)
- v2: runnable demos + guides (Node + Browser)

## Quickstart (Node)

Prereqs: Node.js 18+, pnpm 10+, `OPENAI_API_KEY`

```bash
pnpm install
OPENAI_API_KEY=... pnpm -C packages/demo-node start -- --project .
```

For OpenAI-compatible providers, set `OPENAI_BASE_URL` (must include `/v1`), e.g.:

```bash
OPENAI_API_KEY=... OPENAI_BASE_URL=https://your-provider.example/v1 pnpm -C packages/demo-node start -- --project .
```

CLI commands:

- `/status` shows the shadow-vs-real diff summary
- `/commit` writes shadow changes back to the real directory
- `/exit` quits

## Quickstart (Browser)

The browser demo runs the agent runtime in the browser and uses OPFS for the shadow workspace.
To avoid CORS issues and to keep API keys off the page, it calls OpenAI through a local proxy.

```bash
pnpm install
OPENAI_API_KEY=... pnpm -C packages/demo-proxy start
pnpm -C packages/demo-web dev
```

For OpenAI-compatible providers, set the proxy upstream base URL:

```bash
OPENAI_API_KEY=... OPENAI_BASE_URL=https://your-provider.example/v1 pnpm -C packages/demo-proxy start
```

Open the Vite URL in a Chromium-based browser (File System Access API + OPFS required).

## Security Model (high level)

- **Shadow workspace isolation:** tools only see the shadow workspace; real files are only written on explicit commit.
- **No cookies:** all SDK network fetches use `credentials: "omit"` (no cookie leakage).
- **Browser API keys:** avoid putting long-lived API keys in browser code; the demo uses `packages/demo-proxy`.

More details: `docs/guide/security.md`

## Packages (workspace)

- `packages/core` (`@openagentic/sdk-core`): events, sessions, tool registry/runner, agent runtime, LLM provider types
- `packages/providers-openai` (`@openagentic/providers-openai`): OpenAI Responses API provider (JSON + SSE streaming)
- `packages/tools` (`@openagentic/tools`): tool implementations (workspace file tools + `Bash`)
- `packages/workspace` (`@openagentic/workspace`): shadow workspace backends (Memory/OPFS) + import/commit helpers
- `packages/workspace/node` (`@openagentic/workspace/node`): Node-only workspace (LocalDirWorkspace)
- `packages/native-runner` (`@openagentic/native-runner`): sandboxed host-native execution backends (e.g. Bubblewrap)
- `packages/demo-node`: runnable Node demo (interactive)
- `packages/demo-proxy`: local OpenAI proxy for browser demo (CORS + key isolation)
- `packages/demo-web`: runnable browser demo (Vite)

## Docs

- User guides + quickstarts: `docs/guide/README.md`
- Project vision + core design: `docs/plan/2026-01-27-vision-and-core-design.md`
- v1/v2 plan index: `docs/plan/index.md`
- v13 plan (toolchain simplification): `docs/plan/v13-index.md`

## `Bash` sandbox (finite)

`Bash` always runs over the **shadow workspace**, not your host filesystem.

As of v13 (2026-01-28), the repo **abandons WASI toolchains / bundles / registries** and uses sandboxed **host-native execution** on Node/server, while the browser demo uses TS-native tools only. See: `docs/plan/v13-index.md`.

## Development

```bash
pnpm test
pnpm build
pnpm typecheck
```

## 中文

See: `README.zh-CN.md`


## The OpenAgentic SDK family

This Kotlin repo is part of a small “SDK family” that shares the same overall philosophy (traceable sessions/events + safe tools + deterministic gates), but targets different runtimes and product surfaces.

### 1) `openagentic-sdk` (Python, the origin)

- Repo: `https://github.com/lemonhall/openagentic-sdk`
- The earliest project in the family, and the **most battle-tested test suite** (reported ~369 tests).
- The most complete tool set, plus CLI utilities.
- Includes a TUI dashboard for observing sessions/traces.

### 2) `openagentic-sdk-ts` (TypeScript, sandbox-first)

- Repo: `https://github.com/lemonhall/openagentic-sdk-ts`
- Derived from the Python lineage, with a strong focus on a **complete sandbox system**.
- Provides a **browser sandbox**; designed to be extremely safe in Linux and browser environments.

Side project built on top of the TS stack:

- `WebMCP_Sidecar`: `https://github.com/lemonhall/WebMCP_Sidecar`
- A full-featured **browser sidebar AI assistant** with WebMCP support.

### 3) `openagentic-sdk-gdscript` (Godot 4.6, the most complex)

- Repo: `https://github.com/lemonhall/openagentic-sdk-gdscript`
- A Godot 4.6 SDK that ships multiple demos, including a **VR Office** and a 2D demo.
- Contains a full-featured **IRC client SDK** for GDScript.
- Implements an IRC-based RPC protocol and supports a multi-machine architecture (OpenClaw-like).

### 4) `openagentic-sdk-kotlin` (Android-oriented)

- Repo: `https://github.com/lemonhall/openagentic-sdk-kotlin`
- A full Kotlin SDK architecture intended as a reusable core for Android apps.

### Planned siblings (to make ~6)

- Swift (Apple platforms)
- Rust (systems + embedded/CLI)

The exact feature distribution may evolve, but the goal is consistent: **safe agent runtimes with strong, traceable tests**.

---

> **License notice (2026-12-20):** this repository is licensed under the **MIT + NO CLAUDE License (MITNC-1.0)** — see [LICENSE](LICENSE). It supersedes earlier license statements in this README. Third-party components keep their original licenses. Upstream license: https://github.com/the-shop/mitnc
