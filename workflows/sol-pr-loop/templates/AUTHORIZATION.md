# Task authorization template

```text
Title / task ID:
Status: AUTHORIZED <specific stage> | PROPOSED (not authorized)
Founder decision: <direct link or accurately attributed explicit instruction>
Repository / authoritative branch:
Exact BASE_HEAD:
Development manager:
Task kind: scout | ship | other bounded operation
Objective and verified motivation / user value:
Authorized scope (allowed files/mechanisms/operations):
Preserved behavior / explicit non-goals:
Dependencies / concurrency constraints:
Branch/PR custody (existing or to be assigned by manager):
Validation / acceptance / evidence requirements:
Success / partial / null / failure interpretation where relevant:
Risk and governance classification:
Required review layers / independence:
Merge executor and separate authority requirements:
Limits (attempts, time, cost, calls, seeds, model/harness if mandated):
Stop / escalation / post-merge condition:
Coordination issue:
```

Record concrete fields before execution. Use exact immutable base; an unassigned branch/PR is not a license to duplicate one. No scope or merge authorization inferred from a template. No secrets. Preserve existing valid authorizations rather than rewriting them for v2. For Luna use its legacy required machine block instead.
