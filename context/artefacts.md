---
kind: doctrine
status: live
---

# Artefact registry — prose companion

The machine authority is `context/artefacts.toml`: classes, their status
machines, and each kind's class, home, and naming scheme live **there**, read by
`aw lint` at commit time. This file carries what data cannot: purpose per kind
and the templates. It references the data file and never embeds a copy of it —
one authority, no drift.

The corpus is topic-first: standing and binding artefacts sit directly in the
root of `context/` under uppercase names; everything episodic and ephemeral
lives one topic directory below, in `context/engagements/<topic>/`, named
`<kind>-<slug>.md`. Frontmatter is the programmatic authority for `kind` and
`status`; the filename prefix is the human aid, and the lint checks they agree.

## Kinds

- **state** — the singleton handover (`STATE.md`). What a cold session needs to
  resume. Rewritten in place, never appended to.
- **doctrine** — how this workspace works: delivery model, roadmap, friction
  notes, this file. Rewritten in place as understanding changes.
- **decision** — a numbered, binding ruling with rationale, in the single
  append-only register `DECISIONS.md`. Entry discipline: the ruling, the
  load-bearing rationale, one line per alternative set aside, which stays open —
  thirty lines or fewer; evidence is referenced, never embedded.
  `Decision discipline` below says when a ruling becomes an entry and how a
  later entry changes it.
- **spec** — what and why, with acceptance criteria, before implementation.
  Authority ends at its application's exit gate.
- **plan** — units, dependencies, sequencing for an effort of one pull request
  or many. Same fate as spec: spent at the exit gate, residue lives in decisions
  and the ledger.
- **ledger** — the live run record of an engagement: lane map, unit and gate
  status, verification verbatim. Closes with the engagement.
- **handover** — the brief that launches a worker session on one unit. Expires
  when the unit merges.
- **report** — the worker's result coming back: what was done, what needs a
  decision, what is deferred or blocked.
- **probe** — a ground-truth investigation: verdict, findings, what needs a
  human decision. Same lifecycle as a report.

## Decision discipline

A ruling still being argued is drafted in the owning engagement's ledger, or in
`NOTES.md` when there is none. It enters `DECISIONS.md` once its question
settles and the human confirms it. At wrap-up, put each settled draft to the
human; a draft whose question is still open, such as one awaiting a longer
investigation, stays a draft without asking.

A ruling is decision-worthy when all four tests hold:

- there is a real choice between alternatives;
- it binds work beyond the plan, engagement or conversation that raised it;
- a later session would otherwise redo or reverse it unknowingly;
- its reason is recoverable from no other record.

Otherwise it goes elsewhere: a fact to `FINDINGS.md`, a rule of conduct to an
instruction file, a detail of carrying out a ruling to the plan, a reversible
local choice to the commit message. The plan is rewritten in place; a detail
that outlives it is promoted to a decision at the plan's exit.

A lasting entry answers the question rather than its current implementation,
says what would have to change for it to be revisited, and names what was set
aside and why, each under a `**Set aside:**` label. An alternative set aside
stays open: a genuine later override is a new entry, linked to the one it
changes by the marks below.

This guards against two failure modes:

- **Ratcheting.** A ruling entered while still argued can only grow a chain of
  superseding entries, because the register is append-only.
- **Plan details entered as decisions.** A detail the plan would rewrite in
  place becomes an entry that only a superseding entry can change.

### Supersession marks

A later entry M that changes an earlier entry N, wholly or in part, carries
`**Supersedes:** N.`, and N gains `**Superseded by:** M.`. The second mark tells
a reader of N that M changes it and must be read before relying on N. One form
covers a replacement, a narrowing, a partial override and a change to a single
bullet, and a mark may name several entries. The marks record how entries
relate, so they may be added to any entry, old or new; an entry's ruling,
rationale and alternatives stay as recorded.

`aw lint` reads the register in one form:

- An entry is a top-level numbered list item, identified by the number written
  before it. A bold title opening its text is optional, and is read only for the
  entry's date: the first `YYYY-MM-DD` in it. Anything inside an entry, a list
  included, is indented under its text.
- A mark is its bold label, then entry numbers separated by commas, then a full
  stop.

```markdown
1. **Release weekly (2026-10-01).** **Superseded by:** 2. <ruling and reasons>
2. **Release fortnightly (2026-10-28).** **Supersedes:** 1. <ruling and reasons>
```

