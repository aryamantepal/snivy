# CLAUDE.md — snivy

## Purpose
`snivy` is a learning-first project: a low-level LLM sampling playground focused on the math of decoding and local inference.

## Working Style
- Prioritize foundational math and intuition (probability distributions, information theory, numerical stability) over boilerplate.
- Derive formulas and verify invariants with small tests before moving on.
- Keep slices small. Don't dump large implementations unprompted.
- Use Python 3.12 (`uv`).

## Repo Layout
- Intentionally minimal to start — grow structure organically as each concept/sampler is built.
