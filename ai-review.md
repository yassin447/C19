# AI Review – `isPrime` feature

## What the AI generated

The function `isPrime(n int) bool` in `feature_prime.go` was entirely produced by an
AI assistant (Claude Sonnet). It uses the standard trial-division algorithm up to
√n and returns `true` when no divisor is found.

## What was modified after generation

| Change | Reason |
|--------|--------|
| Added explicit `n < 2` guard | Edge-case correctness (0 and 1 are not prime) |
| Replaced `math.Sqrt` cast with `<=` comparison | Idiomatic Go; avoids float imprecision on large n |
| Added package-level comment | Clarifies AI origin for future readers |

All other logic was kept as generated – the algorithm was already correct and readable.

## Why Git is essential when working with AI

1. **Traceability** – commit messages flagged `[AI]` let the team instantly
   filter AI-authored changes (`git log --grep='[AI]'`).

2. **Accountability** – every modification made *after* generation is a discrete
   commit, so reviewers can see exactly what a human changed and why.

3. **Rollback safety** – if an AI-generated feature introduces a subtle bug, a
   single `git revert` restores the codebase without touching unrelated work.

4. **Auditability** – regulated projects (GDPR, ISO 27001, SOC 2) increasingly
   require proof that automated code was reviewed; the commit history is that proof.

5. **Collaboration** – other developers can see in `git blame` that a line came
   from AI, apply appropriate scrutiny, and avoid cargo-culting AI output blindly.

> Generated: 2026-04-13
