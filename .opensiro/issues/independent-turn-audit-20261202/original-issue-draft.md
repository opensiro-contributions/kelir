# Optional independent completion audit for kelir

## Proposal in the project's own terms

### Problem

When a coding session reports that tests passed, an operator may want a separate reviewer to check the actual evidence before treating the turn as verified. This is a hypothetical use case, not a reported kelir bug. Today an operator can write a trusted gate script or review the session manually; ordinary gate failure or exhaustion does not establish that the answer was independently verified.

### Proposal

Could kelir expose an optional, audit-specific contract on its existing `turn_end` gate? The developer would supply an independent reviewer, rather than kelir shipping a mandatory reviewer or growing the core prompt. A reviewer could accept, challenge, or report unavailable against a specific candidate and independently selected evidence. A challenge would return a reason through existing steering; a changed candidate would need a fresh verdict.

**What exists today:** [Gate documentation](https://github.com/adhikasp/kelir/blob/72299f325338dba089725186e1ef365724fbe323/docs/reference/gates.md) describes trusted configurable gates, allow/deny/rewrite, bounded denial, fail-open errors and logged results. [Turn loop](https://github.com/adhikasp/kelir/blob/72299f325338dba089725186e1ef365724fbe323/src/core/session/turnloop.rs) already returns a denial to the running model.

**What may be missing:** A function-specific independent audit verdict and receipt bound to the exact candidate/evidence, with explicit unresolved status on failure or exhaustion. The worker's own claim would not count as independent evidence.

**Closest existing project-native solution:** A trusted external gate can inspect the log and deny a turn. [verify_before_claim.py](https://github.com/adhikasp/kelir/blob/72299f325338dba089725186e1ef365724fbe323/examples/gates/verify_before_claim.py) checks hedging and whether a tool ran, not whether the claimed result is correct. A custom independent gate script is the baseline; if it already suffices, a core change may not be worthwhile.

**Existing discussion:** The bounded live review on 2026-12-03 found [open Issue #12](https://github.com/adhikasp/kelir/issues/12) about provider credential timeouts and [closed Issue #13](https://github.com/adhikasp/kelir/issues/13) about image token estimation, resolved by [PR #14](https://github.com/adhikasp/kelir/pull/14); [PR #15](https://github.com/adhikasp/kelir/pull/15) updates the observe estimate explanation. These changes do not supply the proposed audit contract. No open PRs were found; Discussions are disabled. [Merged timebox PR #2](https://github.com/adhikasp/kelir/pull/2) and [merged request-compaction PR #11](https://github.com/adhikasp/kelir/pull/11) touch the turn/gate path but do not establish this independent audit contract. [PR #16](https://github.com/adhikasp/kelir/pull/16) fixes closed-pipe CLI exits and [commit 72299f3](https://github.com/adhikasp/kelir/commit/72299f325338dba089725186e1ef365724fbe323) fixes TUI stream rendering and adds clipboard image input. Neither changes the audit decision or feedback path. No overlapping proposal was identified in the checked scope; this is not exhaustive history.

### User-facing impact

Optional trusted gate configuration and a documented audit outcome/receipt in the existing event log and turn result; update the spec and reference docs for changed configuration and events. Ordinary gates and sessions with auditing disabled stay unchanged. No mandatory reviewer, new daemon, or tool schema. Because the current turn loop can echo text before running the gate, already streamed text should be treated as provisional; the recorded audit status must refer to the final candidate, not an earlier preview.

### Alternatives / trade-offs

Keep a custom gate script or manual independent review; this minimizes footprint. A narrow typed audit contract may reduce repeated integration work and distinguish unavailable from accepted without changing ordinary fail-open semantics. There is no claim of a security sandbox: trusted same-user processes share OS rights. Maintainers should decide if the extra surface is justified.

## How we reached this proposal — Opensiro VSM assessment

Opensiro uses a public Viable System Model (VSM) harness assessment to describe organizational functions and who owns their decision/feedback loops. It is not a quality, safety or maturity score.

**Historical assessment:** [Accepted Index assessment](https://github.com/opensiro/vsm-harness-index/blob/790a0237f4e95e700654a6dd122ea00b7879a599/assessments/ke/kelir.md), Index commit 790a0237f4e95e700654a6dd122ea00b7879a599, assessment blob c6939764c1c3241975665d9cba944ea110f471e0, reviewed 2026-11-29, original review_ref 678662989001d8529419ef04e699bec5c821a142, Profile 0.2.4, Skills Methodology 0.3.8.

**Boundary:** Installed kelir Rust binary, root session and native descendant tree, interactive/headless/channel modes and optional trusted gates; repository-development reviewers and CI are adjacent, not deployed organizational actors.

**Current original HEAD:** [72299f325338dba089725186e1ef365724fbe323](https://github.com/adhikasp/kelir/commit/72299f325338dba089725186e1ef365724fbe323), observed 2026-12-03, separate from the historical review.

| Key | Organizational function | Historical state | Evidence or limitation |
| --- | --- | --- | --- |
| **S1 · Operations** | Agents performing primary work | A | Model-driven [turn loop](https://github.com/adhikasp/kelir/blob/678662989001d8529419ef04e699bec5c821a142/src/core/session/turnloop.rs). |
| **S2 · Coordination** | Regulating interference between operating units | — | [Child caps](https://github.com/adhikasp/kelir/blob/678662989001d8529419ef04e699bec5c821a142/src/features/children/mod.rs) do not establish a distinct agent conflict-resolution loop. |
| **S3 · Current management** | Managing present commitments and resources | A(P) | [Child control](https://github.com/adhikasp/kelir/blob/678662989001d8529419ef04e699bec5c821a142/docs/reference/children.md): root agent and separate parent intervention. |
| **S3* · Independent audit** | Independently checking operational reality and returning corrective feedback | — | [Gates](https://github.com/adhikasp/kelir/blob/678662989001d8529419ef04e699bec5c821a142/docs/reference/gates.md) and observe provide primitives; the historical assessment did not establish a function-specific independent audit closure. |
| **S4 · Future adaptation** | Evaluating external/future changes and feeding adaptation options into decisions | — | [Model discovery/switching](https://github.com/adhikasp/kelir/blob/678662989001d8529419ef04e699bec5c821a142/src/features/models.rs) does not by itself establish prospective adaptation. |
| **S5 · Identity and policy** | Resolving identity, ultimate policy and authority questions | — | [Trust/configuration](https://github.com/adhikasp/kelir/blob/678662989001d8529419ef04e699bec5c821a142/src/sys/trust.rs) is user-owned; a runtime ultimate-policy closure was not established. |

How to read the states (Skills notation):

- `A`: an autonomous agent closes the relevant organizational decision/feedback loop.
- `C`: a first-party function-specific construction path exists; a developer composes the autonomous actor, authority or closure.
- `P`: supported parent-governed S3/S4/S5 closure without established first-party A/C autonomy.
- `A(P)` and `C(P)`: independently evidenced additional parent mode alongside A or C, for S3/S4/S5 only.
- `—`: no material first-party path evidenced within the assessed boundary after bounded review; not a defect or a requirement to build it.
- `?`: evidence insufficient for either positive ownership or defensible bounded absence.

These are ownership and constructibility states, not quality ranks. We welcome corrections.

## Why this particular construction?

**Whole-repository prioritization:** S1 and S3 already have autonomous modes in the accepted review. S2 conflict-resolution and S4 future adaptation would require broader changes; S5 remains outside the proposed scope and user authority is preserved. S3* is a narrow experiment using existing gates, logs and steering. The README's thin-core philosophy informs the design; maintainer interest in this specific feature is NOT_STATED.

**Construction hypothesis:** S3*=— -> S3*=C. This is a proposed future constructor, not a new Index classification or a shipped capability.

**Native building blocks:** [Gate configuration](https://github.com/adhikasp/kelir/blob/72299f325338dba089725186e1ef365724fbe323/src/features/gates/config.rs), [runner](https://github.com/adhikasp/kelir/blob/72299f325338dba089725186e1ef365724fbe323/src/features/gates/runner.rs), [gate feature](https://github.com/adhikasp/kelir/blob/72299f325338dba089725186e1ef365724fbe323/src/features/gates/feature.rs) and turn loop.

**Minimal proposed addition:** An opt-in audit input/receipt contract for a developer-composed independent decision actor; bind acceptance to an immutable candidate/evidence digest and return corrective feedback or explicit unresolved status. Re-audit if a rewrite or subsequent steering changes the candidate.

**Scope exclusions:** No mandatory audits, policy authority, general security guarantee or unrelated VSM functions.

## Proposed approach and validation

1. Specify the audit extension at the trusted gate boundary; retain ordinary gate behavior. Pass independently selected read-only evidence and the candidate/evidence identity to a separate reviewer without worker session authority.
2. Let that reviewer choose accept, challenge, or unavailable. Challenge returns corrective steering and a new candidate requires a fresh receipt. Missing, stale, malformed, timed-out or exhausted audit is unresolved rather than verified. Bind the receipt to the actual final candidate.
3. Add source-native mock integration tests: false test-pass claim challenged and corrected, valid evidence accepted, stale/untrusted/unavailable reviewer and disabled mode behavior. Include changed final candidate and provisional output cases. Native tests have not been run.

**Hypothesized benefit:** Operators could distinguish a worker's completion claim from an independently checked result and trace corrective work.

**How to falsify:** An existing first-party contract already provides the same independent decision and feedback; the reviewer only repeats the worker's claims; a stale verdict can accept a changed candidate; or the challenge does not return to operation.

**Cost status:** NOT_MEASURED. Cost reduction remains a hypothesis; compare the custom gate baseline against the proposed contract on the same task, including integration, review, tests and maintenance.

## Feedback requested

- Does an opt-in audit contract fit kelir's thin-core approach?
- Would you prefer a documented external gate pattern instead of a native extension?
- Are we missing a first-party independent audit path or misinterpreting the boundary?
- Is the proposed distinction between provisional output and independently verified completion useful?

Maintainers decide product fit and whether any change should be made. This is not a request to adopt VSM or implement all six functions.

## Three independent ways to participate

- Improve this harness through its native contribution process, if maintainers want the change.
- Challenge the mapping or improve the public Profile/Skills specification.
- Explore a different operating boundary in a legally permitted experimental fork without requiring kelir to adopt it.

## Research attribution and AI disclosure

[Opensiro Upstream](https://github.com/opensiro/upstream) · [VSM Profile](https://github.com/opensiro/vsm-harness-profile/blob/main/PROFILE.md) · [VSM Skills](https://github.com/opensiro/vsm-harness-skills/blob/main/skills/assess-vsm-harness/references/autonomy-states.md) · [VSM Index](https://github.com/opensiro/vsm-harness-index)

**AI involvement:** This proposal and evidence map were prepared with AI assistance. No independent human validation, maintainer endorsement, implemented constructor, new accepted Index grade or measured benefit is implied.
