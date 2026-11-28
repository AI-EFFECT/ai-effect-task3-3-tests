# Supplementary package release notes

## v0.2 - 28 November 2026 (first execution)

First full run on the frozen baselines, 27-28 November 2026. Results are in [TEST-RESULTS-SUMMARY.md](TEST-RESULTS-SUMMARY.md).

Harness corrections made during the run. Every affected test was rerun, and the faulty runs are kept as superseded evidence:

- `Save-T33Csv` enumerates rows instead of wrapping a generic list in `@()`. The old form failed with "Argument types do not match" on Windows PowerShell 5.1, which turned the first security runs into `ERROR`.
- Script 30's independent reads use `sh -c` commands without embedded double quotes, plus `set -f`. Windows PowerShell 5.1 does not escape double quotes in native arguments, so the first Portuguese exchange run could check only one of its four references.
- Script 24 records each container's `StartedAt`. Script 25 now returns `BLOCKED` unless every container recorded as running has started again since script 24. Without this check, a run in which no restart happened was judged as if one had.
- Script 25 treats a volume written by a container that was running before the restart (a database, for example) as live. It records how many pre-restart files survived instead of demanding byte identity. Idle volumes must still be identical. Previously the growing ClickHouse volume produced a false defect.
- Script 99 labels any evidence folder that contains `INVALID-RUN.txt` as superseded in the evidence index.

Procedure notes:

- A full host reboot is an acceptable restart for RES-07 and is stronger than a Docker Desktop restart. Script 25 proves either one happened.
- Restart Docker Desktop from its own window, tray icon or Start menu. Do not start it from a shell hosted inside a packaged (MSIX) desktop app: that app's file-system virtualisation redirects Docker's AppData writes, settings renames fail and the backend crashes on start.
- The orchestrator down/up check (RES-04b) was run by hand on 27 November and recorded. A scripted switch for script 22 is still to be added.

Not yet run: UX-01 and UX-02, which need 3 to 5 evaluators.

## v0.1 - 27 November 2026 (pre-release, not yet executed)

- Added the cross-node supplementary package for the Task 3.3 elements the September closure runs did not cover:
    - security: SEC-01 to SEC-08;
    - restoration and reboot: RES-01 to RES-07;
    - third-party AI exchange: EXT-01 to EXT-04;
    - user interface and experience: UX-01 and UX-02.
- Baselines:
    - German, Portuguese and platform core at AI-EFFECT `bfe655d6dc58b49dd1e7b09730083971fbf3d29b`;
    - Dutch node at fork commit `22fbb6eca71265a61bc1f0cee16b6d03f372d554`.
- Added a stand-in third-party vendor, built at run time from the platform's sequential and concurrent templates and common library. The provenance hashes of the copied template files are recorded in the vendor workspace marker.
- Added the `ERROR` result label for harness failures.
- Validation so far:
    - all scripts pass the Windows PowerShell 5.1 parser;
    - the vendor services were exercised in memory against the platform's template handlers;
    - the probe answered 401 for missing and invalid tokens and 422 for a valid one;
    - invalid references failed explicitly;
    - two tasks with the same ID collided in the concurrent template, the mechanism behind DK-REL-02.
- Partner-dependent elements remain BLOCKED with release conditions: MIM compatibility (DTU), VILLASnode (RWTH) and the Portuguese legacy sidecar (INESC TEC).
