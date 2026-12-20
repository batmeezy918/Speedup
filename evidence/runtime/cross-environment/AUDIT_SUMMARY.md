# PCSS Autonomous Audit Run

**RUN_ID**: RUN_20261220T081936Z_38df67b6  
**Pinned commit**: edfd02e6ffebc95f368e6093c6e7be8bab0feadc  
**Date**: 2026-12-20T08:19:36Z  
**Substrate**: x86_64 Debian 12 (bookworm), g++ 12.2.0, kernel 6.12.8  

## Gate Matrix (this run)

| Gate | Status | Notes |
|------|--------|-------|
| I (integrity) | UNKNOWN | No full certificate generated; runner not invoked on new scenario |
| R (reproducibility) | UNKNOWN | No multi-run determinism captured beyond witness |
| Q (quotient forward) | UNKNOWN | Not executed in this loop |
| Q⁻¹ (reconstruction) | UNKNOWN | Not executed |
| Ω (invariants) | UNKNOWN | Not executed |
| X (cross-environment) | **PASS** | Witness executed on this independent x86_64 substrate |
| L (Lean/vacuity) | **PASS** (cited) | Committed vacuity_report.json reports VACUITY_PASS; this run did not re-execute due to missing Lean toolchain |

## Cross-Environment Verdict

- **X = PASS**
- Substrate: x86_64 Debian GNU/Linux 12, g++ (Debian 12.2.0-14+deb12u1) 12.2.0
- Build flags: -O3 -fno-fast-math -ffp-contract=off
- Output captured (second run for confirmation):
  - max_abs_error=0 bitwise_equal=PASS
  - FNV-1a64 both: 13698687503655124261
  - baseline_ms ≈ 52.05, quotient_e2e_ms ≈ 0.77, speedup ≈ 67.44x (informational only)
  - FALLBACK: PASS
  - CROSS_ENVIRONMENT=PASS

Binary SHA256: ccdd100120cf274b78a75978363e0aa344de566ea8aa52b99775d003891d5eec

## Vacuity Verdict

Committed `muni-production/ops/vacuity/vacuity_report.json` reports **VACUITY_PASS**.  
ProofCarryingTransformation.lean has been corrected from the prior True∧True∧True vacuity.  
This run did not re-execute the vacuity_check.py because Lean is not present in the sandbox.

## Speedups

No new algorithmic speedup was measured in this audit loop beyond the informational timing in the cross-environment witness (≈67x on this substrate for the MUNI quotient path).  
Historical AGD 15.96x (aarch64) and NEON 11.554x remain as previously classified; no promotion.  
SIM2XR remains HISTORICAL_ARTIFACT.

## Evidence Class

**AUDIT_ONLY / STRONG_LOCAL for X gate on MUNI-family**.  
No candidate promoted to VERIFIED. AGDGovernor remains FORMAL_PARTIAL.  
Quarantined: none new. Full gate chain not closed.

## What this run establishes

- Canonical paths exist at pinned SHA.
- Cross-environment witness for MUNI AGD path PASSes on independent x86_64 substrate under required flags.
- Existing vacuity report is PASS.

## What remains unestablished

- Full I∧R∧Q∧Q⁻¹∧Ω∧L for any candidate (L cited, not re-run).
- Any new operator-level speedup integration.
- Determinism beyond the single witness binary.
