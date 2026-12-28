# The 2D Render-Cost Catalog — canonical, engine-neutral

The ladder for making a 2D frame cheaper without changing what it shows. Sources:

- **Locating the bottleneck** — Akenine-Möller, Haines, Hoffman et al., *Real-Time Rendering*
  (4th ed., 2018), ch. 18 "Pipeline Optimization" and ch. 19 "Acceleration Algorithms".
- **The named cures** — Robert Nystrom, *Game Programming Patterns* (2014): Flyweight, Dirty
  Flag, Spatial Partition; Jason Gregory, *Game Engine Architecture* (3rd ed., 2018).
- **Measure first** — Donald Knuth, "Structured Programming with go to Statements" (1974);
  Martin Fowler, *Refactoring* (2nd ed., 2018), ch. 2 "Refactoring and Performance".

**Scope: 2D.** Sprites, shapes, canvases, UI — on any engine, a custom one included. The 3D
costs (lighting, shadows, materials, post-effects) are not catalogued; the sources are 3D texts
cited for the method and the cures that carry over.

This file is **plugin knowledge, not a project artifact**. `optimize-2d-graphics` reads it at
assessment. Nothing here is seeded at bootstrap — a project with no frame has nothing to
measure. Entries reach a project's `docs/guardrails.md` the way pattern entries do: through the
candidates gate, expressed in the engine's idiom, once a pass has earned them with a number.

## The iron rule — a number first

**An optimization begins at a measurement that names a place and a kind of cost, and ends at
the same measurement taken again.** Reading the code produces suspicions; suspicions choose what
to measure, never what to change (Knuth's 97%: most code is not where the time goes, and
intuition about which part is tends to be wrong). A change with no before-number is a rewrite;
a result with no after-number is a hope.

Fowler separates this work from refactoring by purpose: both hold behavior still, but a
refactor buys clarity and an optimization buys speed, often at clarity's expense. Here
"behavior" includes the picture.

## The costs — where a frame's time goes

A frame is paid for in several currencies, and only the scarcest one limits it (*Real-Time
Rendering*: the pipeline runs at the speed of its slowest stage). A cure for one does nothing
for another, and after each cure the bottleneck moves — measure again before choosing the next.
These five are the currencies of anything that submits to a graphics chip. A renderer that pays
otherwise — a browser's style, layout, paint and composite; a CPU rasterizer, which has no
submission cost — names its own, and the rest of the catalog's method still holds.

| Cost | What is being paid | The probe that isolates it |
| --- | --- | --- |
| **Script** (application stage) | The project's own per-frame code: updating, building what to draw | Time frames with no renderer attached; a profiler's self-time |
| **Submission** | Instructions sent to the graphics chip — draw calls and the state changes between them | A draw-call counter — the engine's, or one added where draws are submitted; hide one layer at a time and take the difference |
| **Geometry** | Vertices transformed, primitives assembled | A primitive counter, likewise; halve one shape's tessellation |
| **Fill** (pixel stage) | Work per pixel × pixels covered × layers stacked on them | Shrink the render resolution — a frame that gets cheaper is fill-bound; or stack N copies of one layer at target resolution until its cost clears the noise |
| **Memory** | Textures and render targets held (width × height × 4 bytes, a third more with mipmaps) | A texture-memory monitor where there is one; otherwise arithmetic |

Costs outside drawing — simulation, physics rate, game rules, loading — are not in this
catalog. They measure the same way, but their cures change behavior.

## Cost smells

**House names, declared.** The literature names costs and cures, not tells; the tells are named
here so findings can cite them, and each cure carries its canonical name (next section).
Several are the *Complexity smells* of `code-smells.md` seen through a renderer — *Shape per
Item* is *Expensive Call in a Loop* where the call is a draw.

| Smell | The tell | Bills | Typical cure |
| --- | --- | --- | --- |
| Redrawn Unchanged | Draw-building code runs every frame for content that changes only on events (a counter, a tray, a backdrop) | Script, Submission | Redraw on change |
| Shared Invalidation | Slow-changing and fast-changing content in one redraw unit (layer, canvas, surface), so the fast one rebuilds the slow one | Script | Layer per rate of change |
| Shape per Item | Many copies of one thing, each issued as its own primitives; draw calls scale with the count | Submission, Geometry | Shared-image stamp; instancing for meshes |
| Unmerged Statics | Many *different* shapes that never move, one call each | Submission | Static batching |
| Stacked Primitives | One object built from dozens of overlapping primitives (a body made of circles) | Submission, Geometry, Fill | One textured mesh; deform the mesh, not the pile |
| Tessellated Roundness | The primitive count is dominated by curves approximated in triangles, for items small on screen | Geometry | Shared-image stamp — the roundness lives in the image |
| Computed per Pixel | Loops, trigonometry or noise in a pixel shader, over a large share of the screen, for a pattern that depends on nothing live | Fill | Bake |
| Overdraw | Opaque content painted and then covered; large translucent layers stacked | Fill | Draw order; cull the hidden; shrink the translucent area |
| Offscreen Work | Items outside the view still updated, built and submitted | Script, Submission, Geometry | Cull |
| CPU Doing the GPU's Work | Per-vertex deformation computed in script every frame | Script | Shader-side deformation — pays only at count |
| Unfiltered Minification | Textures drawn far below native size with no mipmaps; shimmer in motion | Fill | Mipmaps; right-size the asset |

## The moves — and what each one trades

**No move is free.** Each buys one cost with another, with flexibility, or with the look
itself. The trade is stated when the move is proposed, not discovered after it lands.

