# agile-lifecycle

A Claude Code plugin: an agile, TDD-disciplined development lifecycle for agent-driven projects.

This project was created with the belief that the literature is the ladder to the shoulders of
giants. LLM Assisted Development has afforded us an opportunity for self expression that hasn't
been witnessed since the internet as we know it unfolded in the 90s. I don't know how it all
shakes out in the end. Even the wisest cannot see all ends. What I do know is that if we're going
to use it, we should use it responsibly. This project provides a framework to systematically
build software that is not just working, it's good.

## Quickstart

```sh
/plugin marketplace add rob-rivera/agile-lifecycle
/plugin install agile-lifecycle@agile-lifecycle
```

Then, in any project: `agile-lifecycle:bootstrap-project` (fresh folder),
`agile-lifecycle:bootstrap-legacy` (existing codebase), or `agile-lifecycle:prototype` (a
runnable answer — on an empty folder, or as a tracer bullet against a fresh contract). The hooks require `jq` on PATH (they no-op silently without it).

> **Maturity: pre-1.0, evolving.** The contract changes as it's road-tested; installed copies
> update when the plugin version bumps, so upgrades are deliberate, never surprises — each bump
> has an entry in [`CHANGELOG.md`](CHANGELOG.md). MIT-licensed.
> Issues welcome — from inside a session, `agile-lifecycle:feedback` composes and files one for
> you. PRs by prior discussion, please — the suite's invariants are load-bearing.

## The lifecycle at a glance

```
                      ┌─────────────────────────────────────────────────┐
                      │                designed behavior                │
  change request    → │  write-stories → plan-cycles → implement-story  │
                      └─────────────────────────────────────────────────┘
                         ▲              ▲
  small change      → change-request ───┘ (too large / contradiction routes to write-stories)
  observed behavior → fix-bug ──────────┘ (working-as-designed routes to write-stories)
```

Greenfield and brownfield are both first-class: `bootstrap-project` establishes the contract in a
fresh project; `bootstrap-legacy` adopts it in an existing codebase (thin descriptive map, intent
interview, `observed`/`ratified` knowledge tags, honest lever baselines, safety-net Slice 0).
`bootstrap-project` routes brownfield folders to `bootstrap-legacy` automatically.

## Skills

The through-line: **skills are the procedure; the project supplies the specification.** Every
skill reads the project's authority docs live and never hardcodes their content.

### Adopting the contract

- **bootstrap-project** — bare folder → the project contract. Four checkpointed conversations:
  product (domain design doc), stack + **design sensibility** (3–5 curated persona options with a
  recommendation — generic architect available but discouraged), architecture under the chosen
  sensibility (tech design), then mechanical instantiation: story format from template, guardrails
  **seeded from the canonical smell catalog** in the stack's idiom, the `levers.json` manifest, and
  a slice plan whose Slice 0 is the **walking skeleton** (the app the customer can already open).
  Ends by handing off to write-stories; never scaffolds code. Invariants no sensibility can
  negotiate: story-driven production, test-driven development.
- **bootstrap-legacy** — adopt the contract in an existing codebase, under Feathers's sensibility:
  mechanical recon → **instruction reconciliation** (nested/vendored `CLAUDE.md` and `.claude/`
  trees are live steering, not evidence — conflicts with the contract surface at a checkpoint;
  one project, one instruction authority) → fan-out survey → **thin descriptive map** (lazy
  excavation; depth per story) → intent interview (excavated knowledge tagged **`observed`**,
  human decisions promote to **`ratified`** — only ratified rules trigger the contradiction gate)
  → honest lever baselines (recorded, never fixed) → safety-net Slice 0 (characterize only the
  first area of change). Merges into existing `CLAUDE.md`/settings; never overwrites.
