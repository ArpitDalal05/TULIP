# TULIP

**TULIP** is a Windows desktop app that brings all your AI tools into one place.

> One workspace for your AIs — switch models without losing context, tokens, or momentum.

## Vision

Working across multiple AI assistants (ChatGPT, Claude, Gemini, local models, CLI agents, etc.) fragments your workflow: prompts get lost, context has to be re-explained, subscriptions scatter, and token usage is invisible. TULIP is the single control center that fixes that.

## Planned features

- **Unified AI workspace** — Use and work with multiple AIs inside one app (including connected CLI tools/agents).
- **CLI integrations** — Connect and orchestrate AI CLIs (e.g. Codex, Claude Code, Gemini CLI, local model CLIs) from one interface.
- **Skills & tools hub** — Manage skills/prompts/tools available to your AIs in one place.
- **Subscription manager** — Track AI subscriptions, plans, and billing in a single dashboard.
- **Prompt recorder** — Record, search, and reuse prompts across providers.
- **Logs & history** — Centralized conversation/task logs across AIs and projects.
- **Token & usage tracking** — Monitor token/usage/cost across providers to stay in control.
- **Shared memory (AI + project)** — A singular memory layer for your projects and preferences so switching between AIs uses minimum tokens to understand everything.
- **Project-aware context** — Attach project context once; let any connected AI pick it up.
- **More to come** — Extensible by design as new AI tools and workflows emerge.

## Tech stack

- **Desktop:** [Tauri v2](https://tauri.app/) (Rust backend, lightweight native Windows shell)
- **Frontend:** React + TypeScript + Vite
- **Target platform:** Windows (primary)

## Project status

Early scaffold / under active development.

## Getting started (development)

### Prerequisites

- [Node.js](https://nodejs.org/) (LTS recommended)
- [Rust](https://www.rust-lang.org/learn/get-started#installing-rust)
- Tauri Windows prerequisites: https://tauri.app/start/prerequisites/ (Microsoft C++ Build Tools + WebView2)

### Run locally

```bash
npm install
npm run tauri dev
```

### Build

```bash
npm run tauri build
```

## Repo

- Name: `TULIP`
- Visibility: Public
- License: None (all rights reserved for now)

## Roadmap (high level)

- [ ] App shell & navigation
- [ ] Provider/CLI connector framework
- [ ] Shared memory & project context layer
- [ ] Prompt recorder + searchable history
- [ ] Token/usage metering
- [ ] Subscription tracker
- [ ] Skills/tool registry
- [ ] Secure local storage & encryption for keys

---

Built to make AI workflows portable, efficient, and calm.
