# Decisions

One line per binding decision. Dates are commit dates; SHA is the commit that introduced the
decision.

| Decision | Date | Commit |
|---|---|---|
| Formalize in Lean 4 with Mathlib, and pin the toolchain in `lean-toolchain` with dependencies in `lake-manifest.json`. | 2026-10-15 | `6e19d2e` |
| Structure the library as a ports-and-adapters split: domain core in `Domain/`, interfaces in `Ports/`, I/O in `Adapters/`. | 2026-10-15 | `6e19d2e` |
| Test in four tiers (unit, component, live, e2e) through one runner, `lake exe run_tests`. | 2026-10-15 | `6e19d2e` |
| Formalize the 2021 L-CSS propositions in a dedicated module, `Domain/Model/Theorems.lean`, over an abstract remnant function rather than the Preisach integral. | 2026-10-16 | `f841cc9` |
| Delete unused modules instead of keeping them as scaffolding; `Basic.lean`, `Abstractions/Operator.lean` and `Model/PreisachOperator.lean` were removed. | 2026-10-23 | `8ac8539` |
| Record the paper-faithfulness gaps in the README and keep the statements as they are, rather than weakening the paper claims silently. | 2026-10-26 | `6f79e8d` |
| Move to toolchain `leanprover/lean4:v4.35.0` and Mathlib `v4.35.0`. | 2026-10-26 | `6f79e8d` |
| Drop the "100% verification coverage" claim because nothing measured it. | 2026-10-26 | `6f79e8d` |
| Remove absolute local paths from published documents. | 2026-11-25 | `c6d883d` |