- **prototype** (formerly `bootstrap-prototype`) — a runnable prototype: an answer in
  executable form, spike's sibling (the invariants govern *production*; a prototype isn't one,
  and its `PROTOTYPE.md` marker prints the price — no contract, no tests, no safety net).
  Detects the project's state and loads one of three forks. **Greenfield** (empty folder):
  bounded critical-question interview (everything else a named assumption in the marker's
  ledger), minimal `run` lever, re-entry checkpoint against feature creep, graduation gate —
  **keep it** → `bootstrap-legacy` excavates it (the marker is pre-written intent); **discard** →
  `bootstrap-project` with the knowledge. **Design-in-hand** (contract present, no code yet): the
  tracer bullet — the design is the spec, built on a `prototype/<slug>` branch under a
  `PROTO-nnnn` ledger row, every deviation from the design logged as the payload, a demo decision
  table pinned before building. **Graduation** (a kept tracer bullet): as-built map (`surveyor`
  fan-out), design reconciliation (design was wrong → Change Log; prototype was wrong → story;
  undecided → Open Question), honest lever baseline, legacy-safety patterns seeded, Slice 0
  re-baselined to a safety net; the merge to `main` is the gate. Never graduates silently, never
  fixes a defect during graduation.

### Building designed behavior

- **write-stories** — change request (slice, freeform prompt, or test-cycle feedback) →
  implementation-ready stories: INVEST reinterpreted for agents, sizing as a vector of countable
  signals, design-contradiction gate first, human checkpoints for precedence/breakdown/splits.
- **plan-cycles** — sized story → thin TDD cycle spine. Pins each cycle's Red (the failing test *is*
  the spec); Green stays the implementer's latitude; Refactor by reference into the guardrails doc.
  Planning reads and never runs: no test runs, no trial code; doubts become notes on the cycle.
- **implement-story** — the orchestrator: fresh sub-agent per behavioral cycle, sequential,
  mechanical independent validation, a git commit per validated cycle (durable resume), calibratable
  user checkpoints.
- **change-request** — the compressed lane for small behavioral changes: one invocation, one
  approval (the change card: summary, ACs, tightened sizing vector — **≤2 cycles, 0 new
  contracts, 0 unknowns** — plus inline cycle annotations), then canonical RGR with execution
  calibrated and the full §5 close gate. Ceremony compresses; sizing and discipline never do.
  A tripped signal, a design contradiction, a failed-retries cycle, or mid-flight scope
  discovery all route to write-stories with the intake work as the story's head start.
  Change-requests are standard `STORY-nnnn` rows — no new id family.

### Maintaining what exists

- **fix-bug** — report of unexpected behavior → reproduce → root-cause → verdict (genuine bug /
  working-as-designed / on-the-line). Genuine bugs get a failing-first regression test and a minimal
  fix, or a durable `BUG-nnnn` record when deferred. Resource/performance symptoms are bugs: the
  reproduction is a measurement, the Red a failing gate against a ratified bound.
