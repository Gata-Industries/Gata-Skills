# Gata Inference Skill

This folder is a skill package for **Gata Inference**. Its job is to let a coding agent
(Claude Code, Codex, etc.) work with Gata Inference through the existing HTTP APIs instead
of relying on browser automation or guessing undocumented flows.

The skill covers practical self-service tasks: account bootstrap, login, access-token
generation, API-key creation, model discovery, quota inspection, billing inspection, and
payment-link creation. It also explains an important product behavior — model switching in
Gata Inference is a per-request API choice, not a separate persistent toggle in the public
relay APIs.

## What This Skill Is For

Use this skill when the task is about operating Gata Inference as a user or API consumer,
especially to:

- inspect platform status before authentication
- register a user or log in with username and password
- complete a 2FA login flow when required
- generate a management access token
- create or retrieve a user API key
- query account-level profile and quota information
- query token-level model visibility or billing information
- create checkout links for supported payment providers
- explain how to switch models correctly in requests

The skill intentionally prefers existing backend and public endpoints before proposing
backend changes.

## How The Skill Works

The package combines three pieces:

- a `SKILL.md` file that tells the agent when to trigger the skill and how to reason about the workflow
- reference notes that describe the relevant Gata Inference APIs and backend contracts
- a zero-dependency Node.js helper CLI that can execute the common flows directly

The helper CLI keeps its own cookie jar, supports management-access-token auth and API-key
auth, and defaults to the official service at `https://inference.apigata.net`.

## Auth Model

The skill works with two different auth scopes, and keeping them separate is important:

- **Management auth**
  - Used for dashboard-style account actions such as `/api/user/self`, `/api/user/models`, and user token creation.
  - Comes from a logged-in session or from a management access token plus user id.
  - Sent as the raw `Authorization` header value (not `Bearer ...`) together with the `New-API-User` header.
- **API key auth**
  - Used for relay-style endpoints such as `/v1/models`, `/v1/dashboard/billing/*`, `/api/usage/token/`, `/v1/chat/completions`, and `/v1/responses`.
  - Uses a normal Gata Inference API key such as `sk-...`.

This distinction matters because account quota and token quota are not always the same thing.

## Main Capabilities

1. **Account bootstrap** — probe `/api/status`, detect blockers such as Turnstile or email verification, register a user when appropriate, log in, and create a ready-to-use API key.
2. **Account inspection** — read `/api/user/self` for user profile data, remaining quota, used quota, and related metadata.
3. **Model discovery** — account-visible models through `/api/user/models` and token-visible models through `/v1/models` (a user may see more in the account context than a specific token can use).
4. **Billing and quota inspection** — `/api/usage/token/` for token-level totals, plus `/v1/dashboard/billing/subscription` and `/v1/dashboard/billing/usage`. Dashboard billing may reflect token quota or user quota depending on `DisplayTokenStatEnabled`.
5. **Payment-link creation** — checkout links through the providers already implemented in the backend: `epay`, `stripe`, `creem`. It does not pretend `x402` exists yet.
6. **Model switching guidance** — model selection is done by changing the `model` field in the next `/v1/chat/completions` or `/v1/responses` request after confirming the id is available; there is no dedicated "switch model" endpoint.

## CLI Commands

The bundled helper script is at `scripts/gata-inference-account-bootstrap.mjs`. Subcommands:

- `status` — inspect runtime gates such as Turnstile, email verification, and quota display mode.
- `account` — query account profile and optional account-visible models.
- `models` — query models in either account scope or API-key scope.
- `billing` — query token usage plus OpenAI-compatible billing endpoints.
- `bootstrap` — register, log in, optionally mint a management access token, and create a user API key.
- `payment-link` — create supported checkout links through the existing payment providers.

## Quick Start

Show CLI help:

```powershell
node scripts/gata-inference-account-bootstrap.mjs --help
```

Inspect an account:

```powershell
node scripts/gata-inference-account-bootstrap.mjs account `
  --access-token YOUR_ACCESS_TOKEN `
  --user-id YOUR_USER_ID `
  --include-models true
```

Inspect token-visible models:

```powershell
node scripts/gata-inference-account-bootstrap.mjs models --api-key sk-YOUR_TOKEN
```

Inspect token usage and billing:

```powershell
node scripts/gata-inference-account-bootstrap.mjs billing --api-key sk-YOUR_TOKEN
```

Bootstrap a new token against the official hosted service:

```powershell
node scripts/gata-inference-account-bootstrap.mjs bootstrap `
  --username YOUR_USERNAME `
  --password YOUR_PASSWORD `
  --register-mode if-missing `
  --with-access-token true `
  --output json
```

The script defaults to `https://inference.apigata.net`, so `--base-url` is only needed for another deployment target.

## Folder Layout

- `SKILL.md` — main trigger description, workflow, guardrails, and usage guidance.
- `references/api-usage.md` — endpoint-level guidance for account inspection, model discovery, billing, and relay usage.
- `references/backend-contracts.md` — backend route map and implementation notes used when validating whether backend changes are necessary.
- `scripts/gata-inference-account-bootstrap.mjs` — helper CLI used to execute the repeatable flows directly.
- `agents/openai.yaml` — UI-facing metadata for the skill.

## Editing Notes

Keep this `README.md` as the human-facing overview and keep the actual skill behavior in
`SKILL.md` plus the reference files. The Gata Inference backend reuses the new-api route
shape, so when validating a flow, check `references/backend-contracts.md` before assuming a
backend change is needed — and never rename the `New-API-User` header or the `sk-` key
prefix, which are backend contracts.
