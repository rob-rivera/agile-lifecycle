---
name: optimize-2d-graphics
description: >-
  A deliberate, bounded render-cost pass over one 2D scene or screen (2D only — 3D rendering is
  declined; its costs are not catalogued): measure the frame and attribute its cost by layer and
  by kind, assess against the render-cost catalog, human-selected
  findings, look-and-behavior net first, then one named move at a time — its number predicted
  before, re-measured after, the picture compared, a commit per move. The picture and the rules
  hold; only the cost moves. Runs at any point in development: on a lifecycle project of any age
  (a REF-nnnn pass beside whatever stories are in flight), or light on a project with no contract,
  a prototype included. Breached budgets and reported stutter route to fix-bug; look or rule
  changes route to write-stories. Use when a maintainer wants a frame cheaper to draw, or wants to
  know where the frame goes, with no defect driving it — graphics that have had no attention yet,
  or a prototype that drew everything the fastest-to-write way.
---

# Optimize 2D Graphics

Make **one named 2D scene or screen** cheaper to draw — measured, one catalog move at a time, with
the picture held still. **Process anchor: *Real-Time Rendering* ch. 18** — locate the
bottleneck, cure that stage, measure again. The catalog is the plugin's
`references/2d-graphics-optimization.md` — **2D only**, on any engine, a custom one included.

**The same exception.** This is `refactor-pass`'s green-to-green exception to RGR, extended from
structure to cost: the pass preserves behavior, so it has no behavioral Red. Its discipline
substitutes and is not negotiable:

- **A number first.** Nothing is proposed without a measurement that puts the cost in a place
  and names its kind.
- **The prediction is the Red.** Each move's target number is stated before the change and
  checked after. A miss is explained or reverted.
- **Net first.** The picture and the behavior are pinned before anything moves.
- **One hat.** Cheaper, or different — never both in one move. A better-looking stone is not an
  optimization.

## Intake — verdict and routing (the gate)

A request lands here only if it is **headroom, not breach** — whether the frame has never been
measured or was tuned last month:

- **A ratified budget is breached, or someone reports the app misbehaving** (stutter, a hitch,
  a frozen frame) → **route to `fix-bug`** — the measurement is the reproduction and the gate
  is a real Red. The catalog still names the cure.
- **A budget is ratified but nothing has witnessed it** (the law reads *unmeasured*, the `bench`
  lever is a documented gap) → proceed. The pass measures; it never calls a law held or broken
  from a rig the law does not name (the catalog's *Desk Verdict*). A breach witnessed on a rig
  the law *does* name ends the pass at step 1 — 🛑 it is a bug now, and the frame table and
  findings go to `fix-bug` as its reproduction and head start.
- **A different look or different rules wanted** → `write-stories` (contract), or the
  project's own loop where there is none.
- **A 3D scene** → decline, and say why: lighting, shadows, materials and post-effects are not in
  the catalog, so the findings would have nothing to cite. A 2D layer over a 3D scene (a HUD, a
  menu) is in scope on its own.
- **Cost outside drawing** (simulation, physics rate, game rules, loading) → not this catalog.
  Measure it here if asked, then route: those cures change behavior.
- **"Nothing is wrong; I want the frame cheaper"** or **"where does the frame go?"** → proceed.
- Blurry middle → present both readings with a recommendation; **the user classifies.**

## Procedure

### 0 — Detect state & scope

| State | How the pass runs |
| --- | --- |
| Contract (`docs/story-format.md` exists) | A **`REF-nnnn` id** and its `docs/ledger.md` row (*in progress*); an `optimize/<slug>` branch off `main`; levers after every move; the record at `docs/refactors/REF-nnnn-<slug>.md` |
| No contract | **Light**: no id, no ledger. The record is a `## Render cost` section in the root `PROTOTYPE.md` when there is one, otherwise `docs/render-cost.md`; the checks are the `run` lever plus whatever the project can exercise. On a marked prototype 🛑 **say the price first** — if it is discarded this work dies with it and only the numbers survive — and proceed on the human's word |

**Other work may be in flight.** Under a contract, read the ledger and name any story or pass
*in progress* whose branch touches the target's drawing code. The human chooses: wait for it,
or pass now from `main` and let it rebase. The pass never edits another item's branch.

The pass targets **one scene, screen or view** — never the whole app. **No target named**
(the graphics have had no attention; nobody knows where the frame goes) → **survey first**: one
coarse frame table per screen at its worst state, measurement only, and the human names the
target from it. The id is assigned once the target is named; the survey opens the record.

Pin the **rig** and write it into the record: machine, resolution, build mode, vsync and
frame-cap state, and the scene state measured (the worst the design allows — the catalog's
*Easy Frame*). Load the target's drawing code and the catalog; under a contract, also
`docs/guardrails.md`, the target area's `docs/debt.md` entries, and earlier pass records for
this target — nothing more. Debt entries, seeded cost smells and stories' reasoned cost claims
are **things to measure first, not findings**; an earlier pass's numbers are history, not a
baseline.

### 1 — Measure and attribute
Write the **probes** first: small scripts that launch the target and print numbers. Keep them
in the repo — probes are keepers, and in a budgeted project they are the `bench` lever's raw
material. Produce the **frame table**: each cost kind that applies to this renderer, split by
layer — switch each layer off and take the difference. The catalog's five (script, submission,
geometry, fill, memory) are the kinds for anything that submits to a graphics chip; a renderer
that pays in other currencies (a browser's style, layout, paint and composite; a CPU
rasterizer) gets its own kinds named in the table first. **Where the engine has no counter, or
no way to skip a layer, building that is the first probe** — a count where draws are submitted,
a switch per layer, or an external frame-capture tool. In a custom engine the submission code
is the documentation: read it before predicting what batches. Check
every number against the catalog's **measurement smells** before trusting it. What this rig
cannot measure is listed as **unmeasured**, with the reason — never ranked as if it were.