- **refactor-pass** — entropy paydown for one named module/file, under Fowler's sensibility:
  assess against both smell catalogs → human selects findings → characterization net first →
  small named moves, levers green after each, per-move commits → `REF-nnnn` pass record with
  dispositions. Explicitly green-to-green (the suite's one deliberate exception to RGR). Symptoms
  route to fix-bug; contract/behavior changes route to write-stories.
- **optimize-2d-graphics** — render-cost paydown for one named 2D scene or screen, refactor-pass's
  sibling: measure the frame and attribute it by layer and by kind of cost (script, submission,
  geometry, fill, memory) → assess against the render-cost catalog → human selects findings,
  each explained with what it trades → baseline build, look references and behavior checks
  first → one named move at a time, its number predicted before and re-measured after, the
  picture compared, per-move commits. The picture and the rules hold; only the cost moves.
  Runs at any point in development: under a contract it is a `REF-nnnn` row and record beside
  whatever stories are in flight, with a survey first when nobody knows which screen to target;
  without a contract (a prototype included) it runs light. A ratified but unmeasured budget is
  measured, never judged from the wrong device. The probes stay in the repo, so every number in
  the record can be re-run. 2D only, on any engine, custom ones included; a 3D scene is declined
  because its costs are not catalogued. Breached budgets and reported stutter route to fix-bug;
  look or rule changes route to write-stories.
  A worked example, with the figures after every step, is on the wiki:
  [Optimizing 2D rendering](https://github.com/rob-rivera/agile-lifecycle/wiki/Optimizing-2D-rendering).

### Around the work

- **orient** — greet the user and summarize what's next, one screen: on a lifecycle project,
  from the ledger/slice plan/debt registry, leading with the next actionable item and the skill
  that advances it; on any other repo, from branch/commits/README. Read-only — points at the
  next move, never makes it. The user-facing counterpart of the SessionStart orientation hook.
- **spike** — deep, budgeted research into a decidable question (the heavy-exploration lane):
  🛑 frame (question + budget + modes) → delegated gathering (surveyor for code, `researcher` for
  the outside world, `implementer` for measured probes on a throwaway branch) → 🛑 evidence-cited
  synthesis with stated confidence → dated `SPIKE-nnnn` record, decision ratified into the docs,
  branch deleted. The iron rule: spike code never merges — knowledge survives, code dies.
- **feedback** — plugin feedback from inside any session: a bug in a skill/hook/template,
  friction in the procedure, or an idea, routed to this repo's GitHub issues (`gh issue create`,
  with a copy-paste fallback when `gh` isn't available). One 🛑 checkpoint shows the exact issue
  before anything leaves the machine; project content never rides along unconsented. Project
  bugs route to `fix-bug` — this lane is for the machinery itself.

## The project contract

An adopting project provides these (defaults shown; a project may rename them — its CLAUDE.md
should say so):

| Role | Default path | Required by |
| --- | --- | --- |
| **Story format & sizing spec** — incl. §8 craft anchors (books cited at drafting moments — never role personas; the doc wins on conflict) | `docs/story-format.md` | all build/fix skills (§-references must hold — seed from `templates/story-format.md`) |
| **Guardrails catalog** — two-sided: smells to move away from + patterns to move toward, with *Candidates* inbox + canonical-TDD rules; patterns are refactoring destinations named canonically from the literature, never design starting points; one fixed entry, *Comments*, ships in every catalog (the comment standard — two jobs, terse, kept in sync with the code it describes) and is pointed at from CLAUDE.md and the implementer agents | `docs/guardrails.md` | plan-cycles, implement-story, fix-bug, refactor-pass (seeded by bootstrap from `references/code-smells.md` + thinly from `references/patterns.md`) |
| **Tech design** — architecture boundaries + test-layers section | `docs/tech-design.md` | all |
| **Domain design doc** — settled product/system rules | `docs/design.md` | write-stories, fix-bug |
| **Roadmap / slice plan** | `docs/slice-plan.md` | write-stories (optional origin) |
| **Lever manifest** — one truth for agents, humans, and host-app runner UIs. Canonical shape: `{"<name>": {"command": string\|null, "what": string}}` (bare-string shorthand allowed; `null` = documented gap). `test`/`lint`/`run` are the standard levers; a long-running `run` pairs with an explicit `stop` (how to kill what `run` started — never implicit process knowledge), and projects with ratified resource budgets add `bench` (the budget gates — see the §5 budgeted-surfaces clause); projects may add more (seed from `templates/levers.json`). **`scripts/lever`** is the lever runner seeded beside it (from `templates/scripts/lever`): foreground, own process group, stdin closed, a watchdog on output growth and CPU, one verdict line — `PASS`/`FAIL`/`HANG`/`CAP` — with per-lever `stall`/`cap` knobs in the manifest | `levers.json`, `scripts/lever` | implement-story, fix-bug (raw toolchain gates until defined); the lever guard + verdict gate hooks |
| **Model policy** — sub-agent model per role (seeded from `templates/agents/`; the `model:` line is the project's choice); orchestrator model is the session's, recommended in CLAUDE.md | `.claude/agents/implementer.md`, `implementer-heavy.md`, `diagnostician.md`, `researcher.md` | implement-story, fix-bug, spike (fallback when absent: general-purpose sub-agent, `inherit`) |
| **Work ledger** — one row per STORY/BUG/REF/SPIKE/PROTO; statuses owned by the skills that change them — "what's outstanding?" lives here, the slice plan stays intention | `docs/ledger.md` | all build/fix/refactor skills |
| **Debt registry** — observed-but-unfixed structural debt, `DEBT-nnnn`; fed by implementer reports at the affirmative close gate, consumed by refactor-pass at intake, promoted to stories only by human decision | `docs/debt.md` | implement-story, fix-bug, refactor-pass |
| **Artifacts** | `docs/stories/STORY-nnnn-*.md`, `docs/bugs/BUG-nnnn-*.md`, `docs/refactors/REF-nnnn-*.md`, `docs/spikes/SPIKE-nnnn-*.md`, `docs/prototypes/PROTO-nnnn-*.md` (the tracer-bullet record; greenfield prototypes keep the root `PROTOTYPE.md` marker instead) | written by the skills |
| **Contract version stamp** — one line: the plugin version the contract was instantiated/last reviewed against; written by the bootstraps and every upgrade review — the SessionStart hook compares it to the loaded plugin and announces drift | `docs/.contract-version` | SessionStart hook (advisory only) |

The plugin also ships three agents of its own (plugin machinery, deliberately cheaper than the
session model; projects may override by name): **`surveyor`** (haiku) — bootstrap-legacy's
fan-out reader; **`builder`** (sonnet) — `prototype`'s may-delegate lane, building the marked
prototype from the critical answers and the assumptions ledger (throwaway by contract, so no
project model policy governs it); and **`upgrader`** (sonnet) — the contract mechanic that
diffs a project against the current contract and instantiates approved pieces on the
resume/upgrade path. Its diff report separates **missing** pieces (instantiated from templates),
**drift** (present artifacts lacking current schema elements — additive patches; substantive
divergence is surfaced side by side for the human), **offers** (optional features the project
predates — UI-craft preload, resource budgets, complexity smells — never listed as missing, and
suppressed by any recorded answer including a decline), **instruction conflicts** (nested or
vendored `CLAUDE.md` / `.claude/` trees contradicting the root), and, for prior-iteration
projects, the **migration report** (skill shadowing, role-equivalent renames — every
retirement/rename/patch a human decision; local-skills-or-plugin, never both). One drift check
runs in every project: **comment-standard coverage** — every project-owned surface that steers a
writer of code (guardrails, implementer agents, root `CLAUDE.md`, nested project-owned
instruction files) is reported covered or patched, so the standard cannot be half-adopted.
The check patches the steering, not the code: comments written before the standard are not
swept, and the report says so — a `refactor-pass` over the affected area is the cleanup lane.

`bootstrap-project` creates all of the above in a greenfield project. Plugin references
(`references/code-smells.md`, `references/patterns.md`, `references/sensibilities.md`,
`references/2d-graphics-optimization.md`) are plugin knowledge, not project artifacts — the ladder
to the giants' shoulders (Fowler/Beck, Meszaros, GoF/Kerievsky, the sensibility roster's corpus
anchors, and for 2D render cost Akenine-Möller et al. and Nystrom). The render-cost catalog is the
one reference bootstrap never seeds: `optimize-2d-graphics` reads it, and its entries reach a
project's guardrails only through the candidates gate, once a pass has earned them with a
number.

**Resource budgets are first-class.** A system's production numbers — memory ceilings, latency
bounds, throughput floors — are ratified as resource `LAW-*`s, enforced by the `bench` lever
(budget gates run against production-shaped fixtures), and bound into the definition of done:
story-format §5's budgeted-surfaces gate requires any story touching a governed surface to run
`bench` green. Both bootstraps ask the budgets question at lever instantiation — a decline is
recorded, and the upgrade path respects the recorded answer either way. The smell catalog
splits the adjacent territory deliberately: *Complexity smells* (accidental quadratics,
expensive calls in loops, dev-shaped data) are **universal** — seeded in every project
regardless of the budgets answer, because a single-player game's frame loop cares as much as a
server — while *Resource-budget smells* (dev-shaped environments, unwitnessed budgets) ship
only with the budget machinery.

Conventions carried across projects:

- **Ids.** Work items are `STORY-nnnn` / `BUG-nnnn` / `REF-nnnn` / `SPIKE-nnnn`; a story's
  acceptance criteria are `AC-*`. **`LAW-*` ids name design laws** — rules the human has
  **ratified** as settled, held in the design docs' registries (`docs/design.md`,
  `docs/tech-design.md`) under stable ids so everything else can cite them. Excavated brownfield
  knowledge starts as `observed`; only a human decision promotes it to a law. The ids make the
  discipline traceable end to end: acceptance criteria cite the laws they uphold, tests cite
  their `AC-*`/`LAW-*` ids, so every settled rule points at the tests guarding it. Enforcement
  is the **design-contradiction gate**: a change that conflicts with a law is never implemented
  in place — it stops and routes to a human decision, because amending a law is a ratification,
  not an edit.
- **Branch discipline.** Per-cycle commits on story/fix branches — never `main`.
- **Levers run through the runner.** `scripts/lever <name>` is how any agent runs a verdict
  lever; a report's green is its `VERDICT=PASS` lines. `HANG` (stopped working — the state dump
  says on what) and `CAP` (still working at the ceiling) are different findings, and neither is
  a failed cycle: a lever that won't finish routes to the orchestrator as a `levers.json` fix,
  never into retries.
