# Changelog

This file lists one entry per governed change to this template. An instance
replays the released entries it has not applied yet, in order, to bring its own
copy of the governed layer up to date. It is not a release-notes file, and it
does not follow the Keep a Changelog convention: that format answers "should I
upgrade?"; this one answers "how do I apply this?"

For the replay procedure, see the `Replaying governed changes` section of
[`CONTRACT.md`](CONTRACT.md) in this repository.

## What counts as a governed change

A governed change is any commit to this template that touches a tracked path
surviving materialisation. That is everything tracked, minus the paths listed in
[`.seedignore`](.seedignore), minus the seed-only skeletons an instance owns
from the moment it is created and never syncs again: `workspace.toml`,
`README.md`, `tmp/.keep`, and the four register skeletons `context/STATE.md`,
`context/DECISIONS.md`, `context/FINDINGS.md`, and `context/NOTES.md`.

Governed does not mean identical. An instance may edit its own copy of a
governed file. Governance means a change arrives with instructions for applying
it, not that the two copies converge.

## Ordering

Entries are listed newest first, but applied oldest first, in ascending id
order, with no skipping.

## Baseline

No history is retro-filled. An instance's baseline is derived from its recorded
provenance, not assumed to be zero. The `Recorded provenance` section of
[`CONTRACT.md`](CONTRACT.md) owns the fields `aw init` records.

An instance whose manifest carries no `applied` marker takes as its baseline the
newest entry id present in the template at its recorded `sha` — everything at or
below that id is already in the files it was created with. An instance replays
only entries above that baseline.

The `Already applied when` skip test remains the safety net for a partially
applied or hand-edited instance, not the mechanism that makes the baseline work.

## Versions and entry ids

A version tag, such as `v0.1.0`, is what a human pins with
`aw init --template <url>@<ref>`, and what `aw`'s built-in default names. One
tag may carry several entries. An entry id, such as `1`, is what an instance
replays from, because an instance can sit part-way through a release and must
still resume correctly from its own position.

## Entry format

Each entry is a level-three section beneath `## Entries`, headed
`N — <imperative summary>`, where `N` is a plain integer id, monotonic, never
reused and never renumbered. An entry carries the following fields, in this
order:

- `Date` — when the change landed here.
- `Template ref` — the commit or pull request that landed it, so a reader can
  see the diff. Never a substitute for following the steps.
- `Paths` — the governed paths touched.
- `Kind` — `replace` (copy this template's version of the file, then strip the
  decision citations, which address this template's own register and mean
  nothing in an instance's) or `adapt` (the instance authors an equivalent
  change itself; the entry says what must be true afterwards).
- `Change` — one short paragraph, in plain words, saying what changed and why.
- `Migration` — ordered imperative steps, including any backfill of content the
  instance already holds. This is the field the whole file exists for: an
  instance several releases late must be able to apply the entry without diffing
  anything.
- `Already applied when` — the skip test: an observable condition or a command,
  so replay is idempotent and a half-applied instance can tell where it stopped.
- `Verify` — a check that fails before the entry is applied and passes after.
  Name `aw lint` only where the lint actually enforces this change; otherwise
  state what to look for.
- `If your copy has diverged` — present only for files instances commonly edit;
  states what to preserve and what must change regardless.

An entry says how to apply a change, never how to undo one; reversal is out of
scope.

## Entries

### 14 — Act on the update notices from `aw`

- **Date:** 2026-12-24
- **Template ref:** #43
- **Paths:** `AGENTS.md`
- **Kind:** `adapt`
- **Change:** From 0.8.0, `aw sync`, `aw status` and `aw doctor` say when newer
  template changes exist. `AGENTS.md` now says what an agent does then, and
  starts a session with `aw sync`. The replay procedure in `CONTRACT.md` now
  reads the newest release and ends by recording it in `ref` and `sha`.
- **Migration:**
  1. Install or upgrade `aw` to 0.8.0 or later.
  2. In the Orientation section of your `AGENTS.md`, take this template's
     session-start rule, which names `aw sync`.
  3. In the section of your `AGENTS.md` that names the replay procedure (entry
     5), add this template's text on the notices: from "`aw sync`, `aw status`
     and `aw doctor`" to the end of its `Staying current with the template`
     section.
- **Already applied when:**
  `tr -s '[:space:]' ' ' < AGENTS.md | grep -q 'At session start[^.]*aw sync.*aw status. again.*human.s go'`
  exits 0.
