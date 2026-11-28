# Supplementary Task 3.3 - Results Summary

## Baseline and environment

- Platform core, German node and Portuguese overlay: AI-EFFECT `bfe655d6dc58b49dd1e7b09730083971fbf3d29b`
- Dutch node: `paulban/ai-effect-wp3` fork at `22fbb6eca71265a61bc1f0cee16b6d03f372d554`
- Portuguese TEF services: partner-supplied source at `7ba677f`, with the supplied integration changes, fingerprinted by the Portuguese workspace marker
- Environment: Windows 11, Windows PowerShell 5.1, Docker Engine 29.9.2 and Compose v5.6.1
- Execution: 27-28 November 2026, after the node-suite baseline reruns described in START-HERE.md step 1

Superseded runs are kept in the evidence root and are not results:

- the first security runs (`ERROR`, a CSV harness fault);
- the first Portuguese exchange run (one of four references checked, a quoting fault in the harness read);
- the 08:15 run of script 25 on 28 November, marked with `INVALID-RUN.txt` because the engine had not been restarted.

The harness was corrected and every affected test was rerun (see RELEASE-NOTES.md, v0.2).

## Security (element c)

| ID | Result | Evidence-based conclusion |
|---|---|---|
| SEC-01 | Findings recorded | 11 host ports are published on all interfaces (`0.0.0.0`): the orchestrator API `18000` and Redis `16379`, ClickHouse `8123`/`9000`, the three Portuguese TEF services, the three German services and the Dutch HAI session proxy. |
| SEC-02 | Defect confirmed | Authentication keys default to empty (`${KEY:-}`) in 8 places across 5 Compose files (core, German, and the three Dutch use cases). An unset variable switches the check off without warning. |
| SEC-03 | Findings recorded | The German `villas-node` service is declared `privileged: true`. No other privileged mode, host namespace or Docker socket mount was found. |
| SEC-04 | Findings recorded | No running image has a recorded registry digest; `latest` or floating tags are used for ClickHouse and the Dutch images. Builds resolve unpinned dependencies, so images are not reproducible. |
| SEC-05 | Findings recorded | Every inspected container runs as root (core 5, Germany 3, Portugal 3, Netherlands 2). |
| SEC-06 | Defect confirmed (Portugal) | The three Portuguese TEF control endpoints answer requests with no token or an invalid token with `422` (request validation), so they fail open: the TEF Compose file does not pass `SERVICE_API_KEY`. The orchestrator API and the three German endpoints answered `401`. The Dutch services publish no control port to the host, so they were not probed. |
| SEC-07 | Defect confirmed | Orchestrator Redis answers `PING` without a password and is published on `0.0.0.0:16379`. ClickHouse refused an unauthenticated query (`401`). |
| SEC-08 | Defect confirmed | Workflow service keys are stored in Redis with no expiry (1 of 1 at inspection). Values were not read. |

## Restoration and reboot (element h)

| ID | Result | Evidence-based conclusion |
|---|---|---|
| RES-01 | Defect confirmed | Restarting the three workers while a vendor task ran left the workflow `running` for the full 600 s: the in-flight task was neither resumed nor failed. |
| RES-02 | Pass | After an API restart the workflow stayed retrievable and completed with its own output; the API was ready in 4.8 s. |
| RES-03 | Pass | After a Redis restart the workflow kept its state and completed; Redis was ready in 7.7 s. |
| RES-04 | Pass, with caveat | Completed workflow state survived `up --force-recreate` of Redis. It survived only because Compose reattached Redis's anonymous `/data` volume; see the down/up result below. |
| RES-04b (manual) | Defect confirmed | A standard `docker compose down` then `up` of the orchestrator discarded all workflow state (458 Redis keys to 0); the completed workflow could no longer be retrieved. State lives only in an anonymous volume, which is orphaned rather than reattached. This was run by hand and recorded; it is not yet a scripted test. |
| RES-05 | Pass | All 7 node data volumes were backed up and restored with identical file manifests: Portugal 2 volumes (27.0 s node downtime), Germany 1 (7.5 s), Netherlands 4 (22.6 s). |
| RES-06 | Findings recorded | 4 of 16 running containers have no restart policy: the three German services and `tef-clickhouse`. |
| RES-07 | Findings recorded | A full host reboot was used as the restart (stronger than the planned Docker Desktop restart). The harness proved that every container restarted after the recorded state. 12 of 16 containers returned unattended; the 4 from RES-06 stayed down. The completed reference workflow was still retrievable and a new workflow completed. 6 of 7 volumes were byte-identical; the live ClickHouse volume kept 22,380 of 22,381 pre-restart files and continued to grow, as a running database does. |

## Third-party AI exchange (element g)

| ID | Result | Evidence-based conclusion |
|---|---|---|
| EXT-01 | Pass | The stand-in vendor was built from the platform templates, onboarded with the export generator and enforced its service key; the smoke workflow's output matched its input. |
| EXT-02 Portugal | Pass | 3 of 4 references (two HTTP CSV, one inline) reached the vendor with SHA-256 and size identical to the harness's independent read, and each produced its own model output. The vendor also consumed the fourth reference, but the harness could not read it independently, so it is recorded as blocked (see the name collision below). |
| EXT-02 Germany | Blocked | The German workflow fails without VILLASnode. The data provider's file reference points to a directory labelled `json`, which neither the harness nor the vendor could read. |
| EXT-02 Netherlands | Blocked | The Dutch synthesizer output is rejected at the shared DataReference format boundary (the known Dutch handoff defect, reproduced on `bfe655d`), so no reference reaches a third party. |
| EXT-03 | Pass, with observation | 6 overlapping vendor workflows over 3 rounds each produced their own output, with no data mixing. All workflows reused the same task IDs; same-ID tasks were serialised rather than mixed, which limits throughput but does not reproduce DK-REL-02 at template level. |
| EXT-04 | Pass | Unsupported protocol, missing file and malformed JSON all failed explicitly with no vendor output. |
| Cross-node naming | Defect confirmed | The Portuguese and Dutch nodes both register `synthetic-data` on the shared `ai-effect-services` network. The name resolved to Portugal 6 times and to the Netherlands 14 times in 20 lookups, so HTTP references to it are nondeterministic when both nodes run. |

## User interface and experience (element d)

UX-01 and UX-02 have not been run. They need 3 to 5 independent evaluators. The Dutch HAI interface is also blocked until its simulator image can be built (see the Dutch node release notes).

## Overall position

The supplementary run gives evidence for three proposal elements the September runs did not cover:

- **Backup and restore:** node volumes back up and restore with identical manifests.
- **API and Redis restarts:** the orchestrator recovers from both.
- **Third-party exchange:** a vendor built from the platform's templates receives node data byte for byte where the reference is readable.

It also confirms defects that block an unqualified security or resilience claim:

- fail-open TEF endpoints;
- authentication keys that silently default to empty;
- unauthenticated Redis with service keys that never expire;
- workflows that hang after a worker restart;
- orchestrator state lost on a standard down/up;
- the cross-node service-name collision.

These are bounded checks on a local Docker deployment. They do not establish penetration resistance, hosted-platform behaviour, hardware failure recovery or Task 3.4 scalability.