The lint checks the marks once `workspace.toml` lists `supersession-marks` in
`proposals` in its `[template]` block. A `Superseded by` mark without the
matching `Supersedes` mark fails, and the reverse; a `Supersedes` mark naming
its own entry or a later one fails; a commit adding an entry that supersedes one
of the same date warns, since two sessions may have ruled in parallel. The
checks test that marks agree, not that every supersession is marked: an unmarked
contradiction passes. A register with no marks, or only legacy `SUPERSEDED by N`
prose, produces no finding. Without the opt-in, the append-only check reads a
mark added anywhere but the end of the register as a rewrite, and fails it as
`binding-rewritten`.

With the opt-in, the register's form can change, such as headings turned into
the entries above or a label renamed in every entry, in a declared format
change: a commit of its own that adds `reformatted` to the register's
frontmatter or changes its value, a date for instance. Every recorded entry
keeps its number and its place, every entry a mark names stays named, and the
commit adds no entry. `aw lint` compares no words: it fails a lost entry, a
dropped mark or an added entry, but does not check the order of entries. It
reports the changes of wording, grouped, warning of one confined to one or two
entries. Give the human your reading of each warning, and commit only after
their yes. The path update described under `Engagement lifecycle` is the one
exception: its warnings need no reading for the human.

## Routing — the subject owns the record

A record belongs to the topic that owns its **subject**, not the one where it
surfaced. A decision taken in a meeting, or a finding raised in a review, is
filed against the topic it acts on; the topic where it came up keeps one line
stating what was ruled plus the pointer, and nothing more.

Where a record is raised is not a property of the record. A cross-cutting source
— a one-to-one, a workshop, a review — therefore pulls records away from the
topics that own them unless it is routed **item by item**, keeping only what is
genuinely its own. Meetings are cross-cutting by nature, so this is systematic
rather than incidental.

Two boundaries:

- **The standing registers are exempt.** `DECISIONS.md` and `FINDINGS.md` are
  corpus-scoped by construction and the decision register is append-only, so an
  entry is _attributed_ to a topic, never relocated into one.
- **A subject with no topic stays an open item in `STATE.md`.** Do not create a
  topic to receive a single record.

If the owning topic has no ledger, open one. `STATE.md` is not a fallback home
for run detail.

## Remits — what an engagement counts against

> `remits` is a per-engagement, multi-valued classification tag on
> `[engagements.*]` naming which standing area(s) of responsibility an
> engagement's work counts against, independent of and orthogonal to its slug,
> status, activity and dependency graph.

"Standing area of responsibility" is deliberate: remits classify by the kind of
work, not by anyone's job title, so one engagement can carry two remits honestly
and the tags survive a role change.

The key is **required on every entry**, open or closed. An empty list is legal
and means someone looked and decided the engagement sits under no remit; absence
is an error, not "unclassified". The whole value is retrospective collection,
which only works when every entry is tagged, and an explicit `[]` turns an
omission into a decision.

The vocabulary is **the workspace's own** — the model ships none and demands
none at onboarding. Pick the smallest set of standing areas of responsibility
you would want to collect past work by, name them for the kind of work rather
than for a role, and keep them stable. Values are kebab-case, unique within a
list, and written on one line, the same constraint `depends-on` already carries
because the registry parser is line-based. The list is a set: the first element
is not a primary remit. With no declared vocabulary, the lint's first-appearance
notice is the only drift guard — it prints on stderr the first time a value
enters the register, and never blocks.

`aw lint --remits [<remit>]` lists the register keyed by remit, one
tab-separated line per pair. `STATE.md` is deliberately not a surface for
remits: it is the handover, not an index.

### When a thread leaves its engagement

> **A thread leaves its engagement when it acquires something of its own.** Any
> one of these is the trigger: it needs a spec, or a plan for more than one pull
> request; it produces a deliverable a reader outside the workspace will
> consume; or it gains an external counterpart (a project or issue series, a PR
> series, a chat thread it owns, a decision gate awaiting a named party). At
> that point open a new engagement for it in the same commit that files the
> first such artefact, deriving its own `remits`, and leave one line in the
> parent's ledger naming what moved and where. A thread that only accumulates
> ledger entries, however many, stays where it is. A plan for a single pull
> request is filed in the engagement that already owns the work; open a new
> engagement for it only when none fits. The trigger is a judgement the session
> makes; the lint does not detect it.

