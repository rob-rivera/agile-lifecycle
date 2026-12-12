# <Project> — Guardrails

> The durable catalog, two-sided: **smells** (what to move away from) and **patterns** (what to
> move toward). Skills **reference** entries here (never embed them); the catalog **grows**
> through the candidates gate at every story/bug close. Seeded at bootstrap from the plugin's
> canonical catalogs (`references/code-smells.md` — Fowler/Beck; Meszaros/Beck — and, thinly,
> `references/patterns.md`), expressed in this project's stack idiom. A smell is a smell whether
> it lives in `src/` or `tests/` — one catalog, one gate.

## 1. Canonical TDD rules

These are the plugin's invariants, restated as this project's law:

- **Witnessed red.** No behavioral cycle counts without evidence the test failed first — for the
  right reason. A gate cycle's "red" is the failing gate.
- **Already green → prove it by breaking the code.** A pinned test that passes before any change
  counts only once a deliberate break in the production code makes it fail. The implementer breaks,
  captures the failure, and restores; the verifier repeats it. A test no break can fail pins nothing.
- **Green satisfies the pinned Red — no more.** Behavior no current test pins is a defect, not
  initiative: it ships untested and steals a later cycle's red.
- **Implementer ≠ verifier.** Validation runs the levers; it never trusts a report.
- **A specific past defect → an example/regression test.** Once a failure is witnessed, a
  reproducing test stands guard over it forever (`fix-bug`).
- **Minimal green, then refactor by reference** — to entries in this catalog.

## 2. Patterns

*Project-approved shapes worth repeating. Seeded thin; grown via candidates. Two rules from
`references/patterns.md` govern every entry:*

- ***Destinations, not starting points.** A pattern is where a refactor arrives, never where a
  design begins — patterns are cited at the Refactor step; a Red or story that prescribes one
  has pre-written the Green.*
- ***Canonical names, coinage declared.** Name entries from the literature and cite the source;
  a half-fit canonical name is worse than none; a house name is allowed only when the
  literature has no name — and the entry must say so.*

<!-- PATTERN entries: canonical name (source cited) — the context/forces line: when this
     applies — the shape, in this stack's idiom -->

## 3. Smells

*Seeded at bootstrap (selection approved by the human); grown via candidates. Each entry: the
smell, its tell **in this stack**, the idiomatic cure.*

- **SMELL: Comments** *(Fowler; Beck's "comments as deodorant". A fixed entry — ships in every
  catalog and applies to every cycle, seeded into the dispatch or not.)* — A good comment does
  two jobs: it says how to use a function (inputs, outputs, effects), and it explains what is not
  evident from the code. It is terse — just enough to make the code clear, repeating nothing the
  code already says. Everything else is the smell: narration of *how*; a paragraph on one line;
  history — which story, AC, bug, or cycle produced the line (that lives in the ledger, the
  commit, and the cycle report), and references into the docs — a `LAW-*` id or a design
  section cited and then restated (the docs point at the code, never the reverse); test-ritual labels (`// Act:`, `// Assert:`, `// Witnessed:` —
  the report's vocabulary, not the test's); and a comment left describing code that has since
  changed. Cure: for narration, refactor until the comment is redundant; for history, delete it;
  for a genuine non-evident reason, cut to the reason itself. **Keep comments in sync:** when
  you change code a comment describes, rewrite the comment to say what the code now does, to
  the same standard as a new one — never a changelog ("was X, now Y", dates, ids).
  <!-- Add one good and one bad example from this codebase once it has them. -->

<!-- SMELL entries seeded by bootstrap-project go here -->

## Candidates (inbox)

*Novel test/code/smell calls surfaced during stories and bug fixes land here — the story-close gate
requires either new entries or the explicit affirmation "candidates: none." Promote entries into
§2/§3 when they've earned it; date each candidate. **Promotion into §2 runs the naming check
first**: match against `references/patterns.md` and the literature — canonical name + citation,
or a declared house name (§2's rules).*