- **Verify:** the condition under `Already applied when` holds. Before the
  change it fails.
- **If your copy has diverged:** do not replace a rule you have reworded; add
  what it lacks. These must hold: a session starts with `aw sync`; on a template
  notice the agent fetches, fast-forwards, reads `aw status` again, shows the
  human each pending entry and waits for a go; a notice about `aw` goes to the
  human. Where your wording differs, the phrase test counts as passed when these
  hold.

### 13 — Keep plans in the workspace

- **Date:** 2026-12-23
- **Template ref:** #42
- **Paths:** `.claude/settings.json`, `AGENTS.md`, `context/artefacts.md`
- **Kind:** `adapt`
- **Change:** An agent can save a plan in its own folder, on one machine and
  outside git, where other sessions and machines never see it. `AGENTS.md` now
  sends every plan to its engagement. The template turns off Claude Code's plan
  sidebar, which asks for such files. A plan for a single pull request goes in
  the engagement that owns the work and opens a new one only when none fits.
- **Migration:**
  1. In your `AGENTS.md`, replace the rule on agent memory with this template's
     rule on memory and plan files. In the bullet on `remits`, take this
     template's sentence on when a thread leaves its engagement.
  2. In your `context/artefacts.md`, take this template's wording for the `plan`
     bullet under `Kinds` and for the quoted rule under
     `When a thread leaves its engagement`.
  3. If you keep a `.claude/settings.json`, set `"cc-plugin-plan@builtin"` to
     `false` under `enabledPlugins`, keeping your other keys. Edit the file by
     hand: `claude plugin disable` writes to your user settings instead.
- **Already applied when:**
  `tr -s '[:space:]' ' ' < AGENTS.md | grep -q 'own memory or plan files.*a plan for more than one pull request'`
  and
  `tr -s '[:space:]>' ' ' < context/artefacts.md | grep -q 'a plan for more than one pull request'`
  succeed, and `.claude/settings.json`, where you keep one, sets the key to
  `false`.
- **Verify:** the condition under `Already applied when` holds. Before the
  change it fails.
- **If your copy has diverged:** do not replace a rule you have reworded; add
  what it lacks. Two things must hold: every plan is filed in its engagement,
  never only in the agent's own files; and a plan for a single pull request
  stays in the engagement that owns the work. Where your wording differs, the
  phrase tests count as passed when both hold.

### 12 — Update the paths that cite an archived engagement

- **Date:** 2026-12-23
- **Template ref:** #41
- **Paths:** `AGENTS.md`, `context/artefacts.md`
- **Kind:** `adapt`
- **Change:** Archiving an engagement moves its directory, so paths citing it
  pointed at nothing, and correcting one in `DECISIONS.md` failed as a rewrite
  of a binding register. The closing commit now updates the paths in standing
  artefacts and open engagements, and the next commit those in binding
  registers, as a declared format change holding nothing else. `AGENTS.md`
  points to the rule, because `aw lint` does not report a stale path.
- **Migration:**
  1. Check that entry 10 is applied: this change needs its `supersession-marks`
     opt-in and `aw` 0.7.0 or later.
  2. In the Engagement lifecycle section of your `context/artefacts.md`, add
     this template's text from "Moving the directory breaks the paths that cite
     it" to the end of the section.
  3. In your `context/artefacts.md`, end the paragraph on the declared format
     change, which here begins "With the opt-in", with this template's sentence
     on the path update and its warnings.
  4. In your `AGENTS.md`, end the bullet on closing an engagement with this
     template's sentence on the paths that cite its directory.
  5. Optional, after committing this entry: update the stale paths into
     engagements you archived earlier, as the new text says.
- **Already applied when:**
  `awk '/^## /{f=($0=="## Engagement lifecycle")} f && /reformatted/{e=1} END{exit !e}' context/artefacts.md && tr -s '[:space:]' ' ' < AGENTS.md | grep -q 'breaks the paths that cite it'`
  exits 0: the section names `reformatted`, and `AGENTS.md` points to it.
- **Verify:** the condition under `Already applied when` holds. Before the
  change it fails.

### 11 — Name `aw bootstrap` as the way to activate the hook

- **Date:** 2026-10-30
- **Template ref:** `feat/decision-register-discipline`
- **Paths:** `AGENTS.md`
- **Kind:** `adapt`
- **Change:** `AGENTS.md` told an instance to activate the pre-commit hook with
  `bin/install-hooks`, although `aw bootstrap` already does it, setting
  `core.hooksPath` to `.githooks` when that is unset. The Formatting section now
  names `aw bootstrap`, and keeps `bin/install-hooks` for a checkout without
  `aw`.