- **Already-green tests are proven, not waved through.** When a pinned test passes before any
  change, the implementer breaks the production code, captures the failure, and restores it; the
  orchestrator repeats the break itself. A test no break can fail is mis-specified.
- **Disposable plans.** The cycle breakdown is burned at story close; durable knowledge lives in
  the docs and the ledger, not in plans.
- **The comment standard.** A comment says how to use a function (inputs, outputs, effects) or
  explains what is not evident from the code — terse, repeating nothing the code says. Provenance
  (story, AC, bug ids; the witnessed red; Act/Assert ritual) lives in the cycle report, the
  commit, and the ledger, never in source. Changing code a comment describes means rewriting the
  comment to the same standard — never a changelog. A fixed catalog entry, pointed at from
  `CLAUDE.md` and both implementer agents, so it reaches every cycle whether or not a planner
  seeds it. Adopting it changes what gets written from now on; existing comments are cleaned up
  by a `refactor-pass`, never by the upgrade.
- **The affirmative candidates gate.** "candidates: none" is a required statement, not a
  default — silence never passes for review.

## Hooks (ship with the plugin)

Prose asks; hooks enforce. Seven ship out of the box, all **fail-open** (any script surprise →
exit 0; requires `jq`, silently inactive without it). Four are **lifecycle-guarded** (silent
no-op in any project without `docs/story-format.md`); the two lever hooks key on `levers.json`
instead; the sweep guard deliberately is guarded by nothing — safety travels with the plugin,
not with the contract:

