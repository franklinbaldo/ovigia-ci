# ovigia-ci

Execution harness for [`franklinbaldo/ovigia-redacao`](https://github.com/franklinbaldo/ovigia-redacao)
(private). This repo is public **only** to get free GitHub-hosted Actions
minutes — private repos hit a billing/spending-limit gate before a runner is
even allocated. It contains no editorial content, no application code: just
workflow definitions that check out the private repo at run time and run its
own canonical commands.

## Security model

- **No `pull_request` trigger of any kind, anywhere in this repo.** Every
  workflow here is `workflow_dispatch` only. There is no legitimate reason
  for a run here to ever react to an externally-opened PR — since this repo
  has no editorial/application code, it doesn't need PR-triggered CI either.
- The credential that reaches into `ovigia-redacao` is a **fine-grained PAT**,
  scoped to that single repository, `Contents: Read-only`. It is stored as an
  **Environment secret** (`OVIGIA_REDACAO_PAT`, environment `ovigia-redacao`)
  with the environment's deployment branch policy locked to this repo's
  `main` — so even a future workflow added on another branch can't reach it.
- Read-only is deliberate: both workflows only check out `ovigia-redacao` and
  upload run artifacts here. Neither pushes anything back, so the PAT never
  needs write access.

## One-time manual setup (cannot be automated via `gh`)

1. On `ovigia-redacao` → Settings → Developer settings → Fine-grained tokens
   → generate a new token scoped to **only** `franklinbaldo/ovigia-redacao`,
   permission **Contents: Read-only**, expiration ≤ 90 days.
2. Here, in `ovigia-ci` → Settings → Environments → create environment
   `ovigia-redacao` → deployment branch policy → restrict to `main`.
3. Add secret `OVIGIA_REDACAO_PAT` to that environment with the token from
   step 1.
4. If running `asp-semantic-policy.yml`: also add secret `JINA_API_KEY` to
   the same environment (Jina API key for embeddings).
5. Rotate the PAT before it expires; repeat steps 1–3.

## Workflows

- `first-story-real.yml` — runs `ovigia run-first-story-real` against
  `ovigia-redacao` at a given `ref` (defaults to
  `routine/mvp-hourly-autopilot`, where PR #32 lives — the code isn't on
  `main` yet), verifies the frozen baseline, uploads evidence as an artifact.
  Dispatch manually; do not queue multiple concurrent runs for the same
  observation window.
- `asp-semantic-policy.yml` — runs the Jina-based semantic agent-selection
  policy against a given `request_path` concept in `ovigia-redacao`.

Both are manual-dispatch only by design — this repo doesn't run anything on
a schedule. Trigger with:

```sh
gh workflow run first-story-real.yml --repo franklinbaldo/ovigia-ci \
  -f observation_date=2026-08-17T00:00:00Z

gh workflow run asp-semantic-policy.yml --repo franklinbaldo/ovigia-ci \
  -f request_path=knowledge/ops/agent-selection-requests/2026-08-16-18-35.md
```
