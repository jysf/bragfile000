---
name: brag-capture
description: >-
  How to populate the brag DB cleanly when logging a work moment via the brag
  MCP server or `brag add`. Use whenever you are about to record a shipped
  feature, fix, decision, or milestone. The canonical rules live in the repo's
  BRAG.md; this skill is a quick pre-submit checklist plus the pointer.
---

# brag-capture

The full, canonical guidance for capturing brag entries lives in **`BRAG.md`**
at the repo root — read it for when to propose an entry, the approval loop, the
field table, the type vocabulary, tag hygiene, provenance/economics tags, and
worked examples. This skill is just the fast checklist.

## Pre-submit checklist

Before running `brag add` / `brag_add`:

- [ ] The user approved this entry (propose, don't post — see BRAG.md).
- [ ] Title is one clean line and does **not** start with `-` (no leaked flag).
- [ ] `project` is the product name (`bragfile`, `crustyimg`), not a `PROJ-NNN` id.
- [ ] `type` is set, from the small set: `shipped` / `fixed` / `milestone` /
      `learned` / `planning`. A one-off category is a tag, not a type.
- [ ] `impact` is **one concise sentence (~20 words) naming the value
      delivered** — what this made possible, faster, or safer, and for whom.
      Outcome first, a number if one exists, then stop.
      - Not a summary: if it restates the title or lists what you did, move
        that to `description` and write the "so what" instead.
      - ❌ `Added FTS5 search, wrote tests, updated docs`
        ✅ `Search over 10k entries returns in <50ms; no more grepping the export`
- [ ] Tags are lowercase kebab-case, deduped, and don't restate the type
      (no `ship`/`shipped`/`release` tag).
- [ ] If agent-authored: set `agent:` + `model:`; add `cost:`/`tokens:`/
      `session:` when the session exposes them (the go-forward practice — don't
      retro-tag old entries).
- [ ] If the work has a proving artifact, add an evidence link so the claim is
      checkable: prefer `pr:<number>`, else `commit:<hash on the default
      branch>`. If your project squash-merges, do NOT record the branch hash you
      have while working — it gets replaced and then resolves for nobody. Never
      a range; record nothing rather than a ref you cannot confirm.

## When to use `brag learn` instead of `brag add`

Use `brag learn` (not `brag add`) when the session burned real time on
something that **did not pan out**: a dead end, an abandoned approach, a wrong
call, a spike that ruled something out. Don't stretch a failure into a fake
win, and don't skip logging it — an honest corpus is a better input to retros.

- Same approval loop: propose, wait for the user, then run it.
- It writes `type: failed` itself. There is no `--type` flag; never invent
  `failure` / `dead-end`.
- `impact` answers *what did this cost, or what did it rule out?* — still one
  concise sentence.
- Not for: a bug you fixed (`fixed`), or a lesson you applied to ship
  something (`learned`).
- Capture at the point the outcome is known (ship or abandon), not during
  framing/design.

Everything above is expanded, with rationale and examples, in `BRAG.md`.