A spin-off derives its own `remits` from its own scope. The parent's list is the
starting point, not a constraint: adding and dropping are both ordinary, and a
spin-off often exists precisely because the parent's scope was wrong or has
since changed. A tag the engagement has not earned corrupts the retrospective
collection remits exist for, so an inherited value that does not fit is dropped.
There is no provenance key — the parent's pointer line and git history carry
that, and `depends-on` is the existing relation slot, which spin-offs rarely
need.

A **container** engagement, one whose role is to be the journal and topic board
for a remit, is an ordinary open engagement carrying that remit and nothing
else. The model has no journal flavour, no flag and no relaxed rules: a flag is
added when a concrete rule needs it, and no current rule breaks on a long-lived
open engagement.

## Engagement lifecycle

An engagement's directory location follows its registry status, never the other
way round. An **open** engagement lives at `context/engagements/<name>/`; once
its status turns **closed**, the directory moves to `context/archive/<name>/` in
the same commit that closes its episodic artefacts. `aw lint` enforces both
directions: an open engagement found under `context/archive/`, or a closed one
still under `context/engagements/`, is a finding. Archiving is not mandatory — a
closed engagement whose ephemera all graduated by deletion is free to have no
directory at all, exactly as before.

Moving the directory breaks the paths that cite it. `aw lint` does not report
them, so search `context/` for `engagements/<name>` and update them in two
steps:

1. **In the closing commit**, the paths in standing artefacts, such as
   `FINDINGS.md` and `NOTES.md`, and in open engagements.
2. **In the next commit**, the paths in binding registers, such as
   `DECISIONS.md`. This needs the `supersession-marks` opt-in, because the
   commit is a declared format change. Set `reformatted` to a value that differs
   from the committed one, so a second change on the same date takes a suffix.
   The commit holds nothing else: stage it and run `aw lint` before committing,
   and undo every change of wording it reports that is not a path following its
   target. If no path in a binding register needs updating, skip this commit and
   leave `reformatted` alone.

To update a path, change `engagements/` in it to `archive/`, and only where the
file or directory it names exists under `context/archive/<name>/`; a path to a
deleted file stays as written. Leave text that records the old location on
purpose, such as an account of the move, and leave the records of archived
engagements, the one just moved included, as they are. Stale paths into
engagements archived earlier are updated the same way.

## Non-entity directories

Two directories may sit inside a topic beside its artefacts, both declared in
`artefacts.toml` under `[subdirectory.*]`:

- **`attachments/`** — tracked. Source material an artefact is **derived from**:
  transcripts, whiteboard exports, meeting notes, third-party documents. It
  carries no `kind` and no `status` and is not lintable, because a `.json`
  export has nowhere to put frontmatter.
- **`tmp/`** — untracked working scratch.

The no-subdirectory rule binds model **entities**, whose address is their
filename; these are not entities, so they are outside it. Nesting inside them is
unconstrained.

Handling attachments:

- **Prefer citing over copying.** If the original has a durable home under your
  control, cite it and commit nothing. Copy only when the source belongs to
  someone else and can be edited or revoked.
- **Its life is the derived artefact's need for it, not the topic's.** Once the
  derived artefact is self-sufficient, an attachment **graduates like an
  ephemeral** — delete the file, git is the archive.
- **Never cite another topic's `attachments/`.** Copy the excerpt into your own
  artefact, or cite the external source.

## Agent surfaces are out of scope

Three directories in the workspace layer belong to agent tooling rather than to
this model, and the lint skips everything beneath them:

- **`.skills/`** — workspace-local skills.
- **`.claude/`** and **`.agents/`** — per-tool agent configuration: subagent
  definitions, commands, output styles.

Their markdown carries frontmatter of a **foreign schema** — a skill declares
`name` and `description`, never `kind` and `status` — so there is nothing here
for the model to check and no authority for it to check against. The exclusion
is by directory, not by filename: the whole tree is the tooling's, and a
`SKILL.md` basename rule would also excuse a stray one sitting inside
`context/`.

Skills that reach a workspace by symlink from a member repository are invisible
to the lint regardless, because git tracks the link and not the target; this
rule is what admits workspace-local ones kept in the workspace's own history.

## Templates

An artefact declares its `kind` and inherits whatever the template below
currently says — templates live here so they cannot drift per file. Statuses
shown are the opening state; the legal set is the class's machine in the TOML.

