# kelir independent turn audit
## Identity and pins
- Receipt contract: proposal-gate
- Original repository: adhikasp/kelir
- Original HEAD: 072067cea30e88e2f21e2201c8c3d862e716923c
- Observed at: 2026-12-02
- Accepted Index assessment: https://github.com/opensiro/vsm-harness-index/blob/790a0237f4e95e700654a6dd122ea00b7879a599/assessments/ke/kelir.md
- Accepted assessment blob SHA: c6939764c1c3241975665d9cba944ea110f471e0
- Accepted review ref: 678662989001d8529419ef04e699bec5c821a142
- Accepted reviewed at: 2026-11-29
- Profile / Skills: 0.2.4 / 0.3.8, 3 days old
- System in focus: installed root and native descendant tree; optional trusted gates
- Accepted VSM vector: S1=A · S2=— · S3=A(P) · S3*=— · S4=— · S5=—
- Target transition: S3*=— -> S3*=C
- Proposed C construction: Opt-in audit-specific turn_end contract: separate developer-composed reviewer reads independently selected evidence, returns accept/challenge/unavailable bound to candidate/evidence digest. Challenge feeds existing steering, new candidate requires fresh audit; failed/stale/exhausted verdict explicitly unresolved. Ordinary gates unchanged when disabled; no sandbox guarantee.
- C sufficiency falsifier: Existing complete independent audit constructor, worker-owned verdict, stale acceptance or no corrective feedback refutes design.
## Rights and authority
MIT [LICENSE-MIT](https://github.com/adhikasp/kelir/blob/072067cea30e88e2f21e2201c8c3d862e716923c/LICENSE-MIT); [CONTRIBUTING.md](https://github.com/adhikasp/kelir/blob/072067cea30e88e2f21e2201c8c3d862e716923c/CONTRIBUTING.md) spec-first, feature boundary, cross-platform, footprint, tests/docs/scrub. No separate CLA/DCO file found in bounded tracked-path check. No public consent. New bootstrap PAUSE/DORMANT absent separate ALLOW.
## Existing work / overlap
Native turn_end deny/steer, fail-open errors, once-per-turn generic veto, log and trusted config: [docs/reference/gates.md](https://github.com/adhikasp/kelir/blob/072067cea30e88e2f21e2201c8c3d862e716923c/docs/reference/gates.md); built-ins hint/timebox, brief copies context. Open Issues/PRs empty; merged PR #2 timebox and #11 request compaction, bounded historical diff review.
## Parallel contribution-on-top review
- Evaluation object: independent completion audit at deployed turn boundary
- Existing-work overlap: Native turn_end deny/steer, fail-open errors, once-per-turn generic veto, log and trusted config: [docs/reference/gates.md](https://github.com/adhikasp/kelir/blob/072067cea30e88e2f21e2201c8c3d862e716923c/docs/reference/gates.md); built-ins hint/timebox, brief copies context. Open Issues/PRs empty; merged PR #2 timebox and #11 request compaction, bounded historical diff review.
- Our on-top contribution: Opt-in audit-specific turn_end contract: separate developer-composed reviewer reads independently selected evidence, returns accept/challenge/unavailable bound to candidate/evidence digest. Challenge feeds existing steering, new candidate requires fresh audit; failed/stale/exhausted verdict explicitly unresolved. Ordinary gates unchanged when disabled; no sandbox guarantee.
- Incremental benefit: HYPOTHETICAL traceable independent acceptance/challenge/unresolved.
- Decision scope: proposed S3* only, not product adoption or regrade.
## Function ownership
- Repository-wide source map: Installed CLI/TUI/headless/channel root and native children; model/provider, events/resume, IPC, gates, sources/skills, trust, examples and tests/CI. [README.md](https://github.com/adhikasp/kelir/blob/072067cea30e88e2f21e2201c8c3d862e716923c/README.md), [docs/reference/children.md](https://github.com/adhikasp/kelir/blob/072067cea30e88e2f21e2201c8c3d862e716923c/docs/reference/children.md); adjacent development reviews/CI excluded.
- S1 disposition: A; Model-directed turn/tool loop; NO_TARGET: already A; [src/core/session/turnloop.rs](https://github.com/adhikasp/kelir/blob/072067cea30e88e2f21e2201c8c3d862e716923c/src/core/session/turnloop.rs)
- S2 disposition: —; Child caps/provider limits; DEFER: new inter-child conflict protocol broadens scope; [src/features/children/mod.rs](https://github.com/adhikasp/kelir/blob/072067cea30e88e2f21e2201c8c3d862e716923c/src/features/children/mod.rs)
- S3 disposition: A(P); Root child start/kill and human steering; NO_TARGET: already A(P); [src/features/children/cli.rs](https://github.com/adhikasp/kelir/blob/072067cea30e88e2f21e2201c8c3d862e716923c/src/features/children/cli.rs)
- S3* disposition: —; Generic gates/observe; example checks hedges/tool count, not independent evidence; P0: independent audit contract; [examples/gates/verify_before_claim.py](https://github.com/adhikasp/kelir/blob/072067cea30e88e2f21e2201c8c3d862e716923c/examples/gates/verify_before_claim.py)
- S4 disposition: —; Model switch, not future adaptation loop; DEFER: broader prospective state; [src/features/models.rs](https://github.com/adhikasp/kelir/blob/072067cea30e88e2f21e2201c8c3d862e716923c/src/features/models.rs)
- S5 disposition: —; User-owned trust/config; NO_TARGET: preserve parent rights; [src/sys/trust.rs](https://github.com/adhikasp/kelir/blob/072067cea30e88e2f21e2201c8c3d862e716923c/src/sys/trust.rs)
## Capability priority
- Priority rationale: S3* reuses gate/log/steering. S2 needs new inter-child protocol, S4 broader prospective state, S5 user-reserved, S1/S3 already autonomous.
- P0: independent opt-in audit constructor
- P1 dependencies: spec, trust, receipt, bounded feedback, tests/docs
- P2 optional: NONE
## Implementation options
- Scenario basis: HYPOTHETICAL
- Proposal-stage decision: GO
- Research disposition: NEEDS_EVIDENCE
- Proposed validation: Worker falsely claims tests passed; independent failing evidence yields challenge, correction, new digest and accepted receipt. Missing/untrusted reviewer, stale digest, timeout or exhaustion never becomes verified; disabled baseline unchanged.
- Validation state: NOT_RUN
- Proposal falsifier: Existing complete independent audit constructor, worker-owned verdict, stale acceptance or no corrective feedback refutes design.
## Specification and domain alternatives
Native gates first; no separate Profile/Skills correction; optional MIT research fork under owner control.
## Cost experiment
- Cost status: NOT_MEASURED
Matched external script vs constructor; compare false accept, effort, audit calls and maintenance.
## Delivery and publication
- Result: PLAN_ONLY
- External issue: DRAFT — NOT PUBLISHED
No product changes or tests.
