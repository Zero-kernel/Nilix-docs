# The Future of Nilix — Short, Medium and Long Term

**Date:** 2026-12-22 (snapshot at about 14:30 UTC) — **Status:** proposal with maintainer decisions recorded in §11; not yet the plan of record
**Source baseline:** `main` @ `3f0c014c`, release v1.6.0
**Scope:** direction, priorities, effort and staffing. Component detail stays in the [roadmap](roadmap.md),
which is out of date; correcting it is work package S3 below.

## 1. Summary

**Nilix has closed most of the feature gap. Its next problem is trust.** In November the kernel
dispatched 103 Linux syscalls. Today every number in the reference x86_64 table has a dispatch arm, and
the project ships four ISOs with glibc, GNOME, KDE and Firefox. Over the same period, checking fell behind building:

- `main` is red, and nothing prevents a merge when CI has failed or never ran.
- The last 50 merged PRs had no review by a second person.
- 1.0.0 shipped while the project's own release gate still read "blocked".

**Recommendation:** freeze feature breadth for one quarter and spend it on verification. Then use 2027 to
publish evidence that outsiders can reproduce. Expand the architecture only where that evidence supports it.

| Horizon | Theme | One maintainer (likely) | Three people |
| --- | --- | --- | --- |
| **Short:** now to March 2027 | Make the current release trustworthy | 55 person-days, ends about mid-April | 118 person-days for all packages |
| **Medium:** April to December 2027 | Prove it, in public | 130 person-days, ends about January 2028 | about 300 person-days |
| **Long:** 2028 to 2029 | Reduce what must be trusted; earn real users | one track only | 506 to 963 person-days, by scope |

**One maintainer can do the core of this plan but not all of it.** The largest single improvement is a second
person who can review and block a merge.

## 2. Where Nilix stands

