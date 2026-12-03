# kelir — independent turn audit (Opensiro roadmap)
**PLAN_ONLY · GO · NEEDS_EVIDENCE · DRAFT — NOT PUBLISHED**

**One-sentence proposal:** Add optional independent completion audit to turn_end.
**Canonical decision receipt:** [roadmap.md](roadmap.md)
**Technical companion:** [constructor-sufficiency.md](constructor-sufficiency.md)
**Working fork:** opensiro-contributions/kelir
**Case:** .opensiro/issues/independent-turn-audit-20261202/ on opensiro/meta

## 1. Why Opensiro and central accepted VSM assessment
Opensiro tests whether VSM-informed organizational descriptions make harness engineering more systematic. This is a research hypothesis, not proven cost reduction or a requirement to adopt VSM.
### Central starting point — accepted Index, not the target
> ACCEPTED HISTORICAL INDEX — not current-HEAD grades or proposed after-states
> **S1=A · S2=— · S3=A(P) · S3*=— · S4=— · S5=—**

[Accepted Index](https://github.com/opensiro/vsm-harness-index/blob/790a0237f4e95e700654a6dd122ea00b7879a599/assessments/ke/kelir.md), Index commit 790a0237f4e95e700654a6dd122ea00b7879a599, blob c6939764c1c3241975665d9cba944ea110f471e0, review_ref 678662989001d8529419ef04e699bec5c821a142, reviewed_at 2026-11-29, Profile 0.2.4 / Skills 0.3.8.
**Repository-wide audit:** Installed CLI/TUI/headless/channel root and native children; model/provider, events/resume, IPC, gates, sources/skills, trust, examples and tests/CI. [README.md](https://github.com/adhikasp/kelir/blob/072067cea30e88e2f21e2201c8c3d862e716923c/README.md), [docs/reference/children.md](https://github.com/adhikasp/kelir/blob/072067cea30e88e2f21e2201c8c3d862e716923c/docs/reference/children.md); adjacent development reviews/CI excluded.
| Function / role | Historical Index state | Current owner/closure | Candidate |
| --- | --- | --- | --- |
| **S1 · Operations** | A | Model-directed turn/tool loop; [src/core/session/turnloop.rs](https://github.com/adhikasp/kelir/blob/072067cea30e88e2f21e2201c8c3d862e716923c/src/core/session/turnloop.rs) | NO_TARGET: already A |
| **S2 · Coordination** | — | Child caps/provider limits; [src/features/children/mod.rs](https://github.com/adhikasp/kelir/blob/072067cea30e88e2f21e2201c8c3d862e716923c/src/features/children/mod.rs) | DEFER: new inter-child conflict protocol broadens scope |
| **S3 · Current management** | A(P) | Root child start/kill and human steering; [src/features/children/cli.rs](https://github.com/adhikasp/kelir/blob/072067cea30e88e2f21e2201c8c3d862e716923c/src/features/children/cli.rs) | NO_TARGET: already A(P) |
| **S3* · Independent review** | — | Generic gates/observe; example checks hedges/tool count, not independent evidence; [examples/gates/verify_before_claim.py](https://github.com/adhikasp/kelir/blob/072067cea30e88e2f21e2201c8c3d862e716923c/examples/gates/verify_before_claim.py) | P0: independent audit contract |
| **S4 · Future adaptation** | — | Model switch, not future adaptation loop; [src/features/models.rs](https://github.com/adhikasp/kelir/blob/072067cea30e88e2f21e2201c8c3d862e716923c/src/features/models.rs) | DEFER: broader prospective state |
| **S5 · Identity/policy** | — | User-owned trust/config; [src/sys/trust.rs](https://github.com/adhikasp/kelir/blob/072067cea30e88e2f21e2201c8c3d862e716923c/src/sys/trust.rs) | NO_TARGET: preserve parent rights |
**Interpretation:** `A` = autonomous agent owns closed function; `C` = function-specific first-party construction path for developer-composed autonomous ownership; `P` = supported parent-governed S3/S4/S5 mode; `A(P)`/`C(P)` = independently evidenced additional parent mode; `—` = bounded absence of material first-party path; `?` = unresolved. These are **ownership categories, not quality ranks**.
**Priority rationale:** S3* reuses gate/log/steering. S2 needs new inter-child protocol, S4 broader prospective state, S5 user-reserved, S1/S3 already autonomous.
**Deliberate exclusions / methodology challenge:** Thin-core intent documented; individual function omissions not inferred. Falsifier: existing independent audit.
**Contributor / maintainer interests (OPTIONAL):** NOT_STATED.
## 2. Selected construction hypothesis and operator outcome
**Target transition:** S3*=— -> S3*=C
**Function-specific disturbance:** Hypothetical false completion claim.
**Proposed C capability (P0):** Opt-in audit-specific turn_end contract: separate developer-composed reviewer reads independently selected evidence, returns accept/challenge/unavailable bound to candidate/evidence digest. Challenge feeds existing steering, new candidate requires fresh audit; failed/stale/exhausted verdict explicitly unresolved. Ordinary gates unchanged when disabled; no sandbox guarantee. Already echoed output is provisional; a rewrite or subsequent steering changing the final candidate invalidates the verdict.
**Best native operator alternative:** Trusted external gate script and manual reviewer.
**Expected user benefit:** HYPOTHETICAL traceable independent judgment and correction.
**Architectural sufficiency argument:** Separate reviewer owns verdict; scoped gate returns judgment and correction; digest prevents stale acceptance.
## 3. Existing native work versus missing construction
**Track A — native coverage:** Native turn_end deny/steer, fail-open errors, once-per-turn generic veto, log and trusted config: [docs/reference/gates.md](https://github.com/adhikasp/kelir/blob/072067cea30e88e2f21e2201c8c3d862e716923c/docs/reference/gates.md); built-ins hint/timebox, brief copies context. At initial 2026-12-02 research, Open Issues/PRs empty; merged PR #2 timebox and #11 request compaction, reviewed relevant merged PR #2/#11 turn/gate diff; no equivalent audit contract found.
**Track B — independent on-top C construction:** Opt-in audit-specific turn_end contract: separate developer-composed reviewer reads independently selected evidence, returns accept/challenge/unavailable bound to candidate/evidence digest. Challenge feeds existing steering, new candidate requires fresh audit; failed/stale/exhausted verdict explicitly unresolved. Ordinary gates unchanged when disabled; no sandbox guarantee. Already echoed output is provisional; a rewrite or subsequent steering changing the final candidate invalidates the verdict.
| Requirement | Existing | Missing |
| --- | --- | --- |
| Independent decision | gate/log | separate reviewer and digest |
| Corrective feedback | deny | re-audit and unresolved |
**Existing-composition check (PR #124):** A trusted external gate can already invoke a reviewer, read separate evidence and return corrective deny/reason with a bounded retry. Generic fail-open and exhausted-deny behavior and absence of an audit-specific final-candidate receipt mean a full equivalent first-party C path is not established. Reuse these existing ports; compare against an external script/wrapper, not a hypothetical absence of all audit. See canonical receipt.
**Distinctness and falsifier:** Existing complete independent audit constructor, worker-owned verdict, stale acceptance or no corrective feedback refutes design.
## 4. Priorities and minimum sufficient result
- **P0:** Opt-in independent audit.
- **P1:** Spec, trust, receipt, feedback, tests/docs.
- **P2:** NONE.
**Proposed C-sufficiency verdict:** PROPOSED_C_SUFFICIENT conditional on implementation and tests.
## 5. Proposed acceptance and stop gates
**Future positive test:** Worker falsely claims tests passed; independent failing evidence yields challenge, correction, new digest and accepted receipt.
**Future negative test:** Missing/untrusted reviewer, stale digest, timeout or exhaustion never becomes verified; disabled baseline unchanged.
**Proposed falsifier:** Existing complete independent audit constructor, worker-owned verdict, stale acceptance or no corrective feedback refutes design.
**Validation state:** NOT_RUN
## 6. Independent paths
**Original-native contribution:** Discuss gate contract only after separate permission.
**Profile / Skills:** No correction established.
**Domain fork:** Optional MIT research fork under owner control.
## 7. Cost hypothesis
Matched native vs constructor test, review and maintenance. **Cost status:** `NOT_MEASURED`.
## 8. Decision / handoff
**Proposal-stage decision:** GO
**Research disposition:** NEEDS_EVIDENCE
**Decision reason / next permitted step:** Source-supported untested design; owner control and history verified, current blank Issue route verified; request exact owner approval only after persisted history and payload validation; no POST.
**Agent/developer handoff:** [constructor-sufficiency.md](constructor-sufficiency.md) and [roadmap.md](roadmap.md).
**Rights and publication:** MIT [LICENSE-MIT](https://github.com/adhikasp/kelir/blob/072067cea30e88e2f21e2201c8c3d862e716923c/LICENSE-MIT); [CONTRIBUTING.md](https://github.com/adhikasp/kelir/blob/072067cea30e88e2f21e2201c8c3d862e716923c/CONTRIBUTING.md) spec-first, feature boundary, cross-platform, footprint, tests/docs/scrub. No separate CLA/DCO file found in bounded tracked-path check. Owner RESUME recorded on 2026-12-02; ACTIVE/ALLOW. No public consent. Native blank Issue route verified under integrated PR #126; source form is malformed, intended fields preserved. No public fork Issue or original Issue/comment/PR authorized.
**AI disclosure:** Prepared with AI assistance; no native tests or independent review.

Earlier source 02e5da7b6431306aa267c3fe881f0f0b9fe21e04 (2026-12-03): Current bounded review 2026-12-03: open [Issue #12](https://github.com/adhikasp/kelir/issues/12) provider credential timeout; closed [Issue #13](https://github.com/adhikasp/kelir/issues/13) image token estimate; merged [PR #14](https://github.com/adhikasp/kelir/pull/14) image pricing and [PR #15](https://github.com/adhikasp/kelir/pull/15) observe text. No open PRs; Discussions disabled. Source delta affects compact.rs, observe.rs and resume_prompt.rs only, no audit-specific change. Existing merged #2/#11 and trusted external gates remain the baseline; no equivalent first-party audit closure identified. Native destination preflight PASS at integrated Upstream PR #126 (7035c3dedda2b0e64dd9595316cd5e7ea4fa37b1). GitHub authenticated publisher xLagerFeuer: hasIssuesEnabled=true, viewerCanCreateIssues=true, isBlankIssuesEnabled=true, issueCreationPolicy=ALL. Both source YAML forms retain known about-for-description defect; no valid provider form claimed. Blank Issue route verified; preserve original feature form Problem/Proposal and other intent. No external publication consent or POST.

Latest source recheck: 72299f325338dba089725186e1ef365724fbe323. Additional source drift reviewed on 2026-12-03: [PR #16](https://github.com/adhikasp/kelir/pull/16) handles closed-pipe CLI exits; [commit 72299f3](https://github.com/adhikasp/kelir/commit/72299f325338dba089725186e1ef365724fbe323) fixes duplicate TUI streaming output and adds clipboard-image attachment input. The changed rendering and input paths do not add an independent reviewer, candidate/evidence-bound verdict, audit receipt or corrective feedback loop. Gate config, runner, turn loop and gate docs are unchanged. Existing streamed text is still provisional. No new overlapping Issue or open PR was identified in the bounded current review. Native blank Issue permission verified for authenticated publisher xLagerFeuer at the current source pin: hasIssuesEnabled=true, viewerCanCreateIssues=true, isBlankIssuesEnabled=true, issueCreationPolicy=ALL. No valid YAML provider form claimed; preserve source form intent. Current Upstream at 492447be724ec903e5fdb5b1591dc31df6863a6b (PR #127): C(P) is invalid for S3*, so target remains C. No POST; renewed exact owner consent is required after final persisted checks.
