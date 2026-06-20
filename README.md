# Gata Skills

A collection of skills for operating the [Gata](https://apigata.net) platform from a
coding agent (Claude Code, Codex, etc.) through the existing HTTP APIs — no browser
automation and no guessing at undocumented flows.

Each skill is a self-contained folder with a `SKILL.md` (trigger description + workflow),
plus optional `references/`, `scripts/`, and `agents/` metadata. Point your agent's skill
loader at the folder you need.

## Skills

| Skill | Folder | What it does |
|-------|--------|--------------|
| **Gata Inference** | [`gata-inference/`](gata-inference/) | Self-service for the Gata Inference API: probe `/api/status`, register/login a user, mint management access tokens and `sk-...` API keys, list models, inspect account/token quota and dashboard billing, create checkout links, and explain per-request model switching. |

_More Gata skills (Agent, Cloud, Design, …) will live here as sibling folders._

## Using a skill

Each skill folder is loadable on its own. For the Gata Inference skill, the bundled helper
CLI is zero-dependency beyond Node.js:

```powershell
node gata-inference/scripts/gata-inference-account-bootstrap.mjs --help
```

See the skill's own `SKILL.md` and `references/` for the full workflow and endpoint guidance.

## Layout

```
Gata-Skills/
  README.md                  # this file
  gata-inference/            # Gata Inference self-service skill
    SKILL.md                 # trigger description + workflow + guardrails
    README.md                # human-facing overview of this skill
    agents/openai.yaml       # UI-facing skill metadata
    references/              # endpoint + backend-contract notes
    scripts/                 # zero-dependency Node helper CLI
```

## Conventions

- Skills prefer the existing Gata backend and public endpoints before proposing backend changes.
- The Gata Inference backend is OpenAI-compatible under `/v1/*` and keeps the management routes under `/api/*`. Authenticated management routes require the `New-API-User` header alongside the access token.
- The default public endpoint is `https://inference.apigata.net`.
