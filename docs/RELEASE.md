# Release, distribution, pricing, and support — Argon

Status: **unreleased and unproven.** Argon has no release yet: the core
loop (prompt → plan → build → run → playtest) has not passed on its target
laptop, and nothing in this file is a promise that it will. This page
states the whole path — release, distribution, pricing, support — so the
builder is judged against a plan instead of against an unstated one.

## Release

- **Version:** 0.11. `package.json` still says 0.1.0 — the version bump
  happens only when the gate passes; do not bump it early.
- **Gate:** `docs/v0.11-release-criteria.md` — the Windows 7–8B loop
  passes **twice in a row** on the HP laptop with a real Ollama 7–8B
  model (`qwen2.5-coder:7b`), each pass with a proof log in `proof-runs/`.
- **Baseline:** the first passing Zombie shootout proof report is the
  baseline for the next build — see `docs/zombie-shootout-proof.md` and
  `SCOPE-FREEZE.md`. Its numbers go into `docs/PERFORMANCE-LOG.md`;
  the next build is compared against them.
- **Scope freeze:** no new roles, features, phone fallback, 14B trial,
  or multi-step autonomy until the gate passes — see `SCOPE-FREEZE.md`.

## Distribution

- **Today, the only distribution is this repo:** clone it, run
  `npm install`, then `npm start`, and open http://localhost:3000.
  The built app is the project folder itself — plain files on disk.
- **There is no store listing, no installer, no hosted demo, and no
  phone app.** None of those exists until the gate passes, and none is
  promised after it — each needs a separate decision once the loop is
  proven.
- **Phone is not a distribution path:** the phone fallback uses only
  small on-device models and cannot substitute for proving the PC/Ollama
  workflow. If it is ever built after the gate, it is a fallback only,
  with the PC as the source of truth — never a way to ship the builder.

## Pricing

**Free and local — no subscription, no one-off charge, no paywall.**
Argon runs entirely on your own PC with Ollama; there is nothing to buy,
no account, and no feature locked behind payment. That is the pricing
for the builder itself, not a trial or a free tier — there is no paid
tier to upgrade to.

## Support

- **Channel:** GitHub Issues in this repo — that is the only support
  channel. There is no email, helpdesk, chat support, or paid support.
- **No SLA:** issues are answered as time allows; no response time is
  promised while the builder is unreleased.
- **What to report:** the startup doctor output (`npm run doctor`), the
  proof log if the failure was in a proof run, and the exact error from
  the status bar or chat log — not a screenshot of a chat alone.
- **Before any public launch:** a proper trademark check is still
  required (see `docs/NAME-DECISION.md` — no formal trademark search
  or legal clearance has been performed), and the builder is always
  presented as **"Argon — Local Coding Workspace"**, never bare "Argon".

## What is not promised

No store listing, no installer, no hosted demo, no phone app, no paid
support, no SLA, and no release date. The next decision point is the
gate: two consecutive passing Zombie proof logs. Until then, the only
deliverable is a loop that can be proven on the laptop.
