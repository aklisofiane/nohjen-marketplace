---
name: doc-generator
description: Use after a change ships to keep `docs/` to what code can't say — operator runbooks (setup, deploy, secrets, external-system quirks) and one decisions file per topic (`docs/decisions/ranking.md`) — and to close its spec in `.specs/`. Triggers on "document what I just changed", "update the setup docs", "write a runbook for X", "refresh / prune the docs". Usually answers with a proposed test, lint or type, or "no doc needed"; declines docs that restate code, types, file trees or design history (API, data-model, architecture, structure, design docs); prefers editing an existing runbook and deleting stale sections over adding.
---

# Doc Generator

Docs are for what the repo can't say for itself. Code, types and the file tree say what the system **is**; git and specs say how it got there; tests, lints and types enforce the rules. A measured ablation found docs that restate any of those are never opened and change no outcome. What survives is **operator runbooks** and **decisions** a check can't hold, kept as one file per topic. The default outcome is no new doc.

## 1. Scope

- **Default** → HEAD: `git show --name-only --pretty=format: HEAD` plus its message (merge: `git diff HEAD^1 HEAD --name-only`). Dirty tree → maybe uncommitted work (`git diff HEAD --name-only`); ask if unclear. Explicit paths → exactly those.
- **"Refresh / prune the docs"** → the prune pass (step 5) over all of `docs/`, plus root `README.md`, `CLAUDE.md` / `AGENTS.md`.

Read the changed code, not just the diff, and the existing docs you might touch.

## 2. Triage each thing worth knowing

For every fact the change makes worth knowing, pick one:

| The fact… | Do |
|---|---|
| Restates code, types, schema, routes, exports, tokens, the file tree, or why/how it was built | **Nothing.** Code and git hold it; the spec held the design. |
| Is a rule a machine can check (import boundaries, "every API route checks auth", "model calls go through the metered client", required env vars, a data invariant) | **Propose a check**: a test, lint rule, type, DB constraint or startup env schema — the file it goes in and a short sketch. Write it only on the user's yes, in the project's test style. |
| Is a human procedure (setup, deploy, rotate a secret, run a migration, an external system's quirks or limits) or a judgement no check can hold (why a non-obvious constraint exists, what not to try and why) | **Write it**, tersely — step 3. |

A "why" that guards one line (deliberate odd-looking code, a workaround, a constant's source) is a comment on that line, not a doc; see `<this skill's directory>/../../shared/comments.md`. A rule every agent session needs and no check can enforce is one line in `CLAUDE.md` / `AGENTS.md` — rarely, and replacing a line rather than adding one when possible.

Most changes end here with "no doc needed", maybe a proposed check. That is a correct result; say it in one line.

## 3. Where it goes

1. **An existing runbook or README section** on the same system — edit it in place. This is the default.
2. **A decision** (X chosen over Y, for a reason someone could forget and undo) → `docs/decisions/<topic>.md`, one file per area of the system (`ranking.md`, `auth.md`), never per spec or per decision. Several specs building on ranking all land in `ranking.md`; check for the topic's file before naming a new one. If the project already keeps numbered ADRs, follow that instead.
3. **A new runbook** only for a procedure or external system with no home yet: `docs/<verb-or-system>.md` (`setup-zoho.md`, `deploy.md`), or the project's own convention.
4. **Never create** `ARCHITECTURE`, `STRUCTURE`, `API`, `data-model`, `FRONTEND`, `DESIGN`, `SECURITY`, `RELIABILITY`, `design-docs/` or an `INDEX.md`. Their content is in step 2's first two rows.

If the user explicitly asks for one of the declined docs, say what would hold it instead (the code, a generated reference, a check) and write it only if they still want it.

## 4. Write

- **First line says who it's for and when to read it:** `> For: operators — setting up the Zoho integration on a new environment.` (or `agents —`).
- **Runbook shape:** prerequisites, numbered steps with copy-pasteable commands, how to verify it worked, known failure modes. Nothing else.
- **Decision shape:** `> For: anyone about to change <topic>.`, then one `##` per decision that still holds: what was chosen, why, what was rejected and why, what would justify revisiting. A few lines each; never how the code works. An overturned decision is **rewritten in place**: the old choice becomes a rejected alternative with the reason it lost. No "superseded", dates or history — git has those. A decision nobody would revisit anymore gets cut.
- **No restated code**, no pasted source, no names a rename would break unless the reader must type them (env var names, CLI commands, dashboard paths).
- **Every path a doc cites must exist.** Check with `test -e` before saving; if the project has a doc-path test, run it.
- **Replace, don't append.** Rewrite the affected section; delete what the change made stale. An update should rarely grow a doc.
- **No filler:** no overview, intro, summary, ToC, changelog, TODOs. Keep a runbook under ~100 lines.
- **Cut pass:** for each sentence, what would the reader do differently? Cut it if nothing.

## 5. Prune pass

On "refresh / prune", and on any doc you touch: classify each doc or section by step 2's table. Delete sections that restate code or describe removed things. For whole docs that only mirror code or design history, list them with a one-line reason and ask (`AskUserQuestion` when available) before deleting; offer checks for any enforceable rule they state. Fix or remove cited paths that no longer exist. If the project keeps an `INDEX.md`, keep its lines matching the files; don't create one.

## 6. Report

Short list: written or updated, deleted, checks proposed (or added), deliberately not written and why (one line). Lead with `**⚠ You should know**` (at most three lines, else omit) for a **Breaking** change consumers rely on, a **Manual step** (new env var, secret, migration) the runbook now demands, or a **Heads-up** that existing docs contradict the code in a way the code can't settle.

## 7. Close the spec loop

Runs whether or not a doc was written: the change shipping is what closes a spec. Spec content is design history — don't move it into `docs/`, except its decision: if the spec chose between real alternatives that someone might later undo, fold that into the topic's `docs/decisions/<topic>.md` (step 4 shape) before the spec goes, replacing any decision it overturns. Most specs don't need this. Skip silently if there's no `.specs/` or no plausible match; ignore files starting with `_`. Ask with `AskUserQuestion` when available.

- **`.specs/*/SPEC_PLAN.md`** — for an unchecked `- [ ]` item matching what shipped (by name in the changed files or commit message), ask *Mark complete* / *Not yet*. On yes, check it and append `— shipped in commit <sha>`.
- **Standalone `.specs/*.md`** — on a match, ask *Delete the spec file* / *Keep it* / *Leave it for me to handle*. Default to keeping; delete only on explicit confirmation, along with the pages beside it (`.specs/<slug>.spec.html`, `.brainstorm.html`, `.report.html`, whichever exist).