- **Stop — the ledger reconciliation gate.** A turn cannot end while the books don't balance:
  STORY/BUG/REF files without ledger rows, or rows without files, block the stop once with a
  fix list. Presence checks only — status semantics stay in the skills.
- **SessionStart — orientation.** Injects branch, outstanding ledger rows, and open debt count,
  so no session starts cold — plus **contract-drift detection**: when the project's
  `docs/.contract-version` stamp is older than the loaded plugin (or absent), one advisory line
  points at `bootstrap-project`'s upgrade review. Advisory only; equal-or-newer stays silent.
- **PostToolUse — instant nudge.** Writing a work-item file with no ledger row injects the
  reminder immediately; the Stop gate is the backstop.
- **PreToolUse — the branch invariant.** `git commit` on main surfaces a confirmation (ask, not
  deny — deliberate main commits exist).
- **PreToolUse — the sweep guard.** Recursive filesystem walks from a global root (`find /`,
  `du ~`, `rg` over `/Users`, a Read/Glob/Grep rooted at home or `/Volumes`) are denied with a
  message naming the scoped alternative. Born of a real incident: one `find / -iname` for a file
  sitting in `~/.cargo/registry` swept the whole disk, and the OS billed every privacy prompt to
  the app embedding the session. Surgical on purpose — specific absolute paths, `git -C`, and
  scoped searches all pass untouched.
