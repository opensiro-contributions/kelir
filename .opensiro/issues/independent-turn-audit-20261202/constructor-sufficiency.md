# kelir — source-native C-construction technical contract
**Canonical storage:** opensiro-contributions/kelir@opensiro/meta:.opensiro/issues/independent-turn-audit-20261202/constructor-sufficiency.md
**Level 1 / Human decision Issue:** [issue.md](issue.md)
**Canonical decision receipt:** [roadmap.md](roadmap.md)
**Stage:** PLAN_ONLY · **DRAFT — NOT PUBLISHED** · NOT_RUN
## 1. Function-specific construction boundary and methodology checks
**Source and mode boundary:** HEAD 072067cea30e88e2f21e2201c8c3d862e716923c; Installed CLI/TUI/headless/channel root and native children; model/provider, events/resume, IPC, gates, sources/skills, trust, examples and tests/CI. [README.md](https://github.com/adhikasp/kelir/blob/072067cea30e88e2f21e2201c8c3d862e716923c/README.md), [docs/reference/children.md](https://github.com/adhikasp/kelir/blob/072067cea30e88e2f21e2201c8c3d862e716923c/docs/reference/children.md); adjacent development reviews/CI excluded.
**Target transition:** S3*=— -> S3*=C
**Six-function dependencies (S1/S2/S3/S3*/S4/S5):** S1 worker acts, S3 root controls children; preserve S2/S4 scope and parent trust. See receipt dispositions.
**Function witness:** Separate reviewer challenges claim against independent evidence, root receives feedback and re-audits new candidate.
**Counterfactual owner test:** Without reviewer, no independent judgment.
**Possible methodological negative control:** Thin-core intent; generic gates alone insufficient; equivalent shipped audit refutes.
**Contributor / maintainer priorities:** NOT_STATED.
## 2. Source-pinned baseline and parallel native Track A / on-top Track B
**Original native workflow:** Native turn_end deny/steer, fail-open errors, once-per-turn generic veto, log and trusted config: [docs/reference/gates.md](https://github.com/adhikasp/kelir/blob/072067cea30e88e2f21e2201c8c3d862e716923c/docs/reference/gates.md); built-ins hint/timebox, brief copies context. Open Issues/PRs empty; merged PR #2 timebox and #11 request compaction, reviewed relevant merged PR #2/#11 turn/gate diff; no equivalent audit contract found.
**Closest existing solution:** Manual reviewer and gate script; verify_before_claim checks hedges, not correctness.
**Relevant original Issues/PRs:** Open lists empty; [PR #2](https://github.com/adhikasp/kelir/pull/2) timebox, [PR #11](https://github.com/adhikasp/kelir/pull/11) compaction, merged; bounded review.
| Required link | Track A | Track B | Falsifier |
| --- | --- | --- | --- |
| Verdict | gate/log | separate reviewer/digest | worker chooses |
| Feedback | deny | re-audit, unresolved | no corrective turn |
**On-top distinctness:** Existing complete independent audit constructor, worker-owned verdict, stale acceptance or no corrective feedback refutes design.
**Source ambiguity / rights blockers:** No tests/provider execution; MIT [LICENSE-MIT](https://github.com/adhikasp/kelir/blob/072067cea30e88e2f21e2201c8c3d862e716923c/LICENSE-MIT); [CONTRIBUTING.md](https://github.com/adhikasp/kelir/blob/072067cea30e88e2f21e2201c8c3d862e716923c/CONTRIBUTING.md) spec-first, feature boundary, cross-platform, footprint, tests/docs/scrub. No separate CLA/DCO file found in bounded tracked-path check. Owner RESUME recorded on 2026-12-02; ACTIVE/ALLOW. No public consent. Native form/channel verification blocked.
## 3. Minimal complete S3* first-party C construction
**Required property:** Developer composes independent audit owner with lawful scoped verdict and feedback; ordinary gates unchanged.
| Component | Existing | Proposed edit | Owner/effect |
| --- | --- | --- | --- |
| Audit candidate/reviewer | [src/features/gates/config.rs](https://github.com/adhikasp/kelir/blob/072067cea30e88e2f21e2201c8c3d862e716923c/src/features/gates/config.rs), [src/features/gates/runner.rs](https://github.com/adhikasp/kelir/blob/072067cea30e88e2f21e2201c8c3d862e716923c/src/features/gates/runner.rs) | opt-in audit config, separate evidence, digest and typed receipt | reviewer selects verdict; no worker token |
| Closure | [src/core/session/turnloop.rs](https://github.com/adhikasp/kelir/blob/072067cea30e88e2f21e2201c8c3d862e716923c/src/core/session/turnloop.rs), [src/features/gates/feature.rs](https://github.com/adhikasp/kelir/blob/072067cea30e88e2f21e2201c8c3d862e716923c/src/features/gates/feature.rs) | corrective reason, fresh receipt on changed candidate, unresolved on error | worker re-enters turn; log records result |
**Architectural C-sufficiency argument:** Opt-in audit-specific turn_end contract: separate developer-composed reviewer reads independently selected evidence, returns accept/challenge/unavailable bound to candidate/evidence digest. Challenge feeds existing steering, new candidate requires fresh audit; failed/stale/exhausted verdict explicitly unresolved. Ordinary gates unchanged when disabled; no sandbox guarantee. Already echoed output is provisional; a rewrite or subsequent steering changing the final candidate invalidates the verdict. Separate role/evidence ownership is not security isolation. External generic gate baseline does not provide typed audit closure.
**Explicit non-goals:** Mandatory audit, S4/S5, changing normal gates, sandbox/correctness guarantee.
**Implementation dependency graph:** Spec/trust → typed input/receipt → closure → mock tests/docs.
## 4. Priorities, optional alternative and stopping rules
**P0 and P1:** See receipt; gate contract, digest, error handling/tests.
**P2:** NONE.
**Alternative path:** External script and human review if sufficient.
**Stop:** Existing complete independent audit constructor, worker-owned verdict, stale acceptance or no corrective feedback refutes design. Pause/stop binding.
## 5. Future source-native acceptance — derive tests, do not copy a matrix
**Native test commands and entry points:** NOT_RUN; cargo test --lib; cargo test --test '*' and scripts/gate.sh; tests/it/gates_core.rs and gates_adversarial.rs.
**Positive functional closure:** Worker falsely claims tests passed; independent failing evidence yields challenge, correction, new digest and accepted receipt.
**Independent alternative (where applicable):** Valid independent evidence accepted without correction.
**Negative authority and compatibility (where applicable):** Missing/untrusted reviewer, stale digest, timeout or exhaustion never becomes verified; disabled baseline unchanged.
**Matched native alternative:** Existing gate script on same candidate/evidence; compare false acceptance and effort.
| Proposed case | Setup | Expected effect | Falsifier |
| --- | --- | --- | --- |
| challenge NOT_RUN | scripted mock gate | correction and fresh receipt | no feedback |
| accept NOT_RUN | valid evidence | digest accepted | stale/self-report |
| unavailable NOT_RUN | timeout/untrusted | unresolved; disabled unchanged | silent verified |
## 6. Proposal verdict, falsification, evidence ownership and handoff
**Proposal-stage decision:** GO
**Research disposition:** NEEDS_EVIDENCE
**Primary falsifier:** Existing complete independent audit constructor, worker-owned verdict, stale acceptance or no corrective feedback refutes design.
**Validation state:** NOT_RUN
**Ownership of truth:** Profile semantics, Skills methodology, Index historical assessment; original product; receipt case decisions.
**Cost status:** `NOT_MEASURED`
**Next permitted action:** Bootstrap case only; resolve owner control and history before public approval.
**Human backlink:** [issue.md](issue.md); **case receipt:** [roadmap.md](roadmap.md).
**AI disclosure:** AI-assisted; no tests or independent review.
