# Architecture

The formalization is a Lean library plus one executable entry point. The Lean modules follow a
ports-and-adapters split: a domain core with no I/O, interfaces in `Ports/`, implementations in
`Adapters/`.

## Product tree

```
HysteresisControl                      root module, imports every module below
├── Domain
│   ├── Abstractions
│   │   └── Relay                      BinaryState, ContinuousInput
│   └── Model
│       ├── NonIdealRelay              R_{α,β}: thresholds, transition, output
│       ├── MemoryCurve                extrema list and the wiping-out operation
│       ├── Preisach                   finite weighted ensemble of relays
│       ├── RemnantControl             slope bounds, contraction factor, Float algorithm
│       └── Theorems                   propositions 1–4 and lemma 1 of the 2021 paper
├── Ports
│   ├── Inbound
│   │   └── IRemnantControlService     request, response, synthesize
│   └── Outbound
│       ├── IPreisachModelProvider     boundary parameters, curve evaluation
│       └── ITelemetryEmitter          iteration events, info messages
├── Adapters
│   ├── Inbound
│   │   ├── RemnantControlService      recursive control loop over the two outbound ports
│   │   └── CliController              argument parsing, wiring, console output
│   ├── Outbound
│   │   ├── InMemoryPreisachProvider   fixed linear curve, defaults Γ_min 0.5, Γ_max 1.5
│   │   └── ConsoleTelemetry           prints iteration and info lines
│   └── Simulation
│       └── SimulatedRelay             Float relay, Preisach ensemble, memory curve
└── Main                               calls CliController.runCli
```

There is no composition module: `CliController.runCli` builds the provider, telemetry and service
values and passes them to the service directly. `HysteresisControl/Main.lean` only forwards
arguments.

The test library is separate from this tree: `tests/Main.lean` calls one entry point per tier
(`Tests.Unit.runTheoremsTest`, `Tests.Unit.runUnitTest`, `Tests.Component.runComponentTest`,
`Tests.Live.runLiveTest`, `Tests.E2E.runE2ETest`).

## Module responsibilities

**Domain core.** `Relay` defines the two-state abstraction `BinaryState` with `toReal` (±1) and the
type synonym `ContinuousInput := ℝ → ℝ`. `NonIdealRelay` holds thresholds `α < β` and the
transition rule: `u ≤ α` gives `neg`, `u ≥ β` gives `pos`, otherwise the state is retained.
`MemoryCurve` stores extrema newest-first and implements `wipeIncreasing` and `wipeDecreasing`,
which drop extrema dominated by a new input. `Preisach` defines `WeightedRelay` and
`DiscretePreisachOperator` with `transition`, `output`, `negSaturation` and `posSaturation`; the
output is the weighted sum of relay outputs, and the operator is a finite approximation of the
Preisach double integral. `RemnantControl` holds the slope-bound structure, the contraction
factor, and a `Float` implementation `remnantControl` of the recursive algorithm. `Theorems`
restates the paper's propositions over an abstract remnant function `Φ`.

**Ports.** Three typeclasses, each parameterised by the concrete adapter type:

- `IRemnantControlService S` with `synthesize : S → RemnantControlRequest → IO RemnantControlResponse`;
- `IPreisachModelProvider P` with `getBoundaryParams` and `evaluateCurve`;
- `ITelemetryEmitter T` with `emitIteration` and `emitInfo`.

**Adapters.** `RemnantControlService` is the loop: start from `target / Γ_min`, evaluate the curve,
subtract `κ · (y − target)` from the input, stop when `|y − target| ≤ tolerance` or at
`maxIterations`, and emit one iteration event per step. `InMemoryPreisachProvider` returns the fixed
parameters `⟨0.5, 1.5, 1.0⟩` and evaluates the linear curve
`Γ_min · u + 0.5 · (Γ_max − Γ_min) · u`. `ConsoleTelemetry` writes to standard output.
`SimulatedRelay` duplicates the relay, ensemble and memory-curve logic over `Float` for tests; its
wiping-out routine differs from `MemoryCurve` in that it also inspects the extremum behind the head.

**Executables.** `run_tests` (root `tests.Main`) runs the tiers in order and stops at the first
non-zero result. `hysteresis_cli` (root `HysteresisControl.Main`) runs one synthesis.

## Theorems that exist

All names below are declared in the repository as written.

### Relay — `HysteresisControl/Domain/Model/NonIdealRelay.lean`

| Name | Statement |
|---|---|
| `transition_pos_of_ge` | `u ≥ β` forces state `pos`. |
| `transition_neg_of_le` | `u ≤ α` forces state `neg`. |
| `transition_memory_preserved` | `α < u < β` leaves the state unchanged. |
| `transition_idempotent` | Applying the same input twice equals applying it once. |

