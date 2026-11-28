# Release Notes - v2.1

## Baseline rerun - 27 November 2026

Scripts 00, 01, 02 and 40 were rerun unchanged with `ExpectedCommit` set to the
supplementary baseline `bfe655d6dc58b49dd1e7b09730083971fbf3d29b`. German node
code is unchanged since `486ccc7`; only the orchestrator gained per-node
parameters. The environment was Docker Engine 29.9.2 and Compose v5.6.1.

- Script 00 (preflight) passed.
- Script 01 (start services) is BLOCKED: the VILLASnode image is still
  unavailable. No image was substituted.
- Script 02 (authentication) passed.
- Script 40 (definition validation) passed.

The September verdicts therefore hold on `bfe655d`. The supplementary package
covers the security, restart and exchange findings for this node; see
[../supplementary/TEST-RESULTS-SUMMARY.md](../supplementary/TEST-RESULTS-SUMMARY.md).

## v2.1 - 7 September 2026

This release contains the Germany-node dependency closure gate validated on 7
September 2026 against frozen source commit
`486ccc702bb2afca79fb7d31258d62ee0f94dbfc`.

## Closure gate

- `60-Check-VILLAS-Closure-Gate.ps1` resolves the image from the actual
  `villas-node` Compose service.
- It checks local availability without pulling or substituting an image.
- It records a timestamped `BLOCKED`, `READY_NOT_RUNNING` or `READY` result.
- It keeps expanded Compose configuration in memory so temporary keys are not
  written to evidence.

The configured VILLASnode image was unavailable from the supplied registry and
absent from the local Docker image store. The validated result is `BLOCKED`.

## Documentation confirmation - 8 September 2026

- Added `TEST-RESULTS-SUMMARY.md` to consolidate available passes, confirmed
  defects, blocked checks and the T3.4 handover boundary.
- Refined `START-HERE.md` so the conditional-closure position and safe run order
  are explicit.
- The evidence verdict and package version remain unchanged; no additional
  Germany execution is claimed by this documentation update.

## Boundary

This release does not claim VILLAS-dependent end-to-end, output-quality,
performance, recovery, concurrency or runtime-security results. Those require
the exact owner-approved runtime. Superseded local gate drafts, evidence,
settings and credentials are not included.

## Documentation and handover pass — 2026-09-08

- Added a node-level `README.md` with a plain-language use-case overview, tested scope, current conclusion and documentation map.
- Added `SCRIPT-GUIDE.md` covering every PowerShell file in this node package.
- Added PowerShell comment-based help to every script and helper in this folder.
- Clarified defect, blocked-test and Task 3.4 boundaries for teammates and reviewers.
- No executable test statements, acceptance criteria or recorded T3.3 conclusions were changed in this pass.
- A follow-up developer-readability pass added section comments to complex helper and control-flow scripts; executable statements remain unchanged.
