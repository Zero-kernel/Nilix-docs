# Nilix Documentation

Start with the current capability and execution records. Older overview,
audit and completion documents are dated evidence and can describe superseded
implementations; a historical COMPLETE heading is not a current product claim.

## Current entrypoints

| Need | Document |
| --- | --- |
| Short-, medium-, and long-term direction & release gate | [Future roadmap (2026-12-22)](future-roadmap-2026-12-22.md) — direction, priorities, effort estimates, maintainer decisions and release conditions |
| What the kernel can do and what is missing | [Roadmap](roadmap.md) — all 25 kernel libraries, component capabilities, Linux gaps, trust boundaries and release conditions |
| How far the kernel is from Linux | [Linux gap analysis](linux-gap-analysis-2026-11-01.md) — syscall census, capacity limits, per-subsystem gaps and later milestones |
| Priorities, dependencies and implementation handoff | [Current nextplan](next-phase-plan.md) — v16.14 of the September 13 rollover; both KSA and older open queues |
| Execution paths and crate graph | [Architecture](architecture.md); capability availability is governed by the roadmap |
| Run tests and read reports | [CI/testing guide](ci-testing.md), [quality gates](quality-gates.md), [scripts](https://github.com/Zero-kernel/Nilix/blob/main/scripts/README.md) |
| Audit acceptance vs release readiness | [Security status](security-audit-status.md) |
| Supported VT-d/platform modes | [VT-d matrix](vtd-support-matrix.md) |
| Experimental livepatch limits | [Livepatch support](livepatch-support.md) |
| Recent changes | [Commit history](https://github.com/Zero-kernel/Nilix/commits/main/) |

## Current state

The kernel runs static Ring-3/musl programs and has substantial MM/process/VFS/
network/SMP/security infrastructure. KSA-001..020 are accepted within their
rubrics, and the QEMU EDU slice is accepted. Physical VT-d, full KPTI, compiler
retpoline and production livepatch remain unqualified or unsupported.

**1.0-Preview is blocked.** R186-4 strict qualification, historical review lineage,
all-seven stress acceptance and strict profile/full-audit conditions remain;
the recorded clean-audit streak is 0/3. The roadmap and nextplan keep current
counts and evidence limits together.

## Architecture and subsystem references

- [Readable architecture](architecture.md): composition, layering, boot, syscall
  and component paths.
- [Current design records](https://github.com/Zero-kernel/Nilix-docs-private/blob/main/design/README.md): item-specific invariants,
  decisions, current-source amendments and acceptance oracles.
- Historical references: [overview/architecture/ARCHITECTURE.md](overview/architecture/ARCHITECTURE.md),
  [overview/02-architecture/subsystems/](overview/02-architecture/subsystems/)
  and [design/](design/). These are dated maintainer archives.

## Audit, repair and plan history

| Collection | Purpose |
| --- | --- |
| [Audits](https://github.com/Zero-kernel/Nilix-docs-private/tree/main/audits) | Dated original findings, including KSA-2026-09-06 |
| [Fixes](https://github.com/Zero-kernel/Nilix-docs-private/tree/main/fixes) | Repair ledgers, source/evidence handoffs and scoped reviews |
| [Review-fix](https://github.com/Zero-kernel/Nilix-docs-private/tree/main/reviewfix) | Independent verdicts and repair acceptance |
| [Nextplan archive](https://github.com/Zero-kernel/Nilix-docs-private/tree/main/nextplan) | Full rollovers and historical status addenda |
| [Standalone security records](security/) | R188 and other standalone investigations |
| [Remediation archive](https://github.com/Zero-kernel/Nilix-docs-private/tree/main/remediation) | Historical debt inventories |
| [Testing archive](overview/testing/) | Older test expansion/coverage design |
| [IRQ-safety archive](overview/06-security/safety/) | IRQ/locking and primitive migration references |
| [Fuzz investigations](fuzz/) | Historical crash triage and filesystem evidence |

The [security status and source ledger](security-audit-status.md#record-provenance)
summarize the September 11 software acceptance and September 12 QEMU device
evidence, retaining the original record identities. Archive indexes can be
public even when their underlying audit artifacts are not.

## Repository layout

This tree is [Nilix-docs](https://github.com/Zero-kernel/Nilix-docs), checked
out at `docs/` in [Nilix](https://github.com/Zero-kernel/Nilix). Audits,
repairs, review-fix verdicts, plans and design records live in the private
[Nilix-docs-private](https://github.com/Zero-kernel/Nilix-docs-private)
repository at `review/`, with older overview audit/report material under
`review/legacy-overview/` and the draft PO-RES proofs under
`review/legacy-design/`. A recursive clone skips `review/`; maintainers with
access enable it once per clone:

```sh
git -C docs config submodule.review.update checkout
git -C docs submodule update --init review
```

A change to `review/` is committed there first, then its pointer in this
repository, then the `docs` pointer in Nilix.

## Maintaining these documents

Use one current capability inventory (roadmap) and one complete dated nextplan.
Keep README/README_zh summaries aligned with them. Preserve source/evidence
links, rejected or deferred capability boundaries and every open plan item.
Use meaningful component/test evidence rather than file counts or lifetime
audit totals as a maturity score.

Documentation-only updates require link/reference and consistency checks.
Remote synchronization applies at relevant validation/handoff boundaries under
the local project contract; it is not a per-edit dual-write rule.
Commit/push follows user authorization.

## Contributor entrypoints

[CONTRIBUTING](https://github.com/Zero-kernel/Nilix/blob/main/CONTRIBUTING.md) · [GOVERNANCE](https://github.com/Zero-kernel/Nilix/blob/main/GOVERNANCE.md) ·
[SUPPORT](https://github.com/Zero-kernel/Nilix/blob/main/SUPPORT.md) · [SECURITY](https://github.com/Zero-kernel/Nilix/blob/main/SECURITY.md) · [README](https://github.com/Zero-kernel/Nilix/blob/main/README.md)