- **Migration:**
  1. In the Formatting section of your `AGENTS.md`, make the sentence naming
     `bin/install-hooks` say, in that one sentence, that `aw bootstrap`
     activates the hook and that `bin/install-hooks` does the same where `aw` is
     not installed. If no sentence there names `bin/install-hooks`, add this
     template's. This template's wording is the reference.
- **Already applied when:**
  `awk '/^## /{f=($0=="## Formatting")} f{s=s" "$0} END{n=split(s,a,/\. /); for(i=1;i<=n;i++) if(a[i]~/bin\/install-hooks/ && a[i]~/aw bootstrap/) e=1; exit !e}' AGENTS.md`
  exits 0: one sentence of the Formatting section names both.
- **Verify:** the condition under `Already applied when` holds. Before the
  change it fails, because the sentence naming `bin/install-hooks` does not name
  `aw bootstrap`.

### 10 — Mark superseded decisions, enter decisions once settled

- **Date:** 2026-10-30
- **Template ref:** `feat/decision-register-discipline`
- **Paths:** `AGENTS.md`, `context/artefacts.md`
- **Kind:** `adapt`
- **Change:** A reader reaching a superseded decision first saw nothing saying a
  later one changed it, and a ruling entered while still argued could only be
  corrected by more entries. Workspaces opt into the `supersession-marks`
  contract proposal: both entries carry a mark naming the other, and `aw lint`
  checks that the marks agree. `context/artefacts.md` states the entry form, the
  marks and when a ruling becomes an entry; `AGENTS.md` has the human confirm
  each entry first.
- **Migration:**
  1. Install or upgrade `aw` to 0.7.0 or later. An older `aw` fails or refuses
     commits the steps below make.
  2. Add the `Decision discipline` section, its `### Supersession marks`
     subsection included, to your `context/artefacts.md` after `Kinds`. In the
     `decision` kind, replace `one line per rejected alternative` with
     `one line per alternative set aside, which stays open`, and add the
     sentence pointing to `Decision discipline`. This template's wording is the
     reference.
  3. Add the bullet that a decision enters the register only once the human
     confirms it to the working agreements in your `AGENTS.md`, taking this
     template's wording as it stands.
  4. In one commit, add `proposals = ["supersession-marks"]` to your
     `[template]` block after `contract`, and mark both sides wherever one
     entry's prose says it changes another, wholly or in part. Replace each
     legacy `SUPERSEDED by N` with `**Superseded by:** N.`, keeping its numbers,
     and give entry N the matching mark. A register with no supersessions takes
     the opt-in alone.
  5. In a later commit, bring the header of your `context/DECISIONS.md` in line
     with this template's, which states the entry form and the marks. Once the
     register holds an entry, the opt-in lets its header change; a register
     holding none changes it in a declared format change, as
     `context/artefacts.md` describes.
- **Already applied when:**
  `awk '/^\[/ { t = ($0 == "[template]") } t && /^[[:space:]]*proposals[[:space:]]*=.*"supersession-marks"/ { f = 1 } END { exit !f }' workspace.toml`
  exits 0, `grep -q 'only once the human confirms it' AGENTS.md` and
  `grep -q '^## Decision discipline' context/artefacts.md` find a line, and
  `tr -s '[:space:]' ' ' < context/DECISIONS.md | grep -q 'top-level numbered list item'`
  succeeds.
- **Verify:** the condition under `Already applied when` holds, and
  `aw lint --all` exits 0, which under the opt-in means every mark agrees with
  its counterpart. Before the change the condition fails.
- **If your copy has diverged:** a register whose entries are headings, or use
  older labels such as `**Rejected:**` for `**Set aside:**`, converts after step
  4 in a declared format change, per `context/artefacts.md`. Headings take step
  4's opt-in alone; their marks and step 5 follow the conversion. On any
  warning, commit only after the human's yes to your reading of each. A
  `## N. Title` register needs `aw` 0.7.1 or later to convert. A suffixed id
  (`80a`) has no list form: stop and tell the human.

### 9 — Ban agent memory

