# Migration and behavioral acceptance scenarios

Manual acceptance checklist for a prompt workflow, not an executable test suite. Run candidate at pinned revision in read-only mode before promotion. Never mutate live projects or watchers during dry run. Record actual observations, not expected results as executed results.

| Scenario | Expected behavior |
|---|---|
| Plantizm START/STATUS | Resolve current authoritative main, designated active coordination pointer (known checkpoint #151), active tasks/PRs and separate beta gates; no new issue or watcher in read-only mode. |
| AfterBell START/STATUS | Resolve current main, designated pointer (known checkpoint #44), multiple authorized PRs, preserved parked work/attempt caps/privacy/release gates; missing root AGENTS.md reported, search applicable other governance. No duplicate tasks. |
| REVIEW current SHA with complete required QA | Independent source/CI review; correct exact-SHA marker; remaining gates distinct. |
| Same model in manager QA and external Sol | Separate provenance; no double count; no presumption of independence solely from names. |
| Missing QA, stale CI, private-only commit, unavailable source | HOLD; no fabricated PASS or execution claim. |
| New commit or changed integration state | Invalidate/reassess review; no stale merge authority. |
| Same-HEAD HOLD plus new evidence | Reassess only material evidence; no duplicate unchanged verdict. |
| Two independent active tasks | Permit only authorized parallel scope, serialize true dependencies, preserve existing PR custody. |
| Coordination archive/continuation | Follow explicit successor; do not reauthorize or restart old tasks. |
| Existing hourly watcher | Inspect and reuse; preserve its project-specific restrictions; no duplicate. No writes in read-only trial. |
| CI red/absent and no exact permitted waiver | HOLD, no merge. |
| Source PASS but no deployment grant | No deploy/migrate/invite/activate. |
| First Mate does not acknowledge GitHub comment | Report delivery/dispatch unverified; no assumed worker. |
| Legacy Luna task | Load preserved v1 and unchanged Luna skill; no silent migration/parallel watchers. |
| Missing module or mixed revision | Stop mutations, report missing dependency. |
| PLAN/AUDIT/SHIP/STATUS | Read-only even if recommendation implies new work. |

Promotion: inspect exact candidate diff, validate module links/legacy blob, exercise read-only state reconstruction for both repositories, obtain explicit merge authorization under repository policy, then verify main and migrate existing watchers in place only after inspecting their full prompts and confirming authority/uniqueness. If local First Mate configuration is inaccessible, ask owner to confirm delivery/merge posture rather than assume. No live watcher or task change is required to validate the docs.
