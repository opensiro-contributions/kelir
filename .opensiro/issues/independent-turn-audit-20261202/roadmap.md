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
- Accepted Profile version: 0.2.4
- Accepted Methodology version: 0.3.8
- Accepted review age: 3 days
- System in focus: installed root and native descendant tree; optional trusted gates
- Accepted VSM vector: S1=A · S2=— · S3=A(P) · S3*=— · S4=— · S5=—
- Target transition: S3*=— -> S3*=C
- Proposed C construction: Opt-in audit-specific turn_end contract: separate developer-composed reviewer reads independently selected evidence, returns accept/challenge/unavailable bound to candidate/evidence digest. Challenge feeds existing steering, new candidate requires fresh audit; failed/stale/exhausted verdict explicitly unresolved. Ordinary gates unchanged when disabled; no sandbox guarantee. Already echoed output is provisional; a rewrite or subsequent steering changing the final candidate invalidates the verdict.
- C sufficiency falsifier: Existing complete independent audit constructor, worker-owned verdict, stale acceptance or no corrective feedback refutes design.
## Rights and authority
MIT [LICENSE-MIT](https://github.com/adhikasp/kelir/blob/072067cea30e88e2f21e2201c8c3d862e716923c/LICENSE-MIT); [CONTRIBUTING.md](https://github.com/adhikasp/kelir/blob/072067cea30e88e2f21e2201c8c3d862e716923c/CONTRIBUTING.md) spec-first, feature boundary, cross-platform, footprint, tests/docs/scrub. No separate CLA/DCO file found in bounded tracked-path check. Owner RESUME in current conversation recorded on 2026-12-02 at metadata commit daf0d7f2ae89b58f13be98f609d4416bf5f6c518; ACTIVE/ALLOW. No public consent.
## Existing work / overlap
Native turn_end deny/steer, fail-open errors, once-per-turn generic veto, log and trusted config: [docs/reference/gates.md](https://github.com/adhikasp/kelir/blob/072067cea30e88e2f21e2201c8c3d862e716923c/docs/reference/gates.md); built-ins hint/timebox, brief copies context. At initial 2026-12-02 research, Open Issues/PRs empty; merged PR #2 timebox and #11 request compaction, read back changed files and relevant turn/gate diff for merged PR #2 and #11; no equivalent audit contract found. Native GraphQL reports Discussions disabled and no effective Issue templates despite checked-in YAML form; initial publication destination gate blocked.
## Parallel contribution-on-top review
- Evaluation object: independent completion audit at deployed turn boundary
- Existing-work overlap: Native turn_end deny/steer, fail-open errors, once-per-turn generic veto, log and trusted config: [docs/reference/gates.md](https://github.com/adhikasp/kelir/blob/072067cea30e88e2f21e2201c8c3d862e716923c/docs/reference/gates.md); built-ins hint/timebox, brief copies context. At initial 2026-12-02 research, Open Issues/PRs empty; merged PR #2 timebox and #11 request compaction, read back changed files and relevant turn/gate diff for merged PR #2 and #11; no equivalent audit contract found. Native GraphQL reports Discussions disabled and no effective Issue templates despite checked-in YAML form; initial publication destination gate blocked.
- Our on-top contribution: Opt-in audit-specific turn_end contract: separate developer-composed reviewer reads independently selected evidence, returns accept/challenge/unavailable bound to candidate/evidence digest. Challenge feeds existing steering, new candidate requires fresh audit; failed/stale/exhausted verdict explicitly unresolved. Ordinary gates unchanged when disabled; no sandbox guarantee. Already echoed output is provisional; a rewrite or subsequent steering changing the final candidate invalidates the verdict.
- Incremental benefit: HYPOTHETICAL traceable independent acceptance/challenge/unresolved.
- Decision scope: proposed S3* only, not product adoption or regrade.
Existing-composition check (Upstream PR #124, merge 1a90346e75d121960a5a1201a84c08b2f4caa2ca; 2026-12-02): PARTIAL_NATIVE_COMPOSITION; EQUIVALENT_FIRST_PARTY_C_NOT_ESTABLISHED. The documented trusted external turn_end gate receives final_text, cwd, log and session/turn identity, may invoke a separately composed reviewer with independently selected read-only evidence and explicit credentials, and can send deny/reason/max_denies back to the worker. A custom gate could implement candidate hashing, audit receipts and corrective feedback without modifying kelir on the happy path. This is a credible baseline, not a verified end-to-end equivalence. The native runner treats missing, failed, timed-out, empty or malformed output as allow (logged error where applicable), and apply_turn_verdict ignores exhausted denials; later rewrite/steering can change the final candidate. Logs expose errors and generic verdicts, not an audit-specific terminal acceptance bound to the final candidate and independently selected evidence. verify_before_claim.py is a routine hedge/tool-count heuristic, not a complementary independent audit actor. An external wrapper could implement missing status/receipt and final-candidate checks, but no first-party function-specific equivalent composition was identified at the pinned source. Generic hooks alone do not qualify for C under current Skills autonomy-states.md at e83aba26f4be61c0a441ec269e7d4a26f9ad4366; Profile section 8 requires complementary access, independent judgment and return to control. Retain the native script/wrapper as the cheapest counterfactual; limit P0 to an opt-in audit-specific outcome/receipt and candidate-bound closure, reuse the existing reviewer invocation and deny steering. No Index re-review triggered by this bounded check; if equivalent native C is evidenced, stop redundant proposal and route to Index re-review. No implementation/prototype or runtime tests performed. Current accepted Index entry at 7afa199829139ef3f55b4ff27ca0e62b51070583 has unchanged blob c6939764c1c3241975665d9cba944ea110f471e0; historical target S3*=— remains eligible, not ?. See source-linked Track A/B above.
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

- Publication review source HEAD: 02e5da7b6431306aa267c3fe881f0f0b9fe21e04
- Publication review action: original_issue
- Publication review destination: https://github.com/adhikasp/kelir
- Publication review title SHA256: 693b06d92b7bc3f95110a16bfdbb10a042ea9f0c8a5a24962309c44acb5509ba
- Publication review history SHA256: f4053b824a5d82dc4237595eb2aa67171e79543cea5fbef0e2694e830ee20203
- Publication review resolution: NEW_DISTINCT_OUTCOME
- Publication review rationale: Bounded named archive and current live original search found no matching publication or overlapping native Issue/PR. Current bounded review 2026-12-03: open [Issue #12](https://github.com/adhikasp/kelir/issues/12) provider credential timeout; closed [Issue #13](https://github.com/adhikasp/kelir/issues/13) image token estimate; merged [PR #14](https://github.com/adhikasp/kelir/pull/14) image pricing and [PR #15](https://github.com/adhikasp/kelir/pull/15) observe text. No open PRs; Discussions disabled. Source delta affects compact.rs, observe.rs and resume_prompt.rs only, no audit-specific change. Existing merged #2/#11 and trusted external gates remain the baseline; no equivalent first-party audit closure identified. Distinct hypothetical outcome: explicit candidate-bound independent acceptance/challenge/unavailable and corrective feedback. Not global novelty or measured benefit. Native destination preflight PASS at integrated Upstream PR #126 (7035c3dedda2b0e64dd9595316cd5e7ea4fa37b1). GitHub authenticated publisher xLagerFeuer: hasIssuesEnabled=true, viewerCanCreateIssues=true, isBlankIssuesEnabled=true, issueCreationPolicy=ALL. Both source YAML forms retain known about-for-description defect; no valid provider form claimed. Blank Issue route verified; preserve original feature form Problem/Proposal and other intent. No external publication consent or POST.

Historical 2026-12-02 native destination follow-up: pinned original HEAD 072067cea30e88e2f21e2201c8c3d862e716923c unchanged. Both checked-in YAML forms use about and omit mandatory description per https://docs.github.com/en/communities/using-templates-to-encourage-useful-issues-and-pull-requests/syntax-for-issue-forms. No local chooser config or legacy template in tracked paths; public owner/.github lookup returns 404. Original Issues enabled, Discussions disabled; publisher has read but no write/triage. GraphQL issueTemplates=[] and community/profile issue_template=null do not establish effective absence (YAML reporting limitation https://github.com/orgs/community/discussions/164594). Read-only HTTPS chooser, blank and feature-form URLs redirected to login on Siro VM; contributor-visible blank route is not verified. Native destination remains PUBLICATION_BLOCKED_DESTINATION. Shared protocol/tooling follow-up: https://github.com/opensiro/upstream/issues/125. No outward POST or settings change, original draft unchanged, GO/NEEDS_EVIDENCE retained.

Current source and channel recheck 2026-12-03: Current bounded review 2026-12-03: open [Issue #12](https://github.com/adhikasp/kelir/issues/12) provider credential timeout; closed [Issue #13](https://github.com/adhikasp/kelir/issues/13) image token estimate; merged [PR #14](https://github.com/adhikasp/kelir/pull/14) image pricing and [PR #15](https://github.com/adhikasp/kelir/pull/15) observe text. No open PRs; Discussions disabled. Source delta affects compact.rs, observe.rs and resume_prompt.rs only, no audit-specific change. Existing merged #2/#11 and trusted external gates remain the baseline; no equivalent first-party audit closure identified. Native destination preflight PASS at integrated Upstream PR #126 (7035c3dedda2b0e64dd9595316cd5e7ea4fa37b1). GitHub authenticated publisher xLagerFeuer: hasIssuesEnabled=true, viewerCanCreateIssues=true, isBlankIssuesEnabled=true, issueCreationPolicy=ALL. Both source YAML forms retain known about-for-description defect; no valid provider form claimed. Blank Issue route verified; preserve original feature form Problem/Proposal and other intent. No external publication consent or POST. Accepted Index assessment blob remains c6939764c1c3241975665d9cba944ea110f471e0 at current Index 696bec69da8337973c84a88427e0aa5b2f1b8a78. Original HEAD field above is the initial research pin; publication review source HEAD is the current pin.
