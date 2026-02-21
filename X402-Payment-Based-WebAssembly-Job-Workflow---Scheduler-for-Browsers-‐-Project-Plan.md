## 1. Project Overview
The goal of this project is to implement a payment based workflow execution system using the X402 protocol. Jobs defined in a workflow will be scheduled by the server, and available jobs will be sent to remote user browsers as WebAssembly files when users visit the website and choose to perform work. Users will receive instant payments via X402 for running these jobs and proving their work. Various scheduling strategies including replicated job execution will be implemented.

## 2. Project Objectives
- Build a workflow scheduler for DAG-based tasks.
- Support replicated execution.
- Integrate x402 payment verification and settlement
- Provide a browser worker client and monitoring interface.
- Deliver documented, tested and maintainable software.

## 3. Deliverables and Milestones

* Note: Weekly targets can change slightly in future.

| Week | Date Range (2026) | Targets | Milestone |
|---|---|---|---|
| 1 | Feb 9 - Feb 15 | Research on blockchains and X402 protocol, determining the project scope, workflow JSON structure | MS1 |
| 2 | Feb 16 - Feb 22 | In-memory job queue, assignment lifecycle, worker heartbeat, basic REST skeleton | MS1 |
| 3 | Feb 23 - Mar 1 | Web page, wallet-based worker identity, pull-execute-submit cycle, Web Worker WASM runner | MS1 |
| 4 | Mar 2 - Mar 8 | DAG validation + topological activation, startup workflow bootstrap, dependency output passing | MS1 |
| 5 | Mar 9 - Mar 15 | Create/list/load workflow endpoints, server-side validation for node schema and dependencies | MS1 |
| 6 | Mar 16 - Mar 22 | PostgreSQL schema + migrations (jobs, assignments, results, payments), repository interfaces | MS1 |
| 7 | Mar 23 - Mar 29 | Store/recover assignments/results/payments in DB, restart-safe processing | MS1 |
| 8 | Mar 30 - Apr 5 | Quorum finalization edge-case handling, deterministic result signature normalization | **MS1 Due: Mar 30** |
| 9 | Apr 6 - Apr 12 | Midterm demo build, bug fixes, tagged release `v0.5.0-midterm` | MS2 |
| 10 | Apr 13 - Apr 19 | Real time panel to see schedulers in action | MS2 |
| 11 | Apr 20 - Apr 26 | May be: worker reliability scoring, smarter assignment policies | MS2 |
| 12 | Apr 27 - May 3 | Configurable replication modes (fixed N, critical-node replication) | MS2 |
| 13 | May 4 - May 10 | Background payment worker, retry/backoff, idempotent settlement flow | MS2 |
| 14 | May 11 - May 17 | Unit tests for engine/workflow/payment modules, integration API tests | MS2 |
| 15 | May 18 - May 24 | Load tests, timeout tuning, bottleneck fixes, final stability patch set | MS2 |
| 16 | May 25 - May 31 | Final tagged release `v1.0.0-final`, demo-ready deployment package, final controls and final report | MS2 |
| 17 | Jun 1 - Jun 7 | In case of problems | **MS2 Due: Jun 11** |

### Milestones
- **MS1 - Midterm Report:** March 30, 2026
- **MS2 - Final Report & Poster Presentation:** June 11, 2026

