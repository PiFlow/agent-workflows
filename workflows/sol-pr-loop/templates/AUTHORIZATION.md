# Task authorization template

```text
Title / task ID:
Status: AUTHORIZED <specific stage> | PROPOSED (not authorized)
Founder decision: <direct link or accurately attributed explicit instruction>
Repository / authoritative branch:
Exact BASE_HEAD (authorization snapshot):
Base-advance policy: FIXED (default) | explicitly approved bounded current tip of named branch; define allowed intervening changes, protected paths/contracts/dependencies, limits and stop conditions; record actual dispatch base:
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
Merge executor / separate authority requirements:
Effective auto-merge posture and evidence: OFF | verified enforced landing hold (name exact review gates and owner grant); carry into actual manager brief, otherwise HOLD:
Limits (attempts, time, cost, calls, seeds, model/harness if mandated):
Stop / escalation / post-merge condition:
Coordination issue / adopted routing mode:
Authoritative task issue / PR or operational issue (when assigned):
```

Record concrete fields before execution. Use exact immutable authorization snapshot and verify actual spawn base under the explicit base-advance policy; an unassigned branch/PR is not a license to duplicate one. No scope or merge authorization inferred from a template. No secrets. Preserve existing valid authorizations rather than rewriting them for v2. For Luna use its legacy required machine block instead.
