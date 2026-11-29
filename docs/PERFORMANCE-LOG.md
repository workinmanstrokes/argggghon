# Performance log — Argon

Status: **no measurements yet.** Nothing below has been recorded on the
test laptop, so no number here is claimed. This file exists so the first
proof run has somewhere honest to put the numbers VEX asked for
(model download size, RAM use, cold-start time, time to first working
app) instead of those numbers living in chat memory or being guessed.

## How to record a run

1. On the test laptop (HP, 12th Gen i7-1255U, 16 GB RAM, Iris Xe),
   run `npm run doctor` (all PASS), then `npm run proof`.
2. Model download size: copy the size `ollama pull qwen2.5-coder:7b`
   reports (or `ollama list` after the pull). Do not copy a size from
   the web — record what this machine actually downloaded.
3. Cold start: `npm start` until `GET /api/health` first answers.
4. Time to first working app: from the proof prompt being sent to the
   generated app running in a browser (the proof log already times
   each step — copy its numbers here).
5. RAM: Argon process RSS and system free memory from
   `GET /api/health`, before and after generation.

## Runs

| Date | Machine | Model download size | Argon RAM (MB) | System free RAM (MB) | Cold start | Time to first working app | Proof log |
| --- | --- | --- | --- | --- | --- | --- | --- |
| — | — | not yet measured | — | — | — | — | — |

## Hardware floor (published, not measured)

- **Minimum:** 8 GB RAM, a quad-core CPU from the last ~8 years,
  ~10 GB free disk (Node + dependencies + the Ollama model),
  Windows 10/11, macOS, or Linux. No discrete GPU required.
- **Test target:** HP laptop, 12th Gen i7-1255U, 16 GB RAM, Intel
  Iris Xe integrated graphics.
- **Offline:** fully offline once the model is pulled.

See `docs/BUILD-SPEC.md` ("Timings") for what each number means.
