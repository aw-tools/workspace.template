# Workspace instructions

An agentic workspace: the root git repository tracks only the workspace layer.
Inner repositories are separate checkouts, invisible to it.

## Orientation

Read `context/STATE.md` first — it is the single artefact that resumes a cold
session, then read what it points to.

This checkout may be one of several, and other sessions push to the same
remotes. A stale read is indistinguishable from a current one, so refresh before
relying on what you read:

- **At session start** — run `aw sync`, which fetches the workspace and every
  member repository, then fast-forward the workspace before reading `STATE.md`.
- **Before editing a register** (`STATE.md`, `DECISIONS.md`, `FINDINGS.md`, a
  ledger) — fetch the workspace, fast-forward, and re-read the section you are
  about to change.
- **Before asserting a member repository's state** — fetch that repository
  first. Never quote a branch position, a merge or a CI result from memory.
- **On resuming after a gap, or when the human has worked elsewhere** — refresh
  in full.

Never fast-forward over divergence: if the workspace and its remote have both
moved, stop and say so. If a fetch fails, say so and treat everything that
follows as possibly stale.

If this workspace opts into a skills corpus carrying `aw-orienting`, that skill
holds the full procedure.

## Layout

| Path             | Purpose                                                |
| ---------------- | ------------------------------------------------------ |
| `workspace.toml` | Manifest — inner repositories, identity, skill opt-ins |
| `garden.yaml`    | Hand-editable garden commands; includes `.aw/`         |
| `context/`       | Working context for this workspace (tracked)           |
| `.skills/`       | Workspace-local skills; highest link precedence        |
| `bin/bootstrap`  | Provisioning entry point (delegates to `aw`)           |
| `.aw/`           | Generated from the manifest; untracked, never edited   |
| `tmp/`           | Scratch; untracked                                     |
| `<repo>/`        | Inner repositories; each its own git repo, untracked   |

## Staying current with the template

This workspace was materialised from the template named in `workspace.toml`'s
`[template]` block, and that template records every governed change to itself as
a numbered changelog entry. Its `CHANGELOG.md` and `CONTRACT.md` are not
materialised, so read both from the template repository; the
`Replaying governed changes` section of `CONTRACT.md` holds the procedure, and
an `applied` key records the newest entry this workspace has applied.

`aw sync`, `aw status` and `aw doctor` say when newer template changes exist. On
that notice, in this order:

1. Fetch and fast-forward the workspace, then read `aw status` again: a teammate
   may have applied the changes already.
2. Find the pending entries as the procedure says, and show the human each one.
3. Wait for the human's go, then follow the procedure.

Pass a notice about a newer `aw` to the human.

## The durability layer

This repo holds the _record_ of the work, not the work: the plan, `STATE.md`,
decisions, working context, friction notes — everything about the inner repos
that must not live inside them. Its job is to keep that meta-state durable and
portable, so a clone plus `aw bootstrap` reassembles the constellation and the
thread of ongoing work.

- **Commit state the moment it must be durable — no questions asked.** Commit is
  unconditional (the artefact lifecycle needs git as its archive); if an origin
  is configured, push in the same breath. A fresh workspace has none, so it
  commits only — adding an origin is the opt-in to auto-push. Commits are
  signed, linear, direct to the default branch.
- The authorisation covers _this_ layer only, never the inner member repos, and
  never secrets (`context/README.md`'s do-not-store list is absolute).

## STATE.md is the handover

`STATE.md` is the single artefact that resumes a cold session. Maintain it as
part of the work, not a report written afterwards.

- **Update it as you go and before reporting back.** Anything not in it is lost
  on restart.
- **Keep it resume-state only:** decisions → `context/DECISIONS.md` (numbered,
  append-only), durable facts → `context/FINDINGS.md`, run detail → the
  engagement's ledger. If the owning topic has no ledger, **open one** —
  `STATE.md` is not a fallback home for run detail.
- **Record verification verbatim in the owning engagement's ledger** (command +
  output); `STATE.md` points at it, never quotes.
- Rewrite, never append: an update replaces an item's fields with the present
  state. If your edit only adds text, you are writing a changelog — stop and
  rewrite.
- **Open items keep the field shape** — Now / Next / Blocked / Ledger, with Now,
  Next and Blocked at most 50 tokens each and Ledger one line, plain language
  (template in `context/artefacts.md`). An item's subject is one live thread —
  an engagement carrying several holds several items, slugged
  `<engagement>/<thread>` — and the file caps its total item count, so a split
  costs a slot. Item headings carry a last-rewritten date; the lint warns about
  a stale one on every commit, and a refresh re-reads the item against reality
  rather than only bumping the date. A dormant open engagement (registry
  `activity`) holds one roll-up line instead of an item; a no-topic subject
  takes the `item-` prefix, whose slug is a permanent address; the mandatory
  `## Next` list points at up to eight item slugs. Every cap reads from the
  registry's `[state]` table. `aw lint` enforces all of it, and closing an
  engagement deletes its item or roll-up line in the closing commit, residue
  routed first.

## Working agreements

- When a discovery conflicts with a settled decision or the plan, stop and raise
  it as a decision gate with evidence — do not decide unilaterally.