| Area | Strong | Weak |
| --- | --- | --- |
| Linux ABI | 386 Linux-numbered calls dispatched; about 359 do real work (upper bound) | Options, fields and semantics inside existing calls ([#468][468]–[#471][471]) |
| Security | All 9 critical and 41 of 51 high findings from [#430][430]–[#467][467] have a merged repair; one critical repair is only partial | About 315 of 318 medium and low findings are open; merged repairs are not independently verified |
| CI | Broad: hosted, QEMU, 32-vCPU, KVM Megatest | No green run on `main` since the v1.6.0 commit; nightly fuzzing failed 30 of 30 runs |
| Stress | 7 base profiles ran green in November | `stress-block`, `stress-cpu-16` and `smp-8-16` are red in the latest weekly run |
| Releases | Reproducibility, install and rollback checks | Packages are unsigned; no SBOM; 7 stable releases in 9 days; no support window |
| Structure | 25 crates, documented lock order | `kernel_core` is 314k lines; the lock-order checker covers 2 of 283 global locks |
| Hardware | Drivers for NVMe, AHCI, xHCI, e1000 | No recorded physical-machine test ([#261][261]) |
| Community | Active development | One main author; 135 release-asset downloads in total |

**The audit teaches three lessons.** Grouping its 60 critical and high findings by cause:

| Cause | Findings | What prevents the next one |
| --- | --- | --- |
| Unbounded work under a lock or with interrupts off | 14 | Work limits and latency tests, case by case |
| Resource use not charged to an owner | 14 | One shared ledger by user, namespace and cgroup (S7) |
| Spinlock held across a fault, sleep or callback | 11 | A lock checker that actually runs (S6) |
| One failure disables a shared service | 7 | Timeouts and fault-injection tests |
| Lifetime and identity races | 6 | Generation-checked handles |
| Missing authority or input check | 5 | Negative tests for each entry point |
| Unbounded kernel-stack recursion | 3 | Depth limits |

About 80% of all 378 findings sit in code that would stay in Ring 0 under the deprivileging proposal
([#424][424]). Moving services to user space cannot replace this repair work.

## 3. Direction: what Nilix should be known for

Booting a Linux desktop on an AI-assisted Rust kernel is no longer unusual.
[Rux](https://github.com/topkernel/Rux), [hk](https://github.com/jgarzik/hk) and
[Ferrite](https://github.com/lxe/ferrite) are all public.
[Asterinas](https://github.com/asterinas/asterinas) has more than 100 contributors, company sponsors and
published papers. Rux already publishes a [full LTP result](https://topkernel.github.io/Rux/en/testing/ltp.html)
(1,139 of 1,869). Competing on feature count is a losing race for a small team.

| Candidate direction | Fit | Verdict |
| --- | --- | --- |
| **Open, reproducible kernel-security testbed** | Uses what exists: audits, fuzzing, KVM gates, a public defect record | **Primary** |
| **MicroVM or cloud guest for one named workload** | Closest to today's tested environment; short device list | **Time-boxed experiment** (M4) |
| **Container host inside a VM** | Needs [#468][468], nftables and a real runc gate | **Second track** (chosen by the maintainer) |
| Desktop distribution | Good demonstration, but needs GPU, Wi-Fi and suspend | Showcase only |
| Laptop, KVM host, embedded | Very large driver or platform work | Not now |

## 4. How to read the estimates

- **Person-day:** one focused day of an experienced kernel engineer, including tests and review. Ranges are
  low / likely / high. They are engineering judgement, not measured velocity.
- **AI agents:** they shorten drafting, not verification. On 22 December, 36 audit PRs merged in about four hours
  without a second reviewer. No discount is applied, because review and qualification are the limit.
- **Capacity:** 4 focused days a week at 85% availability. One person provides 48 days to 31 March 2027, 134 more
  in 2027, and 355 in 2028–2029. The three-person case is cut by 25% in 2027 for onboarding.
- **Dates are planning targets.** The recorded policy is "capability milestones, no calendar commitments".
  Exit criteria decide completion, not dates.

## 5. Short term — now to March 2027: make it trustworthy

| ID | Work | Person-days | Role | Done when |
| --- | --- | --- | --- | --- |
| **S1** | **Green `main` and a real merge gate.** Fix the hosted test-count pin (601 expected, 602 run), isolate tests that share global state, require the CI result, run CI on every PR base, stop cancelling `main` runs | 6 / 10 / 16 | CI | 14 days of green `main`; a failing PR cannot merge |
| **S2** | **Close the critical and high findings.** Land the 10 high findings without a merged repair, finish the partial critical one, and re-check all 53 merged repairs against the original finding | 14 / 23 / 38 | Kernel + two review agents | Every critical and high finding has two agent verdicts and a regression test |
| **S3** | **Tell the truth in docs and releases.** Refresh the roadmap, security status and gap analysis; sign packages; add an SBOM; publish only from a green commit; define support for 1.6.x | 5 / 8 / 12 | Maintainer | No public page contradicts the code; signatures verify |
| **S4** | **Small user-visible bugs:** socket options that break Go DNS ([#471][471]) and missing PAM files ([#472][472]) | 2.5 / 4 / 8 | Kernel + distro | `gh`, `su` and `passwd` work in the release image |
| **S5** | **Repair the weekly lanes:** the three red stress/SMP lanes and conformance, which should then block | 5 / 10 / 18 | Kernel + CI | Four consecutive green weekly runs |
| | **Core total** | **32.5 / 55 / 92** | | |
| S6 | Move the lock checker to a leaf crate, re-derive its levels, add a CI boot with it enabled | 8 / 12 / 20 | Kernel | The checker runs on every PR |
| S7 | One shared resource ledger, replacing per-subsystem budgets | 10 / 16 / 28 | Kernel | Network, IPC and DRM charge through it |
| S8 | User namespaces, ptrace and procfs ([#468][468], [#469][469], [#470][470]) | 17 / 28 / 49 | Kernel | `bwrap`, `strace` and `gdb` pass a gate |
| S9 | Put the OCI gate and a real runc run in CI | 4 / 7 / 12 | CI | Both block merges |
| | **All packages** | **71.5 / 118 / 201** | | |

Privately reported findings are tracked separately. They are not in the counts or in the S2 estimate.

**Order:** S1 first, because every later result depends on it. S2 and S5 follow, then S3 and S4.

**Release target:** 1.7, about mid-April 2027, containing no new subsystem. After that, one minor release a
quarter and patch releases for fixes.

## 6. Medium term — April to December 2027: prove it

| ID | Work | Person-days | Role | Done when |
| --- | --- | --- | --- | --- |
| **M1** | **Medium and low audit backlog.** Security-relevant items first; record an explicit decision for each one not fixed | 40 / 60 / 95 | Kernel | No untriaged finding; every accepted risk has a reason |
| **M2** | **Public conformance results.** LTP with the full denominator, xfstests, kselftest, and the same tests on Linux | 15 / 25 / 45 | Test | A results page generated by CI, including failures |
| **M3** | **Real syscall fuzzing.** Coverage-guided, wide syscall grammar, saved corpus, automatic reproducers | 20 / 30 / 40 + a host | Security | 30 nights in a row; each crash has a reproducer |
| **M4** | **MicroVM spike.** Direct boot, kvm-clock, virtio rng and balloon, for one named workload | 10 / 15 / 20 (hard stop at 20) | Platform | Go/no-go on boot time, memory and one user's interest |
| | **Core total** | **85 / 130 / 200** | | |
| M5 | Container host: nftables sets and NAT, cgroup device program, then containerd | 30 / 50 / 85 | Network | An unmodified containerd test passes in CI |
| M6 | Split `kernel_core`: move `SyscallError` down, lift `syscall/` into its own crate, break up `process.rs` | 35 / 60 / 105 | Architect | `syscall/` builds as a crate above `kernel_core` |
| M7 | Extend the lock checker to all global locks; allow undocumented `unsafe` only to fall | 23 / 37 / 60 | Kernel | All 283 covered; the count is enforced in CI |
| M8 | DMA containment: per-device IOMMU domains, xHCI and virtio under VT-d ([#425][425], [#427][427]) | 56 / 91 / 156 | Devices | One device cannot reach another's buffers |
| M9 | First physical machines ([#261][261]): one Intel desktop, one server with remote console | 30 / 50 / 90 + hardware | Devices | The published test matrix passes on both |
| M10 | Fuzz the image parsers, then pilot one read-only user-space ISO9660 service ([#426][426]) | 19 / 32 / 57 | Storage | A malformed ISO stops only the service |
| M11 | Move network protocol code to a crate without `unsafe`, with stateful fuzzing | 10 / 18 / 30 | Network | Runs in CI without a panic |
| M12 | Finish the microVM guest | 15 / 25 / 50 | Platform | Only if M4 says go |

**Three people in 2027:** S6–S9, M1–M4, M5 and M6 total 303 likely person-days against a capacity of about 301.
M7–M12 (253 days) move to 2028. The maintainer chose containers (M5) over DMA containment (M8) for 2027.

**Container path, in order:**

1. Socket options ([#471][471], in S4), because Docker, containerd and runc are written in Go.
2. procfs and sysctl entries ([#470][470]), then user namespaces ([#468][468]), both in S8.
3. The OCI gate and a real runc run in CI (S9).
4. nftables sets and NAT, the cgroup device program, then containerd (M5).

Steps 1–3 repair or test existing features, so they fit inside a feature freeze. Step 4 adds features and starts after 1.7.

**If there is still only one person,** M5 does not fit in 2027. One option is to replace the microVM spike (M4, 15 days) with
steps 2 and 3 (about 27 days). That moves the likely finish from early January to about the start of February 2028.

**Performance:** the first CI measurements suggest where to look. Against the host Linux on the same runner, `getpid`
takes about 3.5 times as long, a saturated wakeup 3.8 times, and Unix-socket throughput is about 0.28 times.
These compare a guest with its host on shared machines, so they are indicative only. M9 provides the first stable baseline.

## 7. Long term — 2028 to 2029: trust less code, earn users

| ID | Work | Person-days | Condition |
| --- | --- | --- | --- |
| L1 | Asynchronous block layer and ext4 hardening with crash-ordering tests | 47 / 78 / 135 | None; the most useful long-term item |
| L2 | Capacity: beyond 64 CPUs, 64 GiB RAM and 4,096 TCP connections | 40 / 70 / 120 | A workload that reaches the limit |
| L3 | Formally check a small core, starting with page-frame ownership | 40 / 80 / 160 | M6 finished; ideally a university partner |
| L4 | Server image with unmodified systemd and cloud-init | 15 / 25 / 45 | M5 finished |
| L5 | Second wave of user-space drivers and services ([#427][427], [#428][428]) | 151 / 257 / 451 | M10 shows acceptable cost and clean recovery |
| L6 | Second architecture | 120 / 200 / 350 (low confidence) | M6 finished and at least four people |

With the 253 days carried from 2027, L1–L4 total 506 likely person-days, L1–L5 763, and everything 963. Three
people provide up to 1,065. One person provides 355 and should choose a single track: L1, then L3.

**Also in this period:** commission one external security audit, and offer a long-term support branch only when two people can maintain it.

## 8. What not to do

- **Do not move the root disk, root ext4 or the whole network stack to user space.** The estimates are 150–450 and
  300–1,000 person-days, the benefit is low, and a dead root service cannot be recovered. This agrees with the
  current verdicts in [#428][428] and [#429][429].
- **Do not start** Wi-Fi, native GPU, Btrfs/XFS, a KVM host or production livepatch in 2027.
- **Do not use** syscall counts, line counts or release counts as progress measures.
- **Do not add** another per-subsystem resource budget before S7 is designed.

## 9. People, funding and external dates

| Role | When | Share |
| --- | --- | --- |
| Maintainer and release owner | Now | Full time |
| **Independent reviewer (security or kernel)** | **By March 2027** | 1–2 days a week |
| CI and test engineer | April 2027 | Half to full time |
| Storage/devices or network engineer | July 2027 | Full time, by chosen track |
| Fourth engineer | 2028 | Needed for L5 or L6 |

| Opportunity | Date | Advice |
| --- | --- | --- |
| [NLnet Restack](https://nlnet.nl/restack/), first grant €5,000–50,000 | 3 January 2027, 12:00 CET | Too soon to prepare well; aim for a later call. It expects a [European dimension](https://nlnet.nl/restack/eligibility/). The [archived AI policy](https://nlnet.nl/foundation/policies/generativeAI/archive/) refuses payment for purely AI-generated work and asks for prompt logs; check the current version |
| [Google Summer of Code](https://opensource.googleblog.com/2026/12/collaborate-code-create-gsoc-2027-is-here.html) | Organisations: 18 January to 2 February 2027 | It asks for a community at least 1.5 years old, which this repository reaches in March 2027. Prepare for 2028 |
| University or research partner | Any time after M2 | Best match for L3 and the testbed direction |

Write an AI-use policy in the short term: human sign-off, disclosure and provenance. Funders and contributors now ask for one.

## 10. Risks

| Risk | Early sign | Response |
| --- | --- | --- |
| Speed keeps outrunning review | PRs merged within minutes, or without CI | S1 enforces the gate; limit open repair PRs |
| Fixes introduce new defects | Same-day follow-up fixes (3 of 33 so far) | Independent re-check in S2 |
| One maintainer is a single point of failure | No reviewer by March | Cut to core packages; do not start extra tracks |
| Refactoring conflicts with repairs | Repeated conflicts in `process.rs` | Start M6 only after S2 and most of M1 |
| Claims exceed evidence | Docs and code disagree again | Generate status numbers from CI |

## 11. Maintainer decisions

| # | Topic | State | Outcome |
| --- | --- | --- | --- |
| 1 | Release gate | **Decided 2026-12-22** | Replace the "three clean audit rounds" rule with measurable conditions |
| 2 | Feature freeze until 1.7 | **Decided 2026-12-22** | Yes. The rules are below |
| 3 | Second track for 2027 | **Decided 2026-12-22** | Containers (M5) before DMA containment (M8) |
| 4 | Main direction | Open | *Recommendation:* the security testbed, with the microVM as a time-boxed experiment |
| 5 | User-space Linux personality | Open | The old roadmap plans it and [#424][424] rejects it. *Recommendation:* drop it |

### Release conditions

The old rule had a recorded streak of 0/3 when 1.0.0 shipped, and [#65][65] was closed without a recorded waiver.
The maintainer replaced it on 2026-12-22 with six conditions. A stable release needs all of them:

1. No open critical or high finding in the scope the release claims.
2. Every critical or high repair re-checked against its original finding by two different agents.
   Proposed working rules:
   - Neither agent wrote the repair. Use two different models where possible, because one model tends to repeat its own mistakes.
   - Each starts from the original finding and the code, without the author's reasoning or the other agent's verdict.
   - Both must pass it, and each names the test or code path that proves the fix. If they disagree, the maintainer decides.
   - Both verdicts are recorded on the issue or PR.
3. A completed green CI run on the exact release commit.
4. Four consecutive green weekly extended runs, including all seven stress profiles and the 16-vCPU lanes.
5. Fourteen consecutive green nights of fuzzing.
6. Signed release files, and release notes that list known limits.

A waiver must be written in the release notes with its reason.

### What the freeze means

- **Allowed:** repairs, tests, CI, documentation, and corrections to calls that already exist.
- **Not allowed:** new subsystems, drivers, filesystems or desktop features.
- **Ends:** when 1.7 meets the six release conditions.

## 12. First two weeks

1. Correct the test-count pin and get one green `main` run.
2. Require the CI result in the `main` ruleset and stop cancelling `main` runs.
3. Confirm that nightly fuzzing recovers after PR #491.
4. Review and land draft PRs #511, #512 and #513.
5. Correct the README's "signed" package statement, or configure the signing key.
6. Fix [#472][472] and the socket options in [#471][471].
7. Move the decisions in §11 into the plan of record. The gate in [roadmap.md](roadmap.md) §8 already has them.

## 13. Evidence and limits

- **Read directly:** source on `main`, GitHub issues, PRs, workflow runs and releases, and public project pages. Nothing was built or booted for this document.
- **Scripted counts:** syscall arms, audit totals, line and lock counts. The reference table is `linux-raw-sys` 0.12.1.
- **Judgement:** effort, root-cause grouping, the moved/retained split and the market view.
- **Not checked:** desktop application behaviour, and whether each merged repair fully removes its defect.
- **Moving target:** repairs were still landing while this was written, so counts will change.

[65]: https://github.com/Zero-kernel/Nilix/issues/65
[261]: https://github.com/Zero-kernel/Nilix/issues/261
[424]: https://github.com/Zero-kernel/Nilix/issues/424
[425]: https://github.com/Zero-kernel/Nilix/issues/425
[426]: https://github.com/Zero-kernel/Nilix/issues/426
[427]: https://github.com/Zero-kernel/Nilix/issues/427
[428]: https://github.com/Zero-kernel/Nilix/issues/428
[429]: https://github.com/Zero-kernel/Nilix/issues/429
[430]: https://github.com/Zero-kernel/Nilix/issues/430
[467]: https://github.com/Zero-kernel/Nilix/issues/467
[468]: https://github.com/Zero-kernel/Nilix/issues/468
[469]: https://github.com/Zero-kernel/Nilix/issues/469
[470]: https://github.com/Zero-kernel/Nilix/issues/470
[471]: https://github.com/Zero-kernel/Nilix/issues/471
[472]: https://github.com/Zero-kernel/Nilix/issues/472
