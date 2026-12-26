# Local verification

The independently exported Challenge and Solution select `SixBody.null_of_two_sided_encounters` through [comparator.json](../comparator.json).

| Check | Result |
|---|---|
| Lake Solution build | Passed with warnings treated as errors |
| Lake Challenge build | Passed with the expected single statement-placeholder warning |
| Target axiom report | `propext`, `Classical.choice`, `Quot.sound` |
| Lean 4.36.0 Comparator | Accepted the Challenge/Solution pair and replayed the proof in Lean’s kernel |
| Bundled con-ron | Accepted the Solution export in verified mode |
| Bundled NanoDa | Zero type-checking errors and one axiom pretty-printer diagnostic |
| Palomar’s pinned source scanner | All 78 Lean files passed the module-header and line-count checks |
| Palomar hosted full workflow | See [GitHub Actions](https://github.com/bocowgill/newtonian-six-body-encounters/actions/workflows/palomar-preflight.yml) for the selected commit |

See the [axiom report](axioms.log), [Comparator transcript](comparator.log), [con-ron transcript](con-ron.log), and [NanoDa transcript](nanoda.log). The local Lake builds used package overrides pointing to the workspace’s cache at the manifest revisions. The Challenge imports only pinned Mathlib modules.

The local comparison used the Lean 4.36.0 exporter and two separately built modules on macOS. Lake’s Linux bubblewrap sandbox was unavailable, so the local Comparator used prebuilt exports and its unsandboxed mode. The exports were passed directly to the local kernel checkers. The hosted workflow uses its own sandbox, provenance checks, tool pins, and reports. [PalomarSubmission workflow details](https://github.com/PalomarRegistry/PalomarSubmission/tree/e6254aed82dfc3bace3b4a7109c2c29a1cca56e8)

## Reproduce the proof comparison

Build the two modules using the commands in the [README](../README.md). Then export the target, permitted axioms and kernel constants from each built module. Use a scratch directory for the exports.

```sh
scratch=$(mktemp -d)
targets='Quot Quot.mk Quot.lift Quot.ind SixBody.null_of_two_sided_encounters propext Quot.sound Classical.choice Nat.add Nat.sub Nat.mul Nat.pow Nat.gcd Nat.div Nat.mod Nat.beq Nat.ble Nat.land Nat.lor Nat.xor Nat.shiftLeft Nat.shiftRight String.ofList Nat String String.mk Char optParam autoParam semiOutParam outParam'
for module in Challenge Solution; do
  # The target list is split on spaces.
  # Run this block with a POSIX shell.
  lake env leanexport "$module" -- $targets > "$scratch/$module.export"
done
lake comparator --config comparator.json \
  --challenge-from-export "$scratch/Challenge.export" \
  --solution-from-export "$scratch/Solution.export"
"$(lean --print-prefix)/bin/con-ron" --jobs=2 "$scratch/Solution.export"
```

The comparator command above uses Linux isolation. On macOS the local review used the explicit `--inadvisably-no-sandbox` flag.