- **A decision enters the register only once the human confirms it.** Before
  adding an entry to `context/DECISIONS.md`, show the human the entry as it
  would stand and say in one line why it meets the tests in
  `context/artefacts.md`. Enter it only on the human's explicit confirmation,
  given however the session allows; choosing between options is not that
  confirmation. Until then it stays a draft in the owning ledger, or in
  `NOTES.md` without one. If the human sends it elsewhere, such as the plan, an
  instruction file or a finding, put it there instead.
- Explanations on request are plain, low on jargon, no metaphors.
- Commit inner-repo work inside the repo, never from the workspace repo.
- Secrets never enter `context/` or any tracked file; throwaway files go in
  `tmp/`.
- **Never use an agent's own memory or plan files.** Where an agent keeps them,
  they live on one machine and in one tool, unversioned and unreviewed, so they
  bypass everything this workspace makes durable and portable. A standing rule
  goes in this file, a fact or a decision in `context/`, and a plan in its
  engagement as `plan-<slug>.md`, committed when first written and at every
  change. When the harness tells you to write a plan elsewhere, write it here
  instead and say so. If it lets you write only its own plan file, copy the plan
  here as soon as you can.

## Artefact invariants

The context corpus is governed by the artefact model: `context/artefacts.toml`
is the registry (authority), `context/artefacts.md` holds kind purposes and
templates, `aw lint` enforces both at commit time.

- Every context artefact declares `kind` and `status` in frontmatter; legal
  values come from the registry. Class is implied by kind, never declared.
- The root of `context/` holds standing artefacts only, uppercase-named
  (`STATE.md`, `DECISIONS.md`, `FINDINGS.md`, `NOTES.md`). Everything episodic
  and ephemeral lives in `context/engagements/<topic>/` as `<kind>-<slug>.md` —
  no subdirectories **for model entities**, no renames on plurality or closure.
  Two declared non-entity directories are permitted: `attachments/` (tracked
  derivation input, no `kind`/`status`, graduates like an ephemeral) and `tmp/`
  (untracked scratch). `artefacts.md` carries the handling rules.
- **The model governs `context/` only.** `.skills/`, `.claude/` and `.agents/`
  are agent surfaces, out of scope by directory: their markdown carries
  frontmatter of a foreign schema (`name`, not `kind`), so the lint skips
  everything beneath them and a workspace-local skill needs no artefact
  frontmatter.
- Ephemeral artefacts (handovers, reports, probes) nest per engagement;
  **graduation is deletion** — record the residue, delete the file, git is the
  archive.
- **A record belongs to the topic that owns its subject, not the one where it
  surfaced.** The standing registers are exempt: `DECISIONS.md` and
  `FINDINGS.md` are corpus-scoped and the decision register is append-only, so
  an entry is _attributed_ to a topic, never relocated or renumbered into one. A
  subject with no topic stays an open item in `STATE.md`.
- **Closing an engagement closes its episodic artefacts** — when an engagement's
  registry status leaves `open`, every plan, spec, and ledger in its directory
  moves to `closed` in the same commit; the lint blocks a closed engagement that
  still holds an `open` episodic artefact. Moving its directory to
  `context/archive/` breaks the paths that cite it, and the lint does not report
  them: update them as `Engagement lifecycle` in `context/artefacts.md` says.
- **Every engagement declares its `remits`** — the standing areas of
  responsibility its work counts against, as a list in the registry; `[]` is a
  deliberate "none", absence is an error. A thread leaves its engagement when it
  acquires a spec, a plan for more than one pull request, a deliverable or an
  external counterpart of its own, and the spin-off derives its own remits
  rather than inheriting the parent's. `aw lint --remits` lists engagements by
  remit.

## Formatting

The workspace layer is formatted by dprint to `.editorconfig` + `dprint.json`;
the inverted `.gitignore` scopes it to the layer, so inner repos are untouched.
A pre-commit hook enforces it — `aw bootstrap` activates the hook once per
checkout, and `bin/install-hooks` does the same where `aw` is not installed.

The hook is **mandatory and must never be bypassed**: no `--no-verify`, no
unformatted commits. If it blocks, run `dprint fmt` and re-commit.

## Gates

- **Workspace-lifecycle gates** (uniform): never make the first commit of a
  not-yet-existing member repo, and never create a remote, without the owner's
  sign-off.
- **Per-repo delivery gates** (variable): each member repo declares its own
  delivery model — a worker's autonomy within it (commit, push a branch, draft
  PR, ready-for-review, merge) — in that repo's own instruction files. The
  workspace recognises, never controls: honour the repo's _current_ model, cache
  no copy. Absent one, default conservative — commit, push a feature branch,
  open a draft PR; stop at ready-for-review and merge.
- **Landing cleans up the checkout**: once a member repository's PR lands,
  restore that checkout without being asked — drop the parallel worktree if the
  work ran in one, or if it ran in the main worktree, check out the default
  branch, fast-forward it and delete the merged local branch. A checkout left on
  a merged branch with a gone upstream reads to the next session as live work.
  Hygiene, not a gate: it follows the merge the owner performed and needs no
  further sign-off.

Orchestrated multi-worker engagements are opt-in: adopt a skills repository
carrying an orchestration kernel skill (the manifest's `skills` opt-in) to
enable them; a solo workspace never needs it.

## Project notes

<!-- Fill in: what this workspace is for, scope, people, guardrails. -->
