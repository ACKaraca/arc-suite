# RFC-0001: Product baseline

Adopt one short set of rules that every product follows from its first feature, so that products can
be developed before the foundation is complete without diverging.

- **Status:** Accepted
- **Author:** ahmetcemkaraca
- **Affected repositories:** `arc-suite`, `arc-core`, every product repository
- **Comment period:** waived by the suite maintainer

## Motivation

Products are developed first and `arc-core` grows with their needs. The suite standards define the
architecture and the quality goals, but leave points open that each product would otherwise decide
alone: which actions are undo steps, what a tolerance means in a drawing unit, which code moves to
the foundation, and how budgets are checked before nightly jobs exist. The measurements behind the
proposal are in [issue #22](https://github.com/ACKaraca/arc-suite/issues/22).

## Proposal

Adopt [product baseline](../engineering/product-baseline.md), rules PB-01 to PB-23. Where a rule is
stricter than a linked standard, the rule applies. PB-17 and PB-19 replace, for the time they name,
the statements of the [testing strategy](../engineering/testing-strategy.md) that the hosted gate runs
on every pull request and that budgets are checked nightly.

## Compatibility and migration

No contract, file format or layer changes. New code follows the rules on acceptance. Existing code is
brought in line when it is changed for another reason, except for the implementation plan below.

## Alternatives considered

- **Complete `arc-core` first.** Interfaces designed without a product using them are likely to change
  when the first product arrives, which moves the cost to a later and more expensive point.
- **Let each product decide.** Users would meet different undo and precision behavior in one suite,
  and shared code would be copied before anyone notices.
- **Edit each standard separately.** The points would be spread over six documents, and a product
  author would have no single list to check.

## Risks and open questions

- PB-08 changes the result of comparisons far from the origin; it needs property tests at large
  coordinates before products adopt it.
- The limit of 1 s for 3D models in PB-18 is an estimate until a product measures it.

## Implementation plan

1. `arc-core`: the shared panic hunt and undo round-trip harness (PB-05, PB-16).
2. `arc-core`: the tolerance function for large coordinates, and an area tolerance (PB-06 to PB-08).
3. `arc-core`: the public atomic-write helper and the recovery journal of native formats
   ([arc-core#132](https://github.com/ACKaraca/arc-core/issues/132),
   [arc-core#133](https://github.com/ACKaraca/arc-core/issues/133); PB-02, PB-03).
4. `arc-core`: `xtask` checks as a shared crate (PB-23).
5. Products with code: frozen documents, the harness, and the parser lints (PB-01, PB-10, PB-16).

## Decision

Accepted by the suite maintainer, ahmetcemkaraca, without a comment period: the project has one
maintainer and no objection was open.
