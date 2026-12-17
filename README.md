# HysteresisControl.lean

A Lean 4 formalization of Preisach hysteresis operators and recursive remnant control, with an
executable simulation of the control loop.

## What it is

The repository has two parts:

1. A formalization in Lean 4 and Mathlib: non-ideal relay operators, Preisach memory curves with
   the wiping-out operation, a discrete Preisach operator, and the propositions of the recursive
   remnant control paper.
2. An executable model: a ports-and-adapters implementation of the remnant control loop over
   `Float`, with a command-line entry point and a four-tier test runner.

`docs/architecture.md` lists the modules, the theorems that exist, and which of them match the
paper.

## Why it exists

The theorems target "Recursive Algorithm for the Control of Output Remnant of the Preisach
Hysteresis Operator" (IEEE Control Systems Letters, vol. 5, no. 3, pp. 1061–1066, 2021,
DOI [10.1109/LCSYS.2020.3009423](https://doi.org/10.1109/LCSYS.2020.3009423)).

The formalization is an audit of that paper as much as a proof development: `docs/architecture.md`
records which statements are faithful and which assume their own conclusion. Read that section
before citing any result here.

## Prerequisites

- Lean 4 toolchain `leanprover/lean4:v4.35.0`, the exact version in
  [`lean-toolchain`](lean-toolchain). Install it with [`elan`](https://github.com/leanprover/elan);
  `lean --version` must print `Lean (version 4.35.0, ...)`.
- Lake, the build tool shipped with Lean 4 (`lake --version` prints `5.0.0` or a later 5.x).
- Network access on the first build: Lake fetches Mathlib at the revision pinned in
  [`lake-manifest.json`](lake-manifest.json) (`mathlib` rev `56a005855ea17e0b0958f73ec801ae140b0a1679`,
  input revision `v4.35.0`).

## Build and check

```bash
lake build
```

This compiles the library `HysteresisControl`, the test library `Tests`, and the executables
`run_tests` and `hysteresis_cli`. A successful build ends with
`Build completed successfully (N jobs).` and exits `0`. The build emits warnings that the Mathlib
imports want `module` at the top of each file; they do not affect the build result.

There is no separate `check` command: `lake build` is the check. Clean out stale artifacts with
`lake clean`.

## Test

```bash
lake exe run_tests
```

Runs the four tiers in this order: formal-theorem unit tests, relay unit tests, Preisach component
tests, memory-curve live tests, remnant-control end-to-end tests. It prints `ALL TESTS PASSED` and
exits `0` when every tier passes; the first failing tier makes it exit with that tier's non-zero
code. The tier entry points are in `tests/unit/`, `tests/component/`, `tests/live/` and `tests/e2e/`,
aggregated by `tests/Main.lean`.

## Run the control loop

```bash
lake exe hysteresis_cli 0.5
```

The single argument is the target remnant output; it defaults to `0.5` when omitted. The command
prints each iteration and a summary, and exits `0` when the loop converged within tolerance
`1e-4` and `50` iterations, `1` otherwise. The target parser accepts only non-negative decimals.

## Layout

| Path | Contents |
|---|---|
| `HysteresisControl.lean` | Root module; imports every module below. |
| `HysteresisControl/Domain/Abstractions/Relay.lean` | `BinaryState`, `ContinuousInput`. |
| `HysteresisControl/Domain/Model/` | Relay, memory curve, Preisach operator, remnant control and paper theorems. |
| `HysteresisControl/Ports/` | Inbound and outbound interfaces. |
| `HysteresisControl/Adapters/` | CLI and service adapters, in-memory provider, console telemetry, `Float` simulation. |
| `tests/` | Four test tiers and their runner. |
| `lakefile.lean`, `lean-toolchain`, `lake-manifest.json` | Build definition, toolchain pin, dependency pins. |
| `.github/workflows/` | CI build, Mathlib update, release tagging. |

`.lake/` is the build directory and is ignored by git.

## License

No license file exists in this repository. All rights are reserved by default; add a license before
reuse or redistribution. This is a gap, not a choice recorded anywhere in the history.
