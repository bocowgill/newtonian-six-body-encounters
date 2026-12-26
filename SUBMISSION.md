# Palomar submission

## Title

A null set for two-sided elliptic encounters in the Newtonian six-body problem

## Abstract

Fix six positive point masses in three-dimensional Newtonian gravity. Under uniform scaled bounds, a compact three-body encounter lies between long incoming and outgoing flights, each carrying a uniformly nondegenerate elliptic binary and ending in a close approach involving an exterior body. The binary can change across the encounter, and the two endpoint contacts can use the same exterior body. The set of initial states in a fixed compact collision-free set that admit these encounters at unbounded speed scales within a fixed time horizon has Lebesgue measure zero. The proof obtains two signed ray constraints from a comparison of the triple motions and combines their phase volume with angular momentum conservation and dyadic occupation estimates.

## Exact statement and proof

The compared declaration is `SixBody.null_of_two_sided_encounters : SixBody.NullTheorem`. The [Challenge](Challenge.lean) fixes both flight hypotheses and the null-set statement. The [Solution](SixBody/Null.lean) proves it with both length regimes included. The [audit](AUDIT.md) explains the clock comparison, the repeated-edge case, and why the Borel construction allows volume slicing without choosing reference trajectories measurably. The scope is the stated encounter class. General six-body almost-everywhere global existence remains open.

## Verification

The warning-free Solution build, the target axiom report, the local Challenge/Solution comparison and independent con-ron replay passed. The repository includes the [local verification record](verification/README.md), the [Comparator configuration](comparator.json), and a [pinned full preflight caller](.github/workflows/palomar-preflight.yml). The full workflow runs against the exact public commit selected for submission. [Palomar preflight protocol](https://submit.palomar-registry.org/llms.txt#mechanical-preflight)

## Attribution and license

Bo Cowgill is the formalization author and responsible maintainer. The six-body formalization
uses Apache-2.0. The vendored five-body modules retain their MIT terms and attribution.
See [formalization.yaml](formalization.yaml) for source credits and verification details.
