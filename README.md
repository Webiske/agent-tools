# agent-tools

Tools and patterns extracted from a small company that is operated end-to-end by AI
agents — sales, content, QA, ops, and client work all run daily on
[Claude](https://claude.com)-driven agents, with humans approving the outward-facing
results.

This repo is where the reusable, production-tested pieces of that stack get published
as they're extracted and scrubbed of anything business-specific.

## What's planned

- **Social publishing via Meta Business Suite** — a Playwright poster that publishes an
  image + caption to a Facebook Page and its linked Instagram account in one composer,
  with identity and placement gates and live-feed verification (no Instagram passwords,
  no Graph API app review).
- **Agent skills, progressive-disclosure style** — the pattern and tooling we use to keep
  agent context small: a thin `SKILLS.md` index backed by on-demand reference files.
- **Voice QA gates** — deterministic checks that block AI-sounding copy (banned-phrase
  classes, hashtag/length budgets, invented-fact traps) before anything publishes.

## Status

Early — the repo is being seeded. Each tool lands with docs, a worked example, and the
production story of why it exists. If one of these would be useful to you now, open an
issue and it moves up the queue.

## License

[MIT](LICENSE)
