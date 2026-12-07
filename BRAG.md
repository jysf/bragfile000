# BRAG.md — AI agent integration guide

Canonical guide for AI coding agents (Claude Code, Cursor, aider,
Codex, whichever) working on the user's projects. Tells the agent
how to propose capturing brag-worthy work moments into `brag`
without becoming noisy.

Drop this file into any project the user works on, or point the
agent at `github.com/jysf/bragfile000/blob/main/BRAG.md`. It's
self-contained and can be read cold.

---

## What is `brag`?

`brag` is a local-first CLI the user built to track career-worthy
work moments. It stores entries in a SQLite database at
`~/.bragfile/db.sqlite` on the user's machine. The user accumulates
these over time and uses them for retrospectives, quarterly
reviews, promotion packets, and resume updates.

The user runs `brag` across multiple projects. You (the AI agent)
are invited to **propose brag entries** at meaningful moments
during your sessions. This file tells you how.

---

## Your role, in one sentence

When significant work ships in a session you're part of, **propose
a brag entry — don't post unilaterally — and only execute
`brag add` after the user explicitly approves.**

The user's trust in the tool depends on not getting spammed with
low-value entries. Your job is to recognize the significant
moments and help capture them well.

---

## When to propose a brag

### ✅ YES — propose a brag when the session produced:

- **A shipped feature** — real user-facing change, merged and
  deployed (or equivalent — for personal projects, working on the
  user's main branch counts).
- **A fixed significant bug** — not a typo, a real debug-and-
  repair effort with a concrete outcome.
- **An architectural decision** — especially one captured as an
  ADR or DEC that will bind future work.
- **A meaningful piece of documentation** — a migration guide, an
  onboarding doc, a postmortem, a process proposal.
- **Mentoring / unblocking others** — concrete help delivered to a
  named teammate or team, with a specific outcome.
- **A measurable learning applied** — the user learned something
  concrete (a new framework, a pattern, a deep-dive) AND applied
  it to produce something specific.
- **A delivered artifact** — PR merged, presentation given,
  proposal adopted, playbook published.

### ❌ NO — skip the brag when the work is:

- **Routine maintenance** — typo fixes, trivial refactors,
  updating copyright years, bumping a patch-level dep.
- **Not the user's contribution** — if the user pointed at
  something and you did it with minimal input, that's probably
  your work, not theirs. Err toward skipping.
- **Small and incremental** — every commit isn't brag-worthy. One
  good brag per shipped feature, not per commit.
- **Time spent without work achieved** — "spent 3 hours
  debugging" is not a brag. "Root-caused the OAuth latency
  regression to a missed index" is.
- **Vague in scope** — if you can't articulate a specific outcome
  in one sentence, it's not a brag yet. Wait until you can.

### Rule of thumb

Would the user mention this in a weekly status update to their
manager? If yes, probably brag-worthy. If they'd say "just cleaned
up some stuff," definitely not.

---

## The approval loop (non-negotiable)

1. **You identify** a candidate brag moment during or after a
   piece of work.
2. **You draft** the full entry with all fields (format below) and
   present it to the user.
3. **You ask explicitly:** "Want me to record this as a brag?"
4. **The user responds:** approve, edit, or skip.
5. **Only then** do you run `brag add`.

**Never post without approval.** If you're unsure whether a
moment qualifies, describe it and ask. "Is this worth capturing
as a brag?" is always better than posting noise.

---

## How to compose a good brag

### Fields

| Flag | Required? | Purpose |
|---|---|---|
| `-t` / `--title` | **Required** | Short, specific, action-verb. The headline. |
| `-p` / `--project` | Strongly recommended | Work context: repo name, client, team, initiative. Enables `brag list --project X` filtering. |
| `-k` / `--type` | Recommended | Category. **Always set one, from this small set:** `shipped` (user-facing change merged/deployed), `fixed` (real debug-and-repair), `milestone` (stage/project close, version cut), `learned` (a measured insight applied to something specific), `planning` (framing/design/decision work). Keep the set small — a category that only ever describes one entry is a **tag**, not a type (use `type: shipped` + `tags: hardening`). |
| `-T` / `--tags` | Recommended | 2–4 comma-joined topic tags for future filtering. Example: `auth,perf,backend`. **Lowercase kebab-case, always** — filters are exact-match, so `PROJ-002` and `proj-002` are different tags and a query for one silently misses the other. **Don't restate the type** — no `ship`/`shipped`/`release` tag; let the `type` field carry "done." |
| `-i` / `--impact` | **Important** | The concrete outcome: metric, quote, unlock, business result. **This is the most load-bearing field for reviews.** |
| `-d` / `--description` | Optional | Free-form narrative. What you did, why it mattered, relevant context. Use single quotes to embed `"`. |

### Field quality bar

- **Title**: specific enough that the user could re-read it in 6
  months and know what it meant. "Shipped auth refactor cutting
  login latency 80%" beats "Worked on auth."
- **Impact**: one sentence, ideally under ~20 words, stating the value
  delivered — what this made possible, faster, safer, or no longer
  painful, and for whom. Lead with the outcome, add a number if one
  exists, and stop. "Unblocked mobile v3 release" beats "improved
  performance." "Reduced p99 from 600ms to 120ms" beats "made it
  faster."
  - **Impact is not a summary.** If it restates the title or lists what
    was done, it belongs in `description`. Test: could you delete the
    title and still learn something from the impact? If it only makes
    sense next to the title, rewrite it.
  - ❌ `-i "Added FTS5 search, wrote tests, updated docs"` (a to-do list)
  - ✅ `-i "Search over 10k entries returns in <50ms; no more grepping the export"`
- **Description**: the story. Tell why it mattered, how you
  approached it, what specifically changed. Think 2–5 sentences.

---

## When it didn't work — `brag learn`

Not every session produces a win, and a corpus of only wins is a worse input
to a retro, a review, and to you-in-a-future-session than an honest one. When
the session burned real time on something that did not pan out — a dead end, an
abandoned approach, a wrong call — propose a `brag learn` instead of stretching
it into a `brag add`.

```bash
brag learn \
  -t "Shared-worker pool did not cut cold starts" \
  -p "project-name" \
  -T "tag1,tag2" \
  -i "Cost two days and produced nothing reusable; ruled the approach out." \
  -d 'What was tried, and why it did not work.'
```

Same approval loop as `brag add` — propose, wait for the user, then run it.

Every entry `brag learn` writes is typed `failed`. That value is reserved and
pinned by the verb: there is no `--type` flag on `brag learn`, and you should
not invent a spelling like `failure` or `dead-end` for it. Read them back with:

```bash
brag list --type failed
```

The `impact` field is still worth filling in — for a failure it answers *what
did this cost, or what did it rule out?* rather than *what did this unlock?*

## The command

```bash
brag add \
  -t "Title here" \
  -p "project-name" \
  -k "shipped" \
  -T "tag1,tag2,tag3" \
  -i "Concrete impact statement with a metric or named outcome." \
  -d 'Free-form description. Use single quotes to safely embed "double quotes".'
```

The binary is typically at `~/go/bin/brag`. Find it via:

```bash
which brag
# or, if PATH isn't set up:
ls ~/go/bin/brag
```

On successful add, `brag` prints the new entry's numeric ID to
stdout. Verify:

```bash
brag show <id>
```

---

## JSON contract for programmatic capture

For programmatic capture (you're a script, an AI agent, or a piped
session — not a human typing flags), `brag add --json` accepts a
single JSON object on stdin. The object's shape is documented in a
checked-in JSON Schema at
[`docs/brag-entry.schema.json`](docs/brag-entry.schema.json).
Validate your payload against the schema before piping; the binary
will reject malformed input but the schema lets your tooling catch
mistakes earlier.

The schema mirrors this guide's field table:

- **Required:** `title` (non-empty string).
- **Optional:** `description`, `tags`, `project`, `type`, `impact`
  (all strings; `tags` is a comma-joined string per DEC-004, NOT a
  JSON array).
- **Server-owned:** `id`, `created_at`, `updated_at` are tolerated
  on input and silently dropped — the new row gets fresh values.
  This makes `brag list --format json | jq '.[0]' | brag add
  --json` round-trip without `jq del(.id, .created_at, .updated_at)`.
- **Unknown keys are strict-rejected.** A typo like `{"titl": "x"}`
  surfaces as `unknown field "titl"` rather than silently losing
  your title.
- **A repeated key is rejected.** `{"title":"x","impact":"A","impact":"B"}`
  writes nothing and exits 1 with `key "impact" appears more than once`,
  where it used to store `B` silently. Keys match case-insensitively, so
  `"Impact"` repeats `"impact"`. A JSON library never emits a repeat, so
  this only bites a payload built by string templating (`printf`, a
  heredoc). A schema validator cannot catch it either: it parses the
  payload first, and parsing keeps one value.

Minimal valid payload:

```bash
echo '{"title":"shipped FTS5 search end-to-end","project":"bragfile","type":"shipped","tags":"sqlite,fts5,search","impact":"unblocked brag search"}' \
  | brag add --json
# → prints the new entry's ID on stdout
```

Two reference assets in this repo demonstrate AI-agent integration:

- [`scripts/claude-code-post-session.sh`](scripts/claude-code-post-session.sh)
  — example shell hook that reads a session summary from stdin,
  structures it as a schema-conforming JSON object via `jq`, and
  emits a candidate `brag add --json` invocation. Pure shell + `jq`;
  no Go dependency. Copy to wherever your Claude Code config
  expects hook scripts.
- [`examples/brag-slash-command.md`](examples/brag-slash-command.md)
  — example `~/.claude/commands/brag.md` slash-command template.
  Copy to your own `~/.claude/commands/` to expose `/brag` in
  Claude Code sessions.

Both assets honour the approval loop above: they help you draft a
brag entry, but you still review and approve before `brag add
--json` executes.

## Install as a Claude Code plugin (recommended)

The three integration pieces above — the slash-command, a session-capture
nudge, and a typed MCP write surface — ship as one Claude Code plugin:

    brew install jysf/tap/bragfile      # the binary the MCP server runs
    claude plugin marketplace add jysf/bragfile000
    claude plugin install brag@bragfile

This wires the `brag_add` / `brag_list` / `brag_memory` / `brag_search` /
`brag_stats` MCP tools (plus the `brag://` memory resources an agent can
auto-load with no tool call), the `/brag:brag` slash-command, and a quiet
capture-nudge Stop hook.
The loose files above remain for manual/standalone setup.

## Provenance: reserved `agent:` / `model:` tags

Agent-driven brags carry two reserved-namespace tags so multi-agent work is
attributable in hindsight: `agent:<name>` and `model:<id>` — lowercase, no
spaces, e.g. `agent:claude-code`, `model:claude-opus-4-8`. `agent` and
`model` are RESERVED prefixes (never topic tags), normally one of each per
entry, auto-populated by the MCP `brag_add` tool (rarely hand-typed). They
ride the normalized tags model (DEC-015) with zero schema change, so
`brag list --tag model:claude-opus-4-8` filters and `brag tags` counts them.

## Evidence links: the `commit:` tag

To tie a brag to the commit that proves it, add a `commit:<hash>` tag. This
works **today, with no new code** — it rides the same normalized tags model as
`agent:`/`model:` above (zero schema change), so `brag list --tag commit:<hash>`
filters and `brag tags` counts it.

```bash
brag add \
  -t "Shipped brag list --day for local calendar-day windows" \
  -p "bragfile" \
  -k "shipped" \
  -T "cli,ergonomics,commit:22d9f3a" \
  -i "One-liner for 'what did I do today/yesterday'; closes the since.go clock impurity."
```

Why a commit tag is worth the habit: it's **self-attesting** provenance. Anyone
with the repo can check that `22d9f3a` exists and read its author, date, and
message — no trust in the brag's own metadata required. That makes it a cheaper,
stronger evidence link than signing self-reported tags, and it pairs a career
claim with the artifact that backs it for retros and promo packets.

### Which ref to use — read this before reaching for a hash

**Prefer `pr:<number>` when the work went through a pull request.** It is the
most durable ref available, and under a squash-merge workflow it is often the
*only* one that survives:

- **A squash-merge destroys the commits you were looking at.** Merging PR #151
  replaced branch commit `4d6d24c` with a brand-new `29b6e88` on `main`.
  `4d6d24c` is no longer reachable from any branch, the branch ref was deleted,
  and it does not exist in a fresh clone at all — so `commit:4d6d24c` is an
  evidence link that verifies for nobody.
- **The proving commit usually does not exist yet when you capture.** If you
  brag at session end, before the PR merges, `HEAD` is a branch commit that is
  about to be rewritten. That is the single most likely way to record a hash
  that looks like evidence and is not.
- A PR number is known as soon as the PR is opened, is stable through squash,
  rebase and branch deletion, and carries the review discussion with it.

So, in order of preference:

1. **`pr:151`** — the work went through a PR. Use this.
2. **`commit:29b6e88`** — no PR, or you specifically mean one commit. Use the
   hash **on `main`**, not the branch hash you had mid-session.
3. **Several `commit:` tags** — genuinely independent commits with no PR tying
   them together. Tags are normalized (DEC-015), so multiple cost nothing;
   `MaxTagCount` is 32 and a hash is far under `MaxTagLen` 64.

**Never record a range** (`commit:abc..def`). It is not a git object, so nothing
can verify it — `git cat-file -t` fails on it — and it breaks `brag list --tag`,
which matches a tag exactly.

**`pr:` numbers are not unique across repos — the tag namespace is global.** A
PR number only means something relative to *a* repository, but tags are shared by
the whole corpus, so `pr:155` from one project and `pr:155` from another become
the same tag. This is not hypothetical: as of 2026-08-15 a `crustyimg` entry
carries `pr:155` and `pr:156`, and `bragfile` has its own real PRs #155 and #156.
`brag list --tag pr:155` returns them together. The consequence is narrow but
worth knowing: **an evidence tag is unambiguous when you read one entry** (the
entry's `project` tells you the repo) **and ambiguous when you filter the
corpus.** So use `--tag pr:<n>` together with `--project <name>`, and treat a
bare cross-corpus tag filter as a starting point rather than an answer. Commit
hashes do not have this problem — they are effectively unique — which is one more
reason to prefer `commit:` when no PR exists.

**When in doubt, record nothing.** A hash that does not resolve is worse than an
absent one, because it reads as evidence and silently is not.

Conventions for now (this is a documented pattern, not yet a validated field):

- Use the **abbreviated hash** the repo shows (≥7 chars), e.g. `commit:22d9f3a`.
  The entry's `project` already says which repo, so the bare hash is enough.
- Same family, same shape when you have them: `pr:<number>`, `issue:<id>`.
- One evidence tag per artifact; add more than one only if several commits truly
  constitute the win.

> **Status (PROJ-006):** `commit:`/`pr:`/`issue:` are a *convention we are
> dogfooding* right now, not yet enforced. A future PROJ-006 stage may promote
> them to typed, validated evidence links (rows, not freeform tags) — see the
> "capture completeness" pillar in the project brief. Until then: just use the
> tag.

## Three good examples

### Example 1 — shipped

```bash
brag add \
  -t "Shipped OAuth refactor reducing login latency p99 from 600ms to 120ms" \
  -p "platform-backend" \
  -k "shipped" \
  -T "auth,perf,backend" \
  -i "Unblocked mobile v3 release (hard dependency). Reduced aggregate login infra load by 40%." \
  -d 'Replaced per-request JOIN between users and sessions with a Redis-backed session cache. Changed query pattern in internal/auth/session.go and rolled out behind feature flag over a week. Full postmortem in doc-042.'
```

### Example 2 — shipped (a documentation artifact)

```bash
brag add \
  -t "Authored migration guide that shipped 3 teams from legacy SOAP to internal gRPC service" \
  -p "platform-infra" \
  -k "shipped" \
  -T "documentation,grpc,migration" \
  -i "Three teams (Fulfillment, Returns, Inventory) migrated within the quarter, eliminating the last SOAP services in the fleet." \
  -d 'Wrote comprehensive migration guide with per-language examples (Java, Python, Go) and a runbook for cutover. Ran 2 office-hour sessions answering team-specific questions. Published in internal wiki at /docs/soap-to-grpc.'
```

### Example 3 — fixed

```bash
brag add \
  -t "Fixed 3-year-old flaky test that blocked nightly deploy pipeline" \
  -p "observability" \
  -k "fixed" \
  -T "testing,ci,reliability" \
  -i "Restored nightly deploy pipeline to 100% pass rate from ~75%. Unblocked release cadence for 8 teams depending on the artifact." \
  -d 'Root-caused race condition in shared fixture initialization via targeted instrumentation. Flakiness appeared only under 4+ parallel test workers due to a Go channel buffer size of 1. Fix in internal/testutil/fixtures.go with an added sync.WaitGroup barrier.'
```

---

## Anti-examples (avoid these)

```bash
# ❌ Vague title
brag add -t "Did some coding today"

# ❌ No context, no impact
brag add -t "Fixed bug"

# ❌ Generic impact
brag add -t "..." -i "Improved things"

# ❌ Non-specific description
brag add -t "..." -d "worked on stuff"

# ❌ Flag leaked into the title — pass -p as a real flag, not inside -t.
#    Here "-p my-project" becomes part of the title string.
brag add -t "-p my-project Shipped the thing"
# ✅ Correct: the flag is a flag, the title is just the title.
brag add -p my-project -t "Shipped the thing"
```

The pattern in the first four: **no specific outcome.** A brag
entry without a specific outcome is a reminder, not an artifact.
The last one is a mechanical trap — before submitting, re-read the
title: if it starts with `-`, a flag leaked in.

---

## Reading entries back

```bash
brag list                                   # all entries, newest first
brag list --project platform-backend        # filter by project
brag list --tag auth --since 30d            # filter by tag + time
brag list --type shipped --limit 10         # most recent 10 shipped
brag show <id>                              # full entry as markdown
brag search "query"                         # full-text search across all fields
brag search "auth-refactor"                 # hyphens are literal, not operators (DEC-010)
```

Export a filtered slice for review documents:

```bash
brag list --project X --since 90d | while read -r line; do
  id=$(echo "$line" | cut -f1)
  brag show "$id"
  echo "---"
done > /tmp/review-draft.md
```

Rule-based digests and narrative bundles (no LLM in the binary — pipe
into your session for prose):

```bash
brag summary --range week                   # rolling 7-day digest, grouped
brag review --week                          # entries + reflection prompts
brag stats                                  # lifetime metrics
brag impact --quarter                       # this quarter's impact, by initiative
brag story --audience exec --quarter        # audience-shaped narrative bundle (threads + throughline + framing directive)
```

---

## If anything goes wrong

- `brag --version` fails: the binary may not be installed on PATH.
  Tell the user; don't try to install it from a non-canonical
  path.
- `brag add` returns exit 1: user error (missing title, invalid
  flag). Show the error, let the user decide.
- `brag add` returns exit 2: internal error (DB issue, disk full).
  Report to the user; don't silently retry.

---

## Short version (for session contexts)

> "After significant work ships, draft a `brag add` command with
> title, project, type, tags, impact, description. Present it to
> me, wait for approval, then execute. Don't post without approval.
> Focus the impact field on a specific metric or named outcome."

---

## Source

Canonical location: the `BRAG.md` file at the root of the
bragfile repo — `github.com/jysf/bragfile000/blob/main/BRAG.md`.
This file is kept in sync with the CLI's actual behavior; the
flags, field names, and examples above reflect shipped reality
and not aspiration.
