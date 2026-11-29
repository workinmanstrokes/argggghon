# Name decision — Argon

## The collision (VEX search test)

Web results for "Argon app builder" are dominated by other products
sharing the name:

- **Argon: Modern Retro Gaming** (Mark/Space) — about 1.3M installs.
  This is what most people mean when they say "Argon", and it owns
  search, installs, and the name in users' minds.
- **Argon 2D** and **Argon Drift** — further same-name products in
  adjacent spaces.
- **argon.rip** — a Lua scripting app sharing the name in a
  developer-tooling-adjacent space, so even a developer audience can
  land on the wrong Argon. Any search, store, or trademark check for
  this name must cover argon.rip as well as the retro-gaming Argon.

A bare "Argon" builder will be buried under, and confused with, the
retro-gaming emulator. That is a real identity and discoverability
risk, not a cosmetic one — and the namesake emulator's $50–$65/yr
pricing backlash is a warning about how fast paid bring-your-own-content
can sour users, which is one more reason this build stays free (see
`docs/BUILD-SPEC.md`).

## Decision (2026-11-27)

**Keep the name, but never use it bare.** This project is always
presented as **"Argon — Local Coding Workspace"** (short form:
"Argon local coding workspace"), with the tagline "A local Claude
Code-style workspace where Argon edits your project files." The README
already carries that qualifier; use it in every listing, link, and
description. No separate domain has been bought — do not claim one.
The check behind this decision now covers both colliding products named
in the review: the retro-gaming Argon and argon.rip (Lua scripting).

## What was NOT done

- No formal trademark search and no legal clearance was performed.
  This decision is a naming convention, not a legal opinion. Before
  any store listing, paid distribution, or public launch, a proper
  trademark check is still required.
- No rename was made: renaming the repo, package, and docs mid-proof
  would break the proof work for no proven benefit while the product
  itself is still unproven.

## Rename trigger

Rename (with a distinct name and domain) if any of these happens:
a full trademark conflict is found, a store listing is refused over
the name, or the qualifier still leaves users confusing this builder
with the emulator after the first public demo. Until then, the
qualifier is the fix.
