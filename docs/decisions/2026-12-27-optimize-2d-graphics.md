# Decision: a lane for render cost — the `optimize-2d-graphics` skill and its catalog (v0.28.0)

**Date:** 2026-12-27 · **Status:** run on two projects before release · **PR:** [#15](https://github.com/rob-rivera/agile-lifecycle/pull/15)

The record of a design conversation, kept so the next revisit starts from the conclusions
instead of re-deriving them.

## The scenario

A greenfield prototype — a 2D game in Godot, everything drawn in code — was made much cheaper to
draw over one session, before it was adopted: a per-pixel water shader replaced by a baked tile
(about ten times cheaper per full screen), a tray of 250 balls redrawn every frame moved to
redraw-on-change, 212 pins and 420 moss dots stamped from shared images, a bank of stones merged
into one mesh. Draw calls fell from 2,333 to 225. The work followed a pattern worth keeping —
measure by layer, explain the change and what it costs, predict the number, change one thing,
re-measure, compare the picture — and exposed four mistakes worth naming:

- The first ranking came from reading the code. Measuring by layer reordered it.
- A batching change showed "no change" in script time, the wrong meter for a draw-call cure.
- A look change (redrawn stones) was made in the middle of the cost work.
- Every benchmark script lived in a scratch folder, so the numbers adoption later wrote into the
  tech design cannot be re-run.

The plugin had no lane for this. `refactor-pass` starts from smells and sends anything
measurable to `fix-bug`; `fix-bug` wants a symptom or a breached bound.

The maintainer then asked for the same pass on an established lifecycle project: about a hundred
mechanics stories, a story in flight, graphics never examined, and a frame-rate law ratified but
unmeasured with a null `bench` lever.

## Options weighed

1. **A second catalog for `refactor-pass`.** The steps are close. Rejected: the driver is a
   measurement, not a smell; the net is a picture as well as tests; and Fowler himself separates
   the two by purpose (*Refactoring*, ch. 2).
2. **Send all cost work to `fix-bug`.** Rejected: with nothing breached there is no Red to fail.
3. **A new skill with its own id family** (`OPT-nnnn`, `docs/optimizations/`). Rejected for now:
   two hook edits, the ledger template, orient and the README, for a distinction the ledger
   does not need.
4. **A new skill sharing the `REF` family** — chosen.

## What was built

- `skills/optimize-2d-graphics/SKILL.md` — intake gate (*headroom, not breach*), state
  detection (contract → `REF-nnnn` pass; no contract → light), survey when no target is named,
  frame table by layer and cost kind, 🛑 select, net (baseline build, look references, behavior
  checks), transform (prediction pinned, one named move, re-measure, compare, commit,
  re-attribute), stop rule, 🛑 close.
- `references/2d-graphics-optimization.md` — the catalog. Cost-smell names are declared house
  names; cures carry canonical names.
- Routing lines in `refactor-pass` and `fix-bug`; the ledger template; the README.

## Arguments that settled it

- **The prediction is the Red.** A behavior-preserving pass has no failing test, but a number
  stated before the change and checked after is falsifiable in the same way.
- **Headroom versus breach** keeps `fix-bug`'s rule intact: a measurement that fails a ratified
  bound is still a bug. The third state — a bound ratified and never measured — proceeds, and
  the pass may not call the law held or broken from a device the law does not name.
- **Any point in development.** The skill is not a prototype cleanup. Under a contract it
  names in-flight work that touches the same drawing code and lets the human choose; debt
  entries and stories' reasoned cost claims enter as things to measure, not findings.
- **Any engine.** Nothing in the procedure names an engine feature. Where an engine has no
  counters or no way to skip a layer, building that is the first probe.
- **2D only, by name.** The catalog was earned on a 2D game. 3D entries would have come from
  the literature alone, so the skill declines 3D instead of running with nothing to cite.
- **Not seeded at bootstrap.** A project with no frame has nothing to measure; entries reach
  guardrails through the candidates gate once a pass has a number behind them.

## The first two runs

The maintainer ran the skill on two Godot 4 projects, both under the contract, on the day it was
written.

- **An established project, no target named.** The survey counted draw calls on six screens and
  the owner chose the header they share. Four moves; the worst screen went from 373 draw calls
  to 160, and each move landed on its predicted number (318 for 318, 248 for about 247, 160 for
  about 160; script time 0.24 → 0.10 ms against a predicted 0.15). Three findings were deferred
  as too small. The frame-rate law stayed unmeasured, because the rig was not a phone, and the
  `bench` lever was left alone.
- **A recently adopted prototype.** Two moves; drawing fell from 1.53 to 0.84 ms a frame. The
  first move measured 0.58 ms against a predicted 0.76. The pass explained the gap before going
  on: the cheaper build no longer kept the graphics chip busy, and under more load the figure
  settled at 0.76.

In both, the probes and the picture comparer were committed with the pass.

## Deferred, with the reopen condition

- **3D costs** — reopen when a 3D project earns the entries.
- **Own id family** — reopen if `REF` rows for two kinds of pass prove confusing in a ledger.
  One of the two projects above now carries both kinds in its ledger.
- **The contract-less path accepts un-marked code** (record at `docs/render-cost.md`). Reopen
  if that becomes a way around `bootstrap-legacy`. This path has not been run.
- **Other engines.** Both runs were Godot 4. The fallback for an engine with no counters has
  not been exercised.
- **Catalog entries the runs raised.** Two measurement smells were added in v0.28.1:
  *Undrawn Window* (an operating system may not draw a covered window, which stalled one probe
  until it forced its own frames; both runs met this) and *Idle Chip* (a lightly loaded graphics
  chip runs slower, so a cheaper build can read worse than it is). One cost smell is still a
  candidate: an extra compositing layer can cost a full-screen pass whatever it draws. Reopen
  when a second project measures it.
