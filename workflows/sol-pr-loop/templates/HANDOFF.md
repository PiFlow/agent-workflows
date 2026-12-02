# Message templates

Use concise links to authoritative evidence. In adopted PR-centric routing, full handoff, independent QA, correction and review live on the task PR; pre-PR messages stay in task issue, release-only work in operational issue. Existing repository-specific posting restrictions take precedence. Dashboard gets a link only for material status/routing; never copy an actionable marker into a second channel. Fields may be marked NONE/UNKNOWN with explanation, never fabricated.

## Manager → external Sol
```text
[FIRSTMATE->SOL]
Task / authorization:
PR / branch:
Authorized base SHA:
Actual spawn base SHA (manager evidence / not applicable):
Actual PR base SHA:
Base-advance policy compliance / intervening changes:
Published HEAD SHA:
Changes since last review:
Implementation validation / CI (exact SHA and links):
Separate independent reviewer: <role/session, model/harness if known, exact SHA, verdict, evidence link, independence; or NOT REQUIRED / PENDING>
Local-only evidence (reported, not published):
Remaining gates / blockers:
Requested action:
```

## Separately dispatched reviewer
```text
[FIRSTMATE-QA-PASS] or [FIRSTMATE-QA-HOLD]
Reviewer role/session / actual model and harness:
Independence from implementation:
Task / PR / exact reviewed published HEAD:
Verdict: PASS | CHANGES_REQUIRED | HOLD
Findings / evidence / limitations:
Remaining gates:
```
Use the repository's established marker if different (including FIRSTMATE-PASS). QA-HOLD may carry blocking findings, but never claims acceptance. Do not use PASS marker for a failing/HOLD review. The manager may archive/relay the review with explicit provenance, not claim it as its own independently performed review.

## External Sol → manager
```text
[SOL->FIRSTMATE]
Task / PR:
Reviewed HEAD SHA:
Verdict: PASS | CHANGES_REQUIRED | HOLD
Independent findings / evidence classification:
Required bounded corrections or missing evidence:
Unchanged constraints:
Remaining gates:
Requested action:
```

At the agreed authoritative review location for a First Mate-managed PR (PR conversation comment in adopted PR-centric routing unless the cutover explicitly verifies and selects another surface), use [SOL-PASS] for PASS or [SOL-HANDOFF] for CHANGES_REQUIRED/HOLD, retaining existing project parser fields (including "Reviewed HEAD" or "Exact reviewed HEAD" where required). Include reviewer role (external ChatGPT Sol), actual model if known, verdict, full SHA, substantive rationale, residual cautions, remaining gates. No merge grant. Re-fetch HEAD immediately before posting. Never post a second verdict merely to mirror an identical channel summary; link the PR verdict instead.

For Luna, use [SOL-PASS] for PASS, [SOL-HANDOFF] only for CHANGES_REQUIRED with authorized actionable corrections, and [SOL-HOLD] for missing evidence/authority (no dispatch marker or correction text). See the Luna adapter. For owner-managed PRs, use the applicable repository review protocol; explicit owner request at exact HEAD may substitute for a manager handoff only outside a manager lifecycle.