- **Date:** 2026-10-28
- **Template ref:** `feat/agent-memory-off`
- **Paths:** `.claude/settings.json`, `AGENTS.md`
- **Kind:** `adapt`
- **Change:** An agent that keeps a private memory holds it on one machine,
  unversioned, and loads it into every session as if it were a rule. The
  workspace layer is the only durable record, so `AGENTS.md` forbids using agent
  memory. Where an agent has a switch, the template sets it: today that is
  Claude Code's, in `.claude/settings.json`, and `aw` warns when that file does
  not switch it off.
- **Migration:**
  1. Install or upgrade `aw` to 0.6.0 or later.
  2. Add the rule to `AGENTS.md`; this template's wording is the reference.
  3. If you keep a `.claude/settings.json`, set `"autoMemoryEnabled": false` in
     it, keeping your other keys.
- **Already applied when:** `aw --version` reports 0.6.0 or later, `aw doctor`
  prints no `agent memory` line, and `AGENTS.md` carries the rule.
- **Verify:** the condition under `Already applied when` holds. Before the
  change it fails on every instance: `AGENTS.md` lacks the rule, and where
  `.claude/settings.json` exists without the key, `aw doctor` also prints the
  `agent memory` warning.

### 8 — Lint artefacts with `aw lint`

- **Date:** 2026-10-03
- **Template ref:** `feat/aw-lint`
- **Paths:** `.awlintignore`, `.gitignore`, `.githooks/pre-commit`,
  `bin/lint-artefacts`, `AGENTS.md`, `context/artefacts.md`,
  `context/artefacts.toml`
- **Kind:** `adapt`
- **Change:** `aw lint`, in `aw` 0.4.0, replaces `bin/lint-artefacts`. The paths
  it skips live in `.awlintignore`, and it needs `contract` in `workspace.toml`.
- **Migration:**
  1. Install or upgrade `aw` to 0.4.0 or later.
  2. Copy this template's `.awlintignore` to your root and add `!.awlintignore`
     to your `.gitignore` re-includes. Stage both before anything else: a
     commit's `aw lint` reads `.awlintignore` from what is staged, not from
     disk, so a migration spread over several commits needs it staged in the
     first.
  3. Add `contract = 1` to your `[template]` block unless it has a `contract`
     key.
  4. Delete every ephemeral artefact whose status is `graduated` or `expired`.
     In the commit that deletes a graduated one, change a standing, binding or
     episodic artefact, such as a ledger, to hold its residue. `aw lint` fails a
     commit on either; `bin/lint-artefacts` checked neither.
  5. In `.githooks/pre-commit`, replace the `bin/lint-artefacts` step with this
     template's `aw lint` steps.
  6. Name `aw lint` where `AGENTS.md`, `context/artefacts.md`,
     `context/artefacts.toml` and the header of `context/STATE.md` name
     `bin/lint-artefacts`.
  7. Delete `bin/lint-artefacts`.
- **Already applied when:** `git ls-files --error-unmatch .awlintignore`
  succeeds, `grep -Eq '^[[:space:]]*contract[[:space:]]*=' workspace.toml`
  matches and `bin/lint-artefacts` is gone.
- **Verify:** `aw lint --all` exits 0 and
  `grep -qx 'contract = 1' workspace.toml` matches; before the change
  `aw lint --all` exits 2.
- **If your copy has diverged:** `aw lint` carries this template's checks, step
  4's two among them, and no others. Move any path your script skipped into
  `.awlintignore`, and raise any check you added with the human before deleting
  the script.

### 7 — Point the bootstrap shim at the install guide

- **Date:** 2026-09-25
- **Template ref:** `fix/bootstrap-install-pointer`
- **Paths:** `bin/bootstrap`
- **Kind:** `replace`
- **Change:** When `aw` was missing, `bin/bootstrap` said to build it from the
  agentic-workspace repository, which is no longer how `aw` is installed. It now
  links to the install section of the guide.
- **Migration:**
  1. Copy this template's `bin/bootstrap` over yours.
- **Already applied when:** `grep -q 'install-the-tool' bin/bootstrap` finds a
  line.
- **Verify:** `PATH=/usr/bin:/bin bin/bootstrap` prints the guide's install link
  and exits 1; before the change it names the agentic-workspace repository
  instead.

### 6 — Ignore the files tools drop into a tracked directory

