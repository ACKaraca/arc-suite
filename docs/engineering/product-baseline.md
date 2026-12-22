# Product baseline

The rules a product follows from its first feature so that every Arc product behaves and is verified
the same way. Each rule settles a point that the linked standard leaves open; the standard itself is
not repeated here.

## Documents and files

Standard: [document package](../architecture/contracts.md#arc-document-package),
[ADR-0005](../adr/0005-document-package-one-sqlite-file-per-document.md).

- **PB-01 Frozen documents.** At every milestone a product commits one small document written by that
  milestone. A test opens each committed document, validates it, saves it and opens the result. A
  committed document is never regenerated.
- **PB-02 Equal protection.** A document opened from a native exchange format (for example DXF) has
  the same recovery journal as a package document. Until it has, the application tells the user that
  the document is not protected between saves.
- **PB-03 One atomic write.** Every file a product writes over an existing one goes through the
  atomic-write helper of `arc-core`. A product has no copy of it.

## Undo

Standard: [undo](../architecture/user-experience.md#undo),
[ADR-0004](../adr/0004-document-model-typed-objects-stable-ids-transactions-operation-journal.md).

- **PB-04 What is a step.** One completed command is one undo step, including a command that changes
  many objects. A change of a setting stored in the document is a step. Saving, exporting, queries,
  view navigation and application settings are not steps and leave the redo stack unchanged.
- **PB-05 Round trip.** For every undoable command a test compares document content: undo restores the
  content before the command, and redo restores the content after it.

## Units and tolerances

Standard: [ADR-0008](../adr/0008-units-precision-and-coordinates.md).

- **PB-06 No tolerance literals.** A geometric comparison takes its tolerance from `arc-base`. A
  numeric guard that is not a tolerance, such as a determinant limit, is a named constant with a
  comment that states its unit or that it has none. A tolerance needed by a second crate moves to
  `arc-base`.
- **PB-07 Drafting spaces.** In a drafting space the linear tolerance is a number of drawing units,
  not meters. Code that compares drafting coordinates obtains it from one function of the product.
- **PB-08 Large coordinates.** The linear tolerance used for a comparison is never smaller than eight
  times the spacing of `f64` values at the largest coordinate compared. At 4.5 × 10⁹ drawing units,
  a georeferenced drawing in millimeters, that spacing is about 10⁻⁶, the size of the default
  tolerance itself.

## Errors and hostile input

Standard: [error handling](coding-standards.md#error-handling),
[parsers and hostile input](coding-standards.md#parsers-and-hostile-input).

- **PB-09 Error identity.** Every error that leaves a crate carries a registered code, a category and
  a message identifier from `arc-base`. The code starts with the prefix of its crate, and the message
  exists in English and Turkish before the change merges.
- **PB-10 Parser lints.** The indexing and arithmetic lints of the
  [lint table](coding-standards.md#workspace-lint-table) are set in the crate root of every format
  crate and product `-io` crate. A new crate starts with them denied. An existing crate enables them
  module by module, and a module that has them never loses them.
- **PB-11 Logging.** `arc-core` records command execution, open, save and regeneration. A product adds
  a `tracing` event only for information that the returned error or these records do not contain.

## Interface

Standard: [user experience standards](../architecture/user-experience.md).

- **PB-12 Shared components first.** A panel uses the `arc-ui` component for every control that has
  one. Layout containers may come from the widget toolkit directly. A missing general-purpose control
  is added to `arc-ui`, not to the product.
- **PB-13 Theme colors.** Interface colors are theme tokens. Colors that are model or drawing data,
  such as a layer color, are not covered.
- **PB-14 UI crate.** The first panel or tool specific to a product creates its `-ui` crate. The
  application folder holds wiring only.
- **PB-15 Accessible panels.** Every panel has a test that reads the accessibility tree and fails when
  an interactive control has no name.

## Tests and performance

Standard: [testing strategy](testing-strategy.md).

- **PB-16 Registry-wide tests.** Each product runs the panic hunt and the undo round trip of PB-05
  over its complete command registry, on a seeded document of its own. The harness is shared from
  `arc-core`; a command added to the registry is covered without a new test.
- **PB-17 Where the gate runs.** `cargo xtask ci` passes locally before every push. While
  [suite rule 14](agent-rules.md) applies, the hosted gate is started by hand once per batch of
  changes and before a pull request merges.
- **PB-18 Interaction budgets.** These limits apply to every product on its reference model, in a
  release build. A product may set a stricter limit.

  | Interaction | Limit | Rationale |
  |---|---|---|
  | Command on one object, committed and visible | 100 ms | Perceived as immediate |
  | Command on 10,000 objects, committed and visible | 100 ms for drafting, 1 s for 3D models | Bulk edits must not break concentration |
  | Undo or redo of a command | The limit of that command | Users undo as often as they edit |
  | Snap and pre-selection per pointer move | 8 ms | Half a frame at 60 Hz leaves time to draw |

- **PB-19 Measured at milestones.** Until nightly benchmarks run, a product measures PB-18 once per
  milestone and records the numbers and the machine in the milestone issue. A milestone does not
  close while a limit is exceeded without an accepted issue for it.

## Foundation or product

Standard: [dependency rule](../architecture/overview.md#dependency-rule),
[suite baseline](repository-standards.md#suite-baseline-and-the-arc-core-pin).

- **PB-20 Placement.** Code belongs in `arc-core` when it is part of a contract or file format, a
  general interface component or a shared test harness, or when a second product needs it. Everything
  else starts in the product. The change that brings the second use moves the code and removes the
  first copy.
- **PB-21 Large foundations.** A capability that a product cannot start without, such as solid
  modeling, is planned as its own `arc-core` milestone and developed together with its first product.
- **PB-22 Pin.** Until `arc-core` has its first tag, a product pins one revision of its `main` branch.
  A product moves to the current revision before it starts a milestone or a new feature area, in a
  change that contains only the move.
- **PB-23 Shared tasks.** The layer check, the catalog check and the workspace reader of `xtask` have
  one source in `arc-core`. Products keep only the tasks specific to them.
