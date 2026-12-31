# PCSS Autonomous Audit Evidence — RUN_ID f3b66e05-1983-4abe-853a-cd9d315c1bd6

**Pinned commit SHA:** `edfd02e6ffebc95f368e6093c6e7be8bab0feadc`  
**Date:** 2026-12-31  
**Substrate for X witness:** x86_64 Debian GNU/Linux 12 (bookworm), gcc 12.2.0  

## Gate Matrix (this run)

| Gate | Status | Notes |
|------|--------|-------|
| I (Integrity) | UNKNOWN | No full native PCSS run executed against a locked scenario in this audit cycle |
| R (Reproducibility) | UNKNOWN | Determinism not measured for a candidate/baseline pair |
| Q (Quotient) | UNKNOWN | No forward quotient artifact generated |
| Q⁻¹ (Reconstruction) | UNKNOWN | No reverse reconstruction artifact |
| Ω (Invariants) | UNKNOWN | No invariant residual measured |
| X (Cross-environment) | **PASS** | Witness executed on independent x86_64 substrate. Exactness, Benchmark (informational), Fallback all PASS. max_abs_error=0, bitwise equal, FNV-1a64 hashes match. |
| L (Lean/vacuity) | **PASS** (existing report) | muni-production/ops/vacuity/vacuity_report.json reports VACUITY_PASS. Lean toolchain not present in this environment; re-execution not possible. ProofCarryingTransformation.lean.master is NONTRIVIAL in the stored report. |

**Evidence class assigned:** CANDIDATE / STRONG_LOCAL_PARTIAL (X closed on independent substrate; formal vacuity previously PASS; no complete I∧R∧Q∧Q⁻¹∧Ω∧L package for any speedup claim).

## Cross-environment witness (X=PASS)

```
WITNESS=AGD_MUNI_CROSS_ENVIRONMENT
d=4096 m=64 r=64 steps=256
certificate_state=CERTIFIED target=x86_64-linux-gnu compiler=gcc-local
max_abs_error=0 bitwise_equal=PASS
full_output_fnv1a64=13698687503655124261
fast_output_fnv1a64=13698687503655124261
baseline_ms=50.5947976667 quotient_e2e_ms=0.813388666667 speedup=62.2024866341x (timing informational only)
inadmissible_fallback_error=0 fallback_bitwise_equal=PASS
CROSS_ENVIRONMENT_EXACTNESS_GATE=PASS
CROSS_ENVIRONMENT_BENCHMARK_GATE=PASS (timing informational only)
CROSS_ENVIRONMENT_FALLBACK_GATE=PASS
CROSS_ENVIRONMENT=PASS
Substrate: x86_64 Debian GNU/Linux 12 (bookworm)
```

SHA256 of witness log recorded in evidence/runtime/runs/f3b66e05-1983-4abe-853a-cd9d315c1bd6/SHA256SUMS.txt.

## Vacuity

Existing report at muni-production/ops/vacuity/vacuity_report.json: VACUITY_PASS.  
Cannot re-run in this sandbox (lean binary absent; vacuity_check.py expects SRC under ops/vacuity/src which is not present).

## Quarantined / not promoted

- No candidate promoted to VERIFIED.  
- NEON N512 remains non-publishable (Q/Q⁻¹/Ω false per prior records).  
- SIM2XR remains HISTORICAL_ARTIFACT.  
- AGDGovernor remains FORMAL_PARTIAL.  
- Merchant v2 benchmark failed to execute (JSON serialization of MerchantState).

## What this run establishes

- Canonical paths all present at commit edfd02e6ffebc95f368e6093c6e7be8bab0feadc.  
- Cross-environment witness for MUNI kernel can be built and passes all three X sub-gates on x86_64 independent of any aarch64 measurement substrate.  
- Informational timing on this substrate: ~62x (timing only; does not close performance gate).  

## What remains unestablished

- Full PCSS gate closure for any algorithmic candidate.  
- Re-execution of vacuity gate under current Lean toolchain.  
- Independent verification of historical AGD 15.96x or SIM2XR numbers.  
- Integration of operator-level speed-ups into the live PCSS executor path beyond the existing witness.

No files unrelated to this evidence record were modified.
