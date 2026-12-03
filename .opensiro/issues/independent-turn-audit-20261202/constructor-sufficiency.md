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
**Original native workflow:** Native turn_end deny/steer, fail-open errors, once-per-turn generic veto, log and trusted config: [docs/reference/gates.md](https://github.com/adhikasp/kelir/blob/072067cea30e88e2f21e2201c8c3d862e716923c/docs/reference/gates.md); built-ins hint/timebox, brief copies context. At initial 2026-12-02 research, Open Issues/PRs empty; merged PR #2 timebox and #11 request compaction, reviewed relevant merged PR #2/#11 turn/gate diff; no equivalent audit contract found.
**Closest existing solution:** Manual reviewer and gate script; verify_before_claim checks hedges, not correctness.
**Relevant original Issues/PRs:** At initial 2026-12-02 research, open lists empty; [PR #2](https://github.com/adhikasp/kelir/pull/2) timebox, [PR #11](https://github.com/adhikasp/kelir/pull/11) compaction, merged; bounded review.
| Required link | Track A | Track B | Falsifier |
| --- | --- | --- | --- |
| Verdict | gate/log | separate reviewer/digest | worker chooses |
| Feedback | deny | re-audit, unresolved | no corrective turn |
Existing-composition check (Upstream PR #124, merge 1a90346e75d121960a5a1201a84c08b2f4caa2ca; 2026-12-02): PARTIAL_NATIVE_COMPOSITION; EQUIVALENT_FIRST_PARTY_C_NOT_ESTABLISHED. The documented trusted external turn_end gate receives final_text, cwd, log and session/turn identity, may invoke a separately composed reviewer with independently selected read-only evidence and explicit credentials, and can send deny/reason/max_denies back to the worker. A custom gate could implement candidate hashing, audit receipts and corrective feedback without modifying kelir on the happy path. This is a credible baseline, not a verified end-to-end equivalence. The native runner treats missing, failed, timed-out, empty or malformed output as allow (logged error where applicable), and apply_turn_verdict ignores exhausted denials; later rewrite/steering can change the final candidate. Logs expose errors and generic verdicts, not an audit-specific terminal acceptance bound to the final candidate and independently selected evidence. verify_before_claim.py is a routine hedge/tool-count heuristic, not a complementary independent audit actor. An external wrapper could implement missing status/receipt and final-candidate checks, but no first-party function-specific equivalent composition was identified at the pinned source. Generic hooks alone do not qualify for C under current Skills autonomy-states.md at e83aba26f4be61c0a441ec269e7d4a26f9ad4366; Profile section 8 requires complementary access, independent judgment and return to control. Retain the native script/wrapper as the cheapest counterfactual; limit P0 to an opt-in audit-specific outcome/receipt and candidate-bound closure, reuse the existing reviewer invocation and deny steering. No Index re-review triggered by this bounded check; if equivalent native C is evidenced, stop redundant proposal and route to Index re-review. No implementation/prototype or runtime tests performed. Current accepted Index entry at 7afa199829139ef3f55b4ff27ca0e62b51070583 has unchanged blob c6939764c1c3241975665d9cba944ea110f471e0; historical target S3*=— remains eligible, not ?. See source-linked Track A/B above.
**On-top distinctness:** Existing complete independent audit constructor, worker-owned verdict, stale acceptance or no corrective feedback refutes design.
**Source ambiguity / rights blockers:** No tests/provider execution; MIT [LICENSE-MIT](https://github.com/adhikasp/kelir/blob/072067cea30e88e2f21e2201c8c3d862e716923c/LICENSE-MIT); [CONTRIBUTING.md](https://github.com/adhikasp/kelir/blob/072067cea30e88e2f21e2201c8c3d862e716923c/CONTRIBUTING.md) spec-first, feature boundary, cross-platform, footprint, tests/docs/scrub. No separate CLA/DCO file found in bounded tracked-path check. Owner RESUME recorded on 2026-12-02; ACTIVE/ALLOW. No public consent. Native blank Issue route verified under integrated PR #126; source form is malformed, intended fields preserved.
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
**Next permitted action:** Owner control ACTIVE/ALLOW; revalidate persisted history and native destination; no POST until all gates and exact consent.
**Human backlink:** [issue.md](issue.md); **case receipt:** [roadmap.md](roadmap.md).
**AI disclosure:** AI-assisted; no tests or independent review.

Earlier source 02e5da7b6431306aa267c3fe881f0f0b9fe21e04 (2026-12-03): Current bounded review 2026-12-03: open [Issue #12](https://github.com/adhikasp/kelir/issues/12) provider credential timeout; closed [Issue #13](https://github.com/adhikasp/kelir/issues/13) image token estimate; merged [PR #14](https://github.com/adhikasp/kelir/pull/14) image pricing and [PR #15](https://github.com/adhikasp/kelir/pull/15) observe text. No open PRs; Discussions disabled. Source delta affects compact.rs, observe.rs and resume_prompt.rs only, no audit-specific change. Existing merged #2/#11 and trusted external gates remain the baseline; no equivalent first-party audit closure identified. Native destination preflight PASS at integrated Upstream PR #126 (7035c3dedda2b0e64dd9595316cd5e7ea4fa37b1). GitHub authenticated publisher xLagerFeuer: hasIssuesEnabled=true, viewerCanCreateIssues=true, isBlankIssuesEnabled=true, issueCreationPolicy=ALL. Both source YAML forms retain known about-for-description defect; no valid provider form claimed. Blank Issue route verified; preserve original feature form Problem/Proposal and other intent. No external publication consent or POST.

Latest source recheck: 72299f325338dba089725186e1ef365724fbe323. Additional source drift reviewed on 2026-12-03: [PR #16](https://github.com/adhikasp/kelir/pull/16) handles closed-pipe CLI exits; [commit 72299f3](https://github.com/adhikasp/kelir/commit/72299f325338dba089725186e1ef365724fbe323) fixes duplicate TUI streaming output and adds clipboard-image attachment input. The changed rendering and input paths do not add an independent reviewer, candidate/evidence-bound verdict, audit receipt or corrective feedback loop. Gate config, runner, turn loop and gate docs are unchanged. Existing streamed text is still provisional. No new overlapping Issue or open PR was identified in the bounded current review. Native blank Issue permission verified for authenticated publisher xLagerFeuer at the current source pin: hasIssuesEnabled=true, viewerCanCreateIssues=true, isBlankIssuesEnabled=true, issueCreationPolicy=ALL. No valid YAML provider form claimed; preserve source form intent. Current Upstream at 492447be724ec903e5fdb5b1591dc31df6863a6b (PR #127): C(P) is invalid for S3*, so target remains C. No POST; renewed exact owner consent is required after final persisted checks.