### doctrine

```markdown
---
kind: doctrine
status: live
---

# <Topic>

<What this governs and why it exists. Rewrite in place; never append
corrections.>
```

### spec

```markdown
---
kind: spec
status: open
---

# <Topic> — spec

<Context: what problem, why now, which decision authorised it.>

## Requirements

## Acceptance criteria

## Out of scope
```

### plan

```markdown
---
kind: plan
status: open
---

# <Effort> — plan

<Which spec/decision this executes. Engagement name for spawned ephemera.>

## Decisions binding this plan

## Units

### <U1 — name>

- <scope>
- Acceptance: <verifiable criterion>

## Sequencing

## Out of scope
```

### ledger

```markdown
---
kind: ledger
status: open
---

# <Engagement> — run ledger

<Plan it executes. Lane map if parallel.>

## Board

| Unit | State | PR | Notes |
| ---- | ----- | -- | ----- |

## Verification (verbatim)
```

### handover

```markdown
---
kind: handover
status: open
unit: <ID>
---

# <Unit> — worker handover

## Execution posture

## Scope

## Objective

## Acceptance

## Out of scope

## Read-first (in order)

## Gates that still bind

## Verification bar (verbatim in the report)

## Report-back contract
```

### report

```markdown
---
kind: report
status: open
unit: <ID>
---

# <Unit> — worker report

## Done

## Decisions needed

## Deferred

## BLOCKED
```

### probe

```markdown
---
kind: probe
status: open
---

# <Question> — probe

## Verdict

## Findings

## What needs a human decision
```

### state — open-item entry

`STATE.md` is a maintained singleton, but each entry under its `## Open items`
section has a fixed shape, enforced by `aw lint` against the caps in the
registry's `[state]` table (`max_items`, `field_tokens`, `rollup_tokens`,
`next_entries`, `stale_days`; defaults 12, 50, 25, 8, 30):

```markdown
### <slug> (<YYYY-MM-DD, the date this entry was last rewritten>)

- Now: <where it stands, present tense>
- Next: <the immediate next action>
- Blocked: <the external gate or dependency the item waits on, or —; never a
  restatement of Next>
- Ledger: <the engagement's ledger, or its plan or spec while no ledger exists,
  or — for a subject with no topic>
```

Now, Next and Blocked carry at most `field_tokens` tokens each (a token is one
whitespace-delimited field); Ledger is one line. An item's subject is one live
thread: an engagement carrying several independent threads holds several items,
slugged `<engagement>/<thread>`, and the file holds at most `max_items` items in
all, so a split costs a slot. Past `stale_days` the lint warns — on every
commit, never blocking — until the item is genuinely rewritten; a legitimate
refresh re-reads the item against reality and rewrites or confirms it, and if
the refresh is real work it earns a `## Next` pointer. Bumping the date without
that re-check is date-washing, which turns the date into false certification.

The heading slug (or its part before `/`) must name an open engagement in the
registry whose `activity` is not `dormant`. A subject with no topic takes the
reserved `item-` prefix and `Ledger: —`; the lint checks the two populations
separately. An orphan item is a parking slot — four fields and no ledger. The
moment work on it produces anything ledger-worthy, it graduates into an
engagement of its own; all three exits — graduate, resolve in place, drop —
delete the item in a commit, residue routed first. Its slug is a permanent
address cited by other records: never renamed, never reused.

An open engagement declared `activity = "dormant"` in the registry — nothing in
flight to resume, and nothing queued that a session could start without a new
trigger — holds no item. It appears instead as one undated line under
`## Dormant engagements`, at most `rollup_tokens` tokens. The section itself is
required only while a dormant open engagement exists — a workspace with none may
omit it:

```markdown
- <engagement-slug>: <one clause> — <ledger, plan or spec path>
```

`STATE.md` also opens with a mandatory `## Next` section: an ordered list of at
most `next_entries` lines, each naming an existing item slug plus a clause —
pointers into the items, never new prose; the lint fails a line naming a slug
that does not exist.

Write fields in plain language — an engagement's own vocabulary stays in the
plan or ledger the entry points at. No fenced code blocks anywhere in
`STATE.md`: verbatim output belongs to the owning ledger.

`decision` has no template: decisions are numbered entries in the `DECISIONS.md`
register, whose header carries the entry discipline.