| Move | Canonical name (source) | Buys | Trades away |
| --- | --- | --- | --- |
| Redraw on change | Dirty Flag (Nystrom) | Script, Submission | A missed invalidation shows stale content |
| Layer per rate of change | *house name — no canonical one found* | Script | More layers to keep in order |
| Shared-image stamp | Flyweight (GoF; Nystrom); sprite batching; texture atlas | Submission, Geometry | Fixed resolution — soft when enlarged; texture memory; needs mipmaps and clean transparent edges |
| Instancing | GPU instancing (*RTR* ch. 18) | Submission | Variation limited to per-instance data |
| Static batching | Geometry merging (*RTR* ch. 18) | Submission | Pieces cannot move without a rebuild; translucent overlaps depend on the order the triangles were added |
| Bake | Precomputation; lookup texture | Fill | The look can change (motion, a visible tile repeat); fixed resolution; anything keyed to shader time must survive the clock wrapping |
| Render-to-texture cache | Impostor / cached layer | Submission, Geometry | A full-screen image costs width × height × 4 bytes and is rebuilt per screen size — often a worse deal than batching |
| Cull | View culling (*RTR* ch. 19); Spatial Partition (Nystrom) | Every cost, for hidden items | Bookkeeping; pop-in at the edges |
| Resolution scale | Dynamic resolution | Fill | A softer image |
| Shader-side deformation | Vertex-shader skinning | Script | Harder to work on; a fixed cost that pays only at count |

**Structural moves outlive the art; asset moves don't.** Redraw on change, layer per rate of
change and culling survive a change of look. A bake or a stamp copies the art it replaces, and
is redone when that art is. Where the look is not final, lead with the structural ones.

**Detail is not always expensive.** Colour stored per vertex shades a merged mesh at no extra
submission cost; a crisp edge is two rings of vertices almost touching. Ask which currency a
detail spends before cutting it.

## Measurement smells

The measurement is this catalog's test, and it has smells of its own. Each one produces a
number that looks like evidence and isn't.

| Smell | The tell | Cure |
| --- | --- | --- |
| Capped Clock | Frame time equals the display interval (16.7 ms) whatever changes | Disable vsync and frame caps, or time the stage, not the frame |
| Unfinished Frame | The graphics timer reads zero, or the CPU timer stops before the chip has drawn | Force completion inside the timed region (read the frame back); take the best of N |
| Blind Counter | Render counters read zero because no renderer is attached (headless) | Script time headless; submission, geometry and fill with a real window |
| Signal Below Noise | Two versions differ by less than run-to-run variance | Multiply the load — 20 copies of the layer, 140 items instead of 7 — until they don't |
| Wrong Meter | A move judged by a cost it was not aimed at — script time for a submission cure reads "no change" | Name the cost before the move; predict *that* number |
| Moved Baseline | Before and after come from different runs, scenes, seeds, resolutions or machines | Keep a runnable build of the baseline; same probe, same session, both builds |
| Easy Frame | The scene is measured at rest when the cost peaks elsewhere (a full tray at game start) | Measure the worst state the design allows, and say which state it was |
| Desk Verdict | A conclusion about the target device drawn from the development machine | Ratios travel, milliseconds don't; name the machine, and call the target *unmeasured* until it is |
| Partial Look Check | "No visible change" claimed from a few regions at one size | Compare at the sizes people actually see; say what was compared; diff still content only |
| Undrawn Window | The probe stalls, or its frame count stops, when its window is covered or minimized: the operating system has stopped drawing it | Have the probe force its own frames (draw off screen, or draw on demand); a number must not depend on the window being in view |
| Idle Chip | A cheaper build reads slower than predicted, because the lighter load let the graphics chip slow its clock | Load both builds until the chip is busy (more copies) and compare at equal load; the gap should close as the load rises |
| Lost Probe | The script that produced the number was never kept | Probes are keepers — commit them; a number nobody can re-run is prose (*Unwitnessed Budget*) |

## Per-engine expression notes (selection guidance, not rules)

Batching rules are engine- and version-specific. Confirm against the engine's current
documentation before predicting a draw-call count.

- **Custom engines** — the submission code is the documentation: read where draws are issued
  to learn what batches and what breaks a batch. Expect to add the counters and the per-layer
  switch yourself; an external frame-capture tool gives the same numbers without touching the
  engine.

- **Retained 2D canvases** (Godot's `CanvasItem` and its kin) — a node keeps its draw commands
  until asked to redraw, so *Redrawn Unchanged* is a script cost and the cure is simply not
  asking. Unchanged commands are still replayed to the chip every frame: script time will not
  show a submission problem.
- **Godot 4** — rectangles sharing a texture batch, and a per-item tint does not break the
  batch; separately drawn vector shapes do not batch. Render counters need a window. Shader
  `TIME` wraps (hourly by default), so scroll speeds should be whole tiles per wrap. Mipmaps
  are a per-texture import setting, off by default.
- **Unity 2D** — sprites sharing an atlas and a material can batch; a different texture or
  material breaks the run. A UI `Canvas` rebuilds whole when any element changes — *Shared
  Invalidation* by default. The Frame Debugger attributes draw calls.
- **Browser** — on a 2D canvas, pre-render repeated shapes to an offscreen canvas and stack
  canvases by rate of change. In the DOM, animate `transform` and `opacity`; leave layout
  properties alone.
- **Immediate-mode GUIs** redraw everything every frame by design — *Redrawn Unchanged* is not
  a smell there; submission and fill still are.
- **Translucent edges** — a baked image needs its colour carried into the transparent pixels
  (or premultiplied alpha), or filtered edges pick up a dark fringe.
