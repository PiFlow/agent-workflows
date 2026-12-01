# Message templates

Use concise links to authoritative evidence. Full review lives on PR; channel gets summary/link. Fields may be marked NONE/UNKNOWN with explanation, never fabricated.

## Manager → external Sol
```text
[FIRSTMATE->SOL]
Task / authorization:
PR / branch:
Authorized base SHA:
Actual PR base SHA:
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
[FIRSTMATE-QA-PASS] or [FIRSTMATE-HANDOFF]
Reviewer role/session / actual model and harness:
Independence from implementation:
Task / PR / exact reviewed published HEAD:
Verdict: PASS | CHANGES_REQUIRED | HOLD
Findings / evidence / limitations:
Remaining gates:
```
Use the repository's established marker if different. Do not use PASS marker for a failing/HOLD review. The manager may archive/relay the review with explicit provenance, not claim it as its own independently performed review.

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

On the PR, use [SOL-PASS] for PASS or [SOL-HANDOFF] for CHANGES_REQUIRED/HOLD, retaining existing project parser fields (including "Reviewed HEAD" or "Exact reviewed HEAD" where required). Include reviewer role (external ChatGPT Sol), actual model if known, verdict, full SHA, substantive rationale, residual cautions, remaining gates. No merge grant. Re-fetch HEAD immediately before posting. Never post a second verdict merely to mirror an identical channel summary; link the PR verdict instead.
