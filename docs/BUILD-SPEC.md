# Build spec — Argon (one page)

Status: **spec only — the core loop is still unproven.** The Game Test Lab
scored Argon 3/10 (grade D, VEX): "Right now Argon is a name and a genre,
not a provable product — nothing here shows it can turn a prompt into a
working local app." This page is the answer to that: one locked loop, one
stack, one model, one hardware floor, one price. Nothing in it is claimed
as measured or passed until a proof log in `proof-runs/` says so.

## The MVP loop (locked)

```
prompt -> generate -> preview -> edit -> export
```

1. **Prompt** — type what to build in Argon chat, with files mentioned
   as `@path/to/file` for context.
2. **Generate** — Argon (local Ollama model) returns structured file
   edits; nothing is written yet.
3. **Preview** — each edit is shown as a diff in the diff review panel.
4. **Edit** — approve or reject each edit; or edit the code directly in
   the built-in editor and save.
5. **Export** — the finished app is the project folder itself, plain
   files on disk. Copy the folder and it runs anywhere Node runs; there
   is no lock-in export step and no export button to build.

Cut until this loop is reliable: no model hosting, no multi-framework
support, no deployment step, no phone fallback, no 14B trial, no agent
roles or multi-step autonomy. See `SCOPE-FREEZE.md` — the freeze lifts
only when the Windows 7–8B loop passes twice in a row. The phone fallback
uses only small on-device models, so it cannot substitute for proving the
PC/Ollama workflow; a phone run never counts toward the gate.

## One stack, one model

- **Stack:** Node.js (Express) + vanilla HTML/CSS/JS frontend + Ollama.
  No build step, no framework to choose per project.
- **Model:** `qwen2.5-coder:7b` via local Ollama
  (`http://localhost:11434`). No cloud API key, no Anthropic/OpenAI key.
- **Server:** `node server.js`, `http://localhost:3000` (or `PORT`).

## Hardware floor

- **Minimum:** 8 GB RAM, a quad-core CPU from the last ~8 years,
  ~10 GB free disk (Node + dependencies + the Ollama model), Windows 10/11,
  macOS, or Linux. No discrete GPU required — the model runs on CPU.
- **Test target (the machine this is proven on):** HP laptop, 12th Gen
  Intel i7-1255U, 16 GB RAM, Intel Iris Xe integrated graphics, no
  discrete GPU. If it passes there, it passes on any comparable mid-range PC.
- **Offline:** fully offline once the model is pulled. Ollama runs on
  localhost; no code or chat leaves the machine. Without the model
  pulled, chat fails with a plain-language error — see `STARTUP.md`.

## Timings — not yet measured

No cold-start or generation time is claimed here, because none has been
measured on the test laptop. The first proof run records them:

- Cold start: `npm start` to first response, timed by `npm run proof`.
- Generation: per-chat-call `totalMs` from `POST /api/chat` (`usage`
  field) plus per-step times in the proof log.
- RAM: Argon process RSS and system free memory, before and after,
  from `GET /api/health` and the proof log.

Until a proof log exists, treat any timing number you see elsewhere
about Argon as unmeasured. Record every measured run in
`docs/PERFORMANCE-LOG.md` — never fill its numbers from memory or from
another machine. The proof gate is defined in
`docs/v0.11-release-criteria.md`.

## Iteration story — fixing a broken generation

1. **Fix-it loop:** a failed build gets up to 3 automatic fix attempts;
   each attempt is recorded in the proof log (`npm run proof`).
2. **Edit by hand:** open any file in the built-in editor, change it,
   save. No regeneration needed for a small fix.
3. **Undo:** every approved edit is backed up first under
   `.argon-backups/` (timestamped); restore from the Backups panel or
   with `npm run snapshot-test` to prove restore works.
4. **Keep a project:** chat sessions persist per project under
   `.argon-data/`, so work resumes later; reopen a session from the
   sessions list. The project folder is the project — nothing is stored
   in a cloud account.
5. **Reuse a prompt:** re-open a past session and re-send its prompt, or
   copy it. Saved prompt templates do not exist yet — that is a gap, not
   a feature; do not claim otherwise.

## UI and controls

- **Top bar:** project root, new session, Settings.
- **Status bar:** server, Ollama, model, latency, RAM — green means it
  works, red names the problem (from `GET /api/health`, every 10 s).
- **Left pane:** file tree, chat sessions list, context files, Backups panel.
- **Middle pane:** code editor with save, plus the diff review panel
  (Approve & apply / Reject).
- **Right pane:** Argon chat with `@path/to/file` mentions.
- **Run/stop:** there is no separate run/stop control — the generated
  app is files on disk, run with its own command (for example
  `npm start` in the generated project). Generation stops when the reply
  ends; a stuck Ollama call is stopped by restarting the server.
- **Errors:** chat failures show the error in the chat log; the status
  bar shows Ollama/model problems before chat is tried.

## Pricing — one line

**Free and local: no subscription, no one-off charge, no paywall.**
Argon runs entirely on your own PC with Ollama; there is nothing to buy
and no feature locked behind payment.

## Name

Argon is a shared name — see `docs/NAME-DECISION.md`. This build is
always presented as **"Argon — Local Coding Workspace"**, never bare
"Argon", so it is not confused with the retro-gaming product of the
same name.

## Release path

- **Version:** 0.11 (package.json still says 0.1.0 — the version bump
  happens only when the gate passes; do not bump it early).
- **Gate:** `docs/v0.11-release-criteria.md` — the Windows 7–8B loop
  (prompt → plan → build → run → playtest) passes twice in a row, each
  with a proof log in `proof-runs/`.
- **Distribution:** this repo + `npm install` / `npm start`. No store
  listing, no installer, no hosted demo until the gate passes.
- **Support:** GitHub Issues in this repo only — no paid support, no
  SLA, and no other support channel until the gate passes.

See `docs/RELEASE.md` for the full release, distribution, pricing, and
support path.

## Proof recording (VEX fix #1) — not yet done

The required evidence is a 2-minute unedited screen recording: one
prompt in, one working app running locally, one edit applied — no slides
nor mockups. It does not exist yet, because the loop has not passed on
the laptop. When it is recorded:

1. Run `npm run doctor` (all PASS), then `npm start`.
2. Record in one continuous take: type one prompt, approve the edit,
   show the generated app running in a browser, make one edit in the
   editor and show the change live.
3. Save the file as `proof-runs/screen-recording-YYYY-MM-DD.mp4`
   (unedited — no cuts) and note its filename and length in the proof
   log for that run. Do not claim the recording exists until the file
   is in `proof-runs/`.