- **PreToolUse — the lever guard.** In a project with `levers.json`, the bare full-suite
  `test`/`lint`/`bench` command is denied and pointed at `scripts/lever <name>` (scoped runs —
  one test, one file — pass: a witnessed red needs them), and a runner call whose Bash timeout
  is below the lever's cap is denied with the number to pass. Born of a real incident: an
  implementer whose suite outran the tool timeout learned to background it, and reported green
  before the run had finished.
- **SubagentStop — the lever verdict gate.** An `implementer`/`implementer-heavy` cannot return
  while claiming green unless its own transcript holds a `LEVER <name> VERDICT=PASS` **tool
  result** for every required lever, latest verdict winning — prose is not consulted when the
  transcript is available. An honest non-green `outcome:` (`failed`, `blocked`, `lever-hang`,
  `mis-specified`) passes, and the orchestrator routes it. What the gate refuses is the third
  thing: a green claim the harness's own record doesn't back.

Not hooked, deliberately: the candidates/debt affirmations — verifying an affirmation is
judgment, not pattern-matching, and stays skill discipline.

Design decisions with a history worth not re-litigating live in `docs/decisions/` — one record
per decision: the incident, every option weighed with the argument that won or lost, what
shipped, what was deferred with the design sketched, known gaps, and what would reopen it.

## Install

**Via marketplace** (recommended) — this repo is its own marketplace
(`.claude-plugin/marketplace.json` lists itself). With access to the GitHub repo:

```sh
/plugin marketplace add rob-rivera/agile-lifecycle
/plugin install agile-lifecycle@agile-lifecycle
```

Skills are then invocable as `agile-lifecycle:write-stories`, etc. Updates ship by version bump —
installed copies update when `plugin.json`'s `version` changes, and every bump gets a
`CHANGELOG.md` entry (what changed, why, the PR). Requires `jq` on PATH for the
hooks (they no-op silently without it); hook scripts assume a POSIX shell with `bash` available.

**Per-session (no install)** — point any session at a checkout or zip:

```sh
claude --plugin-dir /path/to/agile-lifecycle
```

**Team auto-registration** — a project repo can check this into `.claude/settings.json` so
collaborators who trust the folder get the marketplace registered automatically:

```json
{
  "extraKnownMarketplaces": {
    "agile-lifecycle": {
      "source": { "source": "github", "repo": "rob-rivera/agile-lifecycle" }
    }
  },
  "enabledPlugins": { "agile-lifecycle@agile-lifecycle": true }
}
```

**Embedded** — an app wrapping the Claude Code CLI can bundle this repo and pass `--plugin-dir` at
spawn, shipping the lifecycle with the app (no user installation).

A project-level skill with the same name overrides the plugin's version — that is the intended
per-project customization mechanism.

## Releasing and contributing

`main` is protected: every change lands by pull request. Two workflows run on the repo:

- **pr-checks** — the JSON manifests parse, `shellcheck -S warning` over `hooks/*.sh`, and a
  version-bump reminder when plugin content changes without a bump (a warning, never a failure).
- **release-tag** — on merge to `main`, tags `v<version>` from `plugin.json` if that tag doesn't
  exist. Tags are a consequence of the version field; an unchanged version is a no-op.

A release is therefore a PR that bumps `plugin.json`'s `version`, adds the matching
[`CHANGELOG.md`](CHANGELOG.md) entry (what changed, why, the PR), and — for a design-level change
— a record in `docs/decisions/`. Issues come through the repo's forms (bug report,
friction-or-idea) or from inside a session via `agile-lifecycle:feedback`, which fills the same
fields. PRs by prior discussion, please — the suite's invariants are load-bearing.

## Origin

Extracted from an earlier private project where the suite was developed and road-tested; the
project-specific variants there (language-specific guardrails references, toolchain levers) are
instances of this contract. It now governs several projects, including the desktop app that
bundles it.

## License

MIT — see [LICENSE](LICENSE).