- **Date:** 2026-09-21
- **Template ref:** `chore/ignore-tool-droppings`
- **Paths:** `.gitignore`
- **Kind:** `adapt`
- **Change:** A `.DS_Store`, a swap file or a `.orig` from a conflicted merge
  landed in a tracked directory and was tracked. The hard-exclusions block now
  names that class. It lives here rather than in a personal global ignore file,
  which a cold clone on another machine does not carry.
- **Migration:**
  1. Beneath `*.env` in the hard-exclusions block, add `.DS_Store`, `._*`,
     `Thumbs.db`, `desktop.ini`, `*~`, `*.swp`, `.#*`, `*.orig` and `*.rej`,
     untracking with `git rm --cached` any your workspace already holds.
- **Already applied when:**
  `printf '%s\n' .DS_Store ._x Thumbs.db desktop.ini 'x~' x.swp '.#x' x.orig x.rej | sed 's:^:context/:' | git check-ignore --stdin | wc -l`
  prints 9. Fewer means a partial application.
- **Verify:** `touch context/.DS_Store context/tmp.orig`, then
  `git status --porcelain` lists neither; before the change it lists both.
  Delete them afterwards.

### 5 — Point an instance at the template replay procedure

- **Date:** 2026-09-20
- **Template ref:** `doc/replay-pointer`
- **Paths:** `AGENTS.md`
- **Kind:** `adapt`
- **Change:** A materialised workspace held no sign that this template records
  governed changes, or that a procedure exists for applying them. The contract
  and this changelog are deliberately not materialised, so an instance never
  told to look here had no way to find out.
- **Migration:**
  1. Add a section to your `AGENTS.md` saying the template named in
     `workspace.toml` holds the replay procedure in its `CONTRACT.md`, read from
     the template repository rather than your tree. This template's wording is
     the reference.
- **Already applied when:** `AGENTS.md` names the replay procedure.
- **Verify:** `grep -q 'Replaying governed changes' AGENTS.md` finds a line.

### 4 — Track template-only files

- **Date:** 2026-09-18
- **Template ref:** `chore/public-home`
- **Paths:** `.gitignore`, `bin/lint-artefacts`
- **Kind:** `adapt`
- **Change:** The template repository tracks its own licence and contributing
  files. `.seedignore` keeps them out of every workspace, so nothing here
  reaches you.
- **Migration:**
  1. Nothing.
- **Already applied when:** always.
- **Verify:** none.

### 3 — Carry paths one per line in `bin/lint-artefacts`

- **Date:** 2026-09-17
- **Template ref:** `fix/lint-path-splitting`
- **Paths:** `bin/lint-artefacts`
- **Kind:** `replace`
- **Change:** Every loop that iterated a list of paths did so with an unquoted
  `for`, so a tracked attachment saved under a title with spaces was split into
  words, and git printed a title with a non-ASCII character C-quoted, which no
  check recognised. The untracked-artefact warning listed fragments on every
  commit, and the ledger-start check counted one as a file beyond plan and spec,
  blocking the commit. Paths now travel one per line, unquoted.
- **Migration:**
  1. Copy this template's `bin/lint-artefacts` over yours and strip the
     `(decision NNN)` citations, substituting your own register's numbers or
     omitting them. If your copy has diverged, see the note below instead.
- **Already applied when:** `grep -q '^git_paths()' bin/lint-artefacts` finds a
  line.
- **Verify:** with a tracked `context/engagements/<x>/attachments/a b.md` and a
  tracked `ü.md` beside it, and no ledger in that engagement,
  `bin/lint-artefacts --all` prints no untracked warning and no ledger-start
  error; before the change it lists `b.md` and reports the engagement as
  started. An untracked `c d.md` beside the plan is reported once, as one path.
- **If your copy has diverged:** instances commonly edit `bin/lint-artefacts`.
  Preserve your own checks and take two things from this template regardless.
  Every `git ls-files` and `git diff --name-only` that lists paths runs with
  `core.quotePath` off, through the `git_paths` wrapper. No loop word-splits a
  path list: the per-file loop, the two topic loops, the ledger-start predicate,
  the closure-hygiene loop, the untracked candidates and the two trailing
  reports read one path per line, and the two accumulators join with newlines.

### 2 — A spin-off derives its own remits instead of inheriting the parent's

- **Date:** 2026-09-16
- **Template ref:** `fix/remit-inheritance`
- **Paths:** `context/artefacts.md`, `AGENTS.md`
- **Kind:** `adapt` for both
- **Change:** Entry 1 said a spin-off starts with the parent's remits and may
  add, never drop. A spin-off often exists because the parent's scope was wrong,
  and an undeserved tag corrupts the retrospective collection remits exist for.
  The floor is removed. Prose only.