Then compare against the catalog and produce the findings report: **smell → `file:line` or
layer → cost kind and measured share → proposed move, named canonically → predicted number →
what it trades → look impact** (*identical* / *within a stated tolerance* / *changes*). Rank by
measured share per risk. Suspicions from reading the code decide what to measure; they are not
findings. Findings matching no catalog entry are **candidates** — record them whatever gets
selected.

### 2 — 🛑 Select
Present the frame table and the findings. For each finding say **what would change and why**
in plain words: which cost it attacks, why this move, what is given up — and, where the look is
not final, which moves the next art change would undo. **The human selects
which findings to act on, and in what order.** A move whose look impact is *changes* needs that
accepted here, by name. Recommend freely; never execute an unselected finding. Deferred
findings survive in the record.

### 3 — Net
- **Baseline build** — a runnable copy of the commit before the first move, kept beside the
  working tree, so every before/after pair comes from one probe, one session, both builds.
- **Look** — reference captures from the baseline at the sizes people actually see, with seed
  and clock fixed. Still content is compared per region (worst and mean channel difference);
  moving content gets a side-by-side for the human. Say what the comparison covers.
- **Behavior** — under a contract, the levers, `bench` included where it is real; where a selected move touches logic no test
  pins, characterization tests first (`refactor-pass` step 3, same rules). Without a contract,
  the `run` lever and whatever scripted checks exist — and a plain statement of what nothing
  pins.

### 4 — Transform
For each selected finding, in order:

1. **Pin the prediction** — the cost, the probe, the number.
2. Apply **one named move** (cite the catalog entry).
3. Run the behavior checks.
4. **Re-measure** with the same probe on both builds.
5. Compare the look against what step 2 agreed.
6. Commit — the message cites the id (if any), the smell, the move, and before → after.
7. **Re-attribute.** The bottleneck moves; re-rank what remains from fresh numbers.

A missed prediction is explained with a measurement (*Wrong Meter*? another stage bound?) or
the move is reverted. A look outside tolerance is reverted, or 🛑 shown to the human beside the
baseline — "identical to before" is the pass's test; "looks good" is theirs.

**Execution tier is calibrated** (the suite's delegation pattern): moves default to **inline**.
Under a contract, delegate a move with real context load to the project's `implementer`,
seeded with the finding, the named move and the prediction. The orchestrator runs the probes
and the checks itself either way.

**Hard boundaries (stop, don't bend):**
- The pass **never changes rules, physics, timing or input.** A cure that needs to → route it
  and record the finding.
- The pass **never changes the look on purpose.** A request mid-pass to improve the picture
  ends the current move cleanly and routes — a story, or the contract-less project's own loop.
- The pass **never spends a resource silently.** A move that adds texture memory or fixes a
  resolution says so, with the number.

**Stop rule.** When the next finding's measured share is small against the frame, or the
largest cost is no longer drawing, stop and say so. What remains is deferred, not owed.

### 5 — 🛑 Close
- Checks green; probes and look references kept.
- Write the **record**: the rig; the frame table before and after; per move — smell, move,
  predicted, measured, look result; dispositions (**done / deferred / declined / routed**); the
  **unmeasured** list, target device first.
- **Under a contract** — the candidates gate: entries this pass earned go into `guardrails.md`
  in the engine's idiom (tells to §3, cures to §2 under their canonical names), or affirm
  "candidates: none." Update `docs/debt.md`. **Budgets**: the record says what was measured
  against each declared budget and on which rig; a law's own status changes only by the human's
  hand. Where `bench` is a documented gap, offer the probes to whatever makes it real — never
  wire the lever silently. Where the Direction note says `Resource budgets: none declared`,
  offer the budgets question once; the pass never ratifies a number itself. Present the record;
  on approval, merge the branch and mark the ledger row *closed*.
- **Without a contract** — the `## Render cost` section (or `docs/render-cost.md`) is the
  record. At adoption it is the highest-trust source for the tech design's measured baseline.

## Guardrails — what this skill never does

- **Never optimizes on suspicion** — a finding has a measurement behind it, or it is a thing to
  measure.
- **Never reports a number it has not checked against the measurement smells**, and never
  presents the development machine's verdict as the target device's.
- **Never moves without a net** — baseline build, look references and behavior checks first.
- **Never wears both hats** — look and rule changes, however small, are routed.
- **Never chases a breach** — failing budgets and reported defects are `fix-bug`'s.
- **Never exceeds the named target** — one scene or screen per pass; adjacent temptations
  become deferred findings.
- **Never auto-executes findings** — the human selects, after hearing what changes and why.
- **Never keeps going past the stop rule** — diminishing returns are reported, not mined.
- **Never throws the probes away.**
