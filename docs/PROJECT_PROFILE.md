# Project profile — 28 November 2026

HALO Control is a **single-host, local-first AI infrastructure control plane** for AMD Halo workstations. This public architecture edition contains re-authored documentation and synthetic examples, not the private implementation.

**Evidence scale:** 0 Missing · 1 Researched · 2 Canonicalized · 3 Specified · 4 Implemented · 5 Evaluated within a stated boundary · 6 Production proven.

| Dimension | Current evidence |
| --- | --- |
| Architecture | Headless control plane, separate compute plane, governed inference boundary and read-first operator interface |
| Current stage | Operator-supervised physical pilot on AMD Halo |
| Last sanitized sync | 28 November 2026 |
| External availability | No public production service or implementation |

## Capability maturity

| Capability | Evidence tier | Scope and constraint |
| --- | ---: | --- |
| Application identity and capability authorization | 5 | Evaluated locally; no external security audit |
| Model registry and deterministic routing | 5 | Multiple approved runtime definitions exercised on hardware |
| Local inference and runtime mediation | 5 | Both managed and external local runtime paths physically exercised |
| Admission control and occupancy awareness | 5 | Conservative shared admission; incomplete or uncertain observations cause refusal |
| Hardware and runtime observation | 5 | Evidence-aware resource and ownership status; unavailable measurements remain explicit |
| Managed runtime start, reuse and stop | 5 | Physically exercised in approved scenarios |
| Request attribution and recovery fencing | 5 | Bounded inference and regression cases; uncertain execution is not automatically replayed |
| Release validation and activation | 5 | Preflight, compiled smoke and controlled activation; rollback rehearsed in isolation |
| Reboot resilience | 5 | Headless reboot and approved runtime restoration physically exercised |
| Recovery points and test restore | 5 | Governed staging restore completed without altering live state; not a production restore |
| Coding workload integration | 5 | Optional HALO backend exercised through seven paired bounded tasks per backend; no silent fallback observed |
| Durable job queue and managed services | 5 | Prior isolated fault and recovery evaluation |
| PostgreSQL management | 4 | Implemented; comprehensive live-database requalification not established |
| General capacity-aware scheduling | 3 | Conservative gating only; no automatic eviction or adaptive multi-model scheduler |
| Sustained or external production operation | 0 | Not established |

## Latest evaluation

The private project's 28 November records report:

- 932 passing tests, 58/58 deterministic infrastructure scenarios, 9/9 local process-fault scenarios and 19/19 compiled-release smoke checks.
- Physical inference, runtime attribution, headless reboot recovery, controlled release activation and governed staging recovery.
- Seven paired coding tasks completed successfully on both direct and HALO-mediated paths. This small, controlled same-model comparison does not establish general coding-agent quality or performance superiority.

The sustained operator-use gate remains open. Tool calling through the mediated coding path remains experimental beyond the exercised cases. No automatic eviction, general concurrent inference scheduling or completed migration of all independent workloads is claimed.

The [22 November physical acceptance summary](PHYSICAL_ACCEPTANCE_2026-11-22.md) is retained as a historical baseline. The evidence above is project-maintained and has not been independently reproduced.

## Remaining gaps

Sustained load and habitual use; broader client qualification; independent evaluation and security review; full disaster recovery; multi-user and external production operation.

**Public boundary:** no private source, runtime configuration, exact policies, credentials, endpoints, host identifiers, operational records or personal data are distributed. Illustrative code and screenshots remain synthetic.