Supporting lemmas in `Domain/Abstractions/Relay.lean`: `BinaryState.toReal_neg`,
`BinaryState.toReal_pos`.

### Memory curve — `HysteresisControl/Domain/Model/MemoryCurve.lean`

| Name | Statement |
|---|---|
| `wipeIncreasing_dominance` | An extremum with `e.val ≤ u` is dropped by `wipeIncreasing u`. |
| `wipeDecreasing_dominance` | An extremum with `u ≤ e.val` is dropped by `wipeDecreasing u`. |

### Remnant control — `HysteresisControl/Domain/Model/RemnantControl.lean`

| Name | Statement |
|---|---|
| `RemnantControlParams.contractionFactor` | `ρ = max(|1 − κ Γ_min|, |1 − κ Γ_max|)`. |
| `contractionFactor_lt_one` | `0 < κ < 2 / Γ_max` implies `ρ < 1`. |
| `step_contraction` | For `γ ∈ [Γ_min, Γ_max]`, `|(1 − κγ)ε| ≤ ρ |ε|`. |

`RemnantControlParams` carries the hypotheses `0 < κ` and `κ < 2 / Γ_max` as fields, so both
theorems hold by construction of the structure. No module imports this file except the root
module, and no test calls it: these results are currently unused by the executable.

### Paper statements — `HysteresisControl/Domain/Model/Theorems.lean`

| Name | Paper statement | Faithfulness |
|---|---|---|
| `prop1_remnant_difference_nonneg` | Proposition 1 | Takes `Monotone Φ` as a hypothesis; the paper derives it from the Preisach integral. |
| `prop2_remnant_difference_bounds` | Proposition 2 | `h_bounds` is the conclusion; the proof returns its own hypothesis. |
| `prop3_remnant_difference_strictly_positive` | Proposition 3 | The lower bound the paper derives from the density is a hypothesis. |
| `lemma1_remnant_maximum_at_saturation` | Lemma 1 | The hypothesis `∀ u, u ≤ u_sat` has no instance in `ℝ`, so the lemma cannot be applied. |
| `prop4_contraction_factor_lt_one` | Proposition 4, `ρ < 1` | Faithful. |
| `prop4_geometric_error_decay` | Proposition 4, `|e_k| ≤ ρ^k |e_0|` | Faithful, by induction on `k`. |
| `prop4_asymptotic_convergence` | Proposition 4, `|e_k| → 0` | Faithful, by squeeze with the geometric bound. |

The faithfulness column records what the source shows; the audit that first stated it is commit
`6f79e8d`. `AlgParams` and `rho` are the structures and definitions these statements use.

## External dependencies

| Dependency | Pin | Source |
|---|---|---|
| Lean toolchain | `leanprover/lean4:v4.35.0` | `lean-toolchain` |
| Mathlib | rev `56a005855ea17e0b0958f73ec801ae140b0a1679`, input revision `v4.35.0` | `lake-manifest.json` |

Mathlib brings the transitive dependencies listed in `lake-manifest.json` (`batteries`, `aesop`,
`Qq`, `proofwidgets`, `importGraph`, `LeanSearchClient`, `plausible`, `Cli`). No other package is
declared in `lakefile.lean`. Beyond Mathlib, the code uses only Lean core: `IO`, `Float`, `List`.

## Failure modes

1. **Unfaithful statements.** Four of the seven paper statements assume what they should prove
   (table above). A proof of `prop2_remnant_difference_bounds` carries no information about the
   paper's claim, and `lemma1_remnant_maximum_at_saturation` is vacuous.
2. **Hypotheses hidden in structures.** `RemnantControlParams` and `AlgParams` store the contraction
   hypotheses as fields, so `contractionFactor_lt_one` and `prop4_contraction_factor_lt_one` state
   a property of the structure rather than a theorem about all valid parameters. Any use must
   construct a witness proving `κ < 2 / Γ_max` first.
3. **Simulation is not the formal model.** The executable uses `Float`, a hard-coded gain of `0.5`,
   a linear curve, and a memory curve whose wiping rule differs from the proved one. Passing tests
   do not establish the formal theorems.
4. **Argument parsing.** `CliController.parseFloatD` splits on `.` and converts with `toNat?`, so a
   negative or malformed target silently becomes the default `0.5`. There are no flags.
5. **Non-convergence is only a console message.** The loop stops at `maxIterations`, prints a
   message, and the CLI exits `1`; nothing distinguishes this from a parse fallback.
6. **Toolchain drift.** The build fails on any Lean or Mathlib version other than the pinned pairs;
   the files also emit warnings asking for `module` headers with this Mathlib version.
7. **No license.** Redistribution terms are undefined.
