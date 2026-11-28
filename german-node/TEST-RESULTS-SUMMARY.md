# German Node Task 3.3 - Validated Results Summary

## Baseline

- Source commit: `486ccc702bb2afca79fb7d31258d62ee0f94dbfc`
- Environment: Windows PowerShell 5.1, Docker Engine 28.5.1 and Compose 2.40.0
- Closure execution: 7 September 2026

## Results

| Area | Result | Evidence-based conclusion |
|---|---|---|
| Preflight | Pass | Frozen source and Docker/Compose capability recorded. |
| Core/orchestrator startup | Partial | Orchestrator started; Germany startup stopped at the unavailable VILLASnode image. |
| Authentication | Pass | Released authentication checks completed on the available control plane. |
| Packaged generator input | Defect confirmed | Packaged input defect remains recorded on the frozen baseline. |
| Workflow-definition validation | Pass | Available definition-validation checks completed. |
| Service-key lifecycle | Defect confirmed | Persistent workflow service-key handling remains a security finding. |
| VILLAS closure gate | Blocked | Exact Compose image was unavailable from the registry and absent locally; no substitution was attempted. |
| Closeout inventory | Pass | Baseline and runtime inventory were preserved. |

## Baseline rerun on `bfe655d` - 27 November 2026

| Script | Result |
|---|---|
| 00 Preflight | Pass |
| 01 Start services | Blocked (VILLASnode image unavailable; no substitution) |
| 02 Authentication | Pass |
| 40 Definition validation | Pass |

The rerun used Docker Engine 29.9.2 and Compose v5.6.1. The supplementary
package added these findings for this node:

- the three German services have no restart policy and stayed down after a host
  reboot;
- `villas-node` is declared privileged;
- the services are published on `0.0.0.0`;
- `SERVICE_API_KEY` defaults to empty in Compose;
- the data provider's output reference is a directory labelled `json`.

See [../supplementary/TEST-RESULTS-SUMMARY.md](../supplementary/TEST-RESULTS-SUMMARY.md).

## Overall Task 3.3 position

The German node has a defensible conditional closure. Available orchestrator and
adapter checks are reproducible, but the unavailable exact VILLASnode runtime
prevents end-to-end, semantic-output, recovery, concurrency, runtime-security
and resource-reference sign-off. A local adapter image must not be represented
as the missing external VILLASnode dependency.

## T3.4 handover

No Germany scalability baseline can be established until the owner provides a
retrievable immutable VILLASnode image or an unchanged documented build route.
When available, record its digest and configuration, then execute the blocked
functional and recovery regression set before performance monitoring begins.

