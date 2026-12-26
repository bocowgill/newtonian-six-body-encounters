# Two-sided elliptic encounters in the Newtonian six-body problem

For six positive masses, the initial conditions admitting isolated two-sided triple encounters at arbitrarily large speeds have Lebesgue measure zero under the stated uniform bounds. Each flight carries a uniformly nondegenerate elliptic binary. The binaries on the two flights can differ, and the two exterior contacts can coincide as edges after collapsing the triple. Both flights belong to the same regular solution.

The contribution is an estimate that uses both temporal directions of a triple encounter. Two endpoint conditions yield a quartic saving in the ray tolerance, including when the two tests constrain the same edge. The proof concerns the prescribed encounter class. The passage from general finite-lifetime motion to that class remains open.

- [Exact statement](Challenge.lean)
- [Lean proof of the null-set theorem](SixBody/Null.lean)
- [Proof audit](AUDIT.md) and [original research note](RESEARCH-NOTE.md)
- [Palomar submission](SUBMISSION.md) and [metadata](formalization.yaml)
- [Local verification](verification/README.md)

## Proof

1. Compare motions on a fixed internal triple fiber in a common Kepler phase. The chart controls the binary oscillations over long flights. Backward and forward extrapolation give separate signed constraints on exterior relative positions and velocities. [Two signed tests](SixBody/TwoSidedRays.lean)
2. Use compact exhaustion for measurable observation events and Fubini over fixed internal triple data. Two distinct edges give two position tubes. For a repeated edge, opposite signs first give a velocity tube and then a position tube. The remaining relative join provides an angular momentum saving. [Borel events](SixBody/ObservationMembership.lean) · [Phase-volume estimate](SixBody/ObservedVolume.lean)
3. Round the speed and normalized length down to dyadic values. A short interval in each rounded event permits the Newtonian occupation bound. The direct phase box covers the bounded normalized-length case. A dyadic summation and Borel–Cantelli give the exact conclusion. [Observation interval](SixBody/ObservationInterval.lean) · [Bounded length](SixBody/BoundedScale.lean) · [Nullity](SixBody/Null.lean)

## Mathematical context

Simon’s Problem 1A concerns almost-everywhere global existence. Tanaka’s five-body work supplies the general occupation estimate and treats a different encounter geometry. Quaschner analyzes certain noncollision singularities through a final decomposition with diverging four-body subsystems. The present theorem uses finite regular arcs and controls repeated two-sided encounters at unbounded speed. [Simon, Problem 1A](https://math.caltech.edu/SimonPapers/R27.pdf#page=2) · [Tanaka](https://hexagonmath.org/2612.03496v1) · [Quaschner](https://arxiv.org/abs/2609.00876)

The directory `FiveBodyGlobalMotion/` contains the dependency closure of the occupation, conservation and slicing components from Toru Tanaka’s MIT-licensed formalization. The vendored code retains its [MIT license and original notice](FiveBodyGlobalMotion/UPSTREAM-MIT.txt). One compatibility edit replaces the deprecated `ENNReal.tsum_le_tsum` by `tsum_le_tsum`. [Pinned upstream source](https://github.com/truth-mines/five-body-global-motion/tree/43d3e78ee59b3d6f149a3f48da02b8c474c96ae8)

## Build

The project pins Lean 4.36.0 and Mathlib revision `fc4f59e577feb1a4956671bc04ac18aaaf8cd842`.

    lake --wfail build +Solution:olean
    lake build +Challenge:olean
    lake env lean verification/Axioms.lean

`Challenge.lean` has the single deliberate Comparator statement placeholder. The Solution proof uses `propext`, `Classical.choice` and `Quot.sound`. The six-body formalization is licensed under [Apache-2.0](LICENSE).