- **Migration:**
  1. In `context/artefacts.md`, in the `When a thread leaves its engagement`
     blockquote, replace `starting with the parent's remits` with
     `deriving its own remits`.
  2. Replace the sentence after that blockquote, the one forbidding a spin-off
     from dropping the parent's remits, with the rule that a spin-off derives
     its own from its own scope, the parent's list being a starting point and
     not a constraint. Take this template's wording. Leave the provenance
     sentence ending the paragraph unchanged.
  3. In your workspace instructions, change the remits bullet's closing clause
     from the spin-off starting with the parent's remits to it deriving its own
     remits rather than inheriting the parent's.
  4. No backfill. Existing entries keep their remits; nothing is recomputed.
- **Already applied when:** `grep -q 'never drop from it' context/artefacts.md`
  finds nothing.
- **Verify:** `context/artefacts.md` and your workspace instructions both say a
  spin-off derives its own remits, and neither carries the never-drop
  constraint. `bin/lint-artefacts --all` exits 0, unchanged before and after —
  this entry touches no enforced rule.
- **If your copy has diverged:** instances commonly reword the remits section.
  Whatever your wording, the outcome that must hold is that dropping an
  inherited remit at spin-off time is ordinary and needs no justification
  against the parent.

### 1 — Require `remits` on every engagement register entry

- **Date:** 2026-09-14
- **Template ref:** `feat/engagement-remits`
- **Paths:** `context/artefacts.toml`, `bin/lint-artefacts`,
  `context/artefacts.md`, `AGENTS.md`
- **Kind:** `replace` for `bin/lint-artefacts`; `adapt` for
  `context/artefacts.toml`, `context/artefacts.md` and `AGENTS.md`
- **Change:** Engagements now declare `remits`, a multi-valued tag naming the
  standing areas of responsibility their work counts against. Spin-offs
  accumulate and nothing records that they belong to the same area, so
  collecting past work on one is a memory exercise. The key is required on every
  entry, open or closed: an explicit `[]` turns an omission into a decision.
  `bin/lint-artefacts --remits` lists the register keyed by remit.
- **Migration:**
  1. Copy this template's `bin/lint-artefacts` over yours and strip the
     `(decision NNN)` citations, substituting your own register's numbers or
     omitting them. If your copy has diverged, see the note below instead.
  2. Add the `remits = []` line to the engagement-register comment block in your
     `context/artefacts.toml`, matching this template's.
  3. Choose your vocabulary before touching a single entry, and record it in
     your decisions register: nothing in the model stores it and the lint cannot
     check membership against it. This template's `context/artefacts.md` carries
     the guidance on picking names; two to four is the expected size.
  4. Backfill every entry in your register, open and closed alike, in one
     commit. Read each engagement's ledger or plan before tagging it rather than
     inferring from the slug; an engagement genuinely under no standing area
     takes `remits = []`, which is a decision, not a skip. The array goes on one
     line, the same constraint `depends-on` already carries.
  5. Add the `Remits — what an engagement counts against` section to your
     `context/artefacts.md`, after `Routing — the subject owns the record`. The
     definition sentence and the thread-split rule are quoted verbatim in this
     template's copy; take them as they stand.
  6. Add the remits bullet to your workspace instructions, after the bullet on
     closing an engagement's episodic artefacts.
- **Already applied when:** `grep -q '^remits = ' context/artefacts.toml` finds
  a line and `bin/lint-artefacts --remits` exits 0 with a listing rather than a
  usage error. On a register with no engagements the first test fails and the
  second is the whole check.
- **Verify:** `bin/lint-artefacts --all` exits 0, and
  `bin/lint-artefacts --remits` lists every engagement in your register at least
  once — engagements with an empty list appear under the literal remit `-`, so
  the line count equals the entry count plus one per extra remit. Removing any
  one entry's `remits` key makes `--all` exit non-zero naming that entry.
- **If your copy has diverged:** instances commonly edit `bin/lint-artefacts`.
  Preserve your own checks and take four things from this template's version
  regardless: the `ER` line in the registry-flattening awk pass, the
  presence-and-shape check that follows the `depends-on` check, the `--remits`
  mode and its entry in the argument dispatch, and the first-appearance notice
  among the trailing stderr warnings. The notice must stay non-blocking — it
  must never touch `FAIL`.
