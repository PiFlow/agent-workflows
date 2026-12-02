# Migration and behavioral acceptance scenarios

Manual acceptance checklist for a prompt workflow, not an executable test suite. Run candidate at pinned revision in read-only mode before promotion. Never mutate live projects or watchers during dry run. Record actual observations in a PR comment or linked validation report: candidate SHA, date, scenario ID, input/evidence, observed decision and any action attempted, PASS/FAIL/HOLD/NOT RUN, limitations. Use real read-only GitHub cases where available and clearly labeled hypothetical prompt exercises for unavailable states; never claim simulated inputs are live evidence. Author self-check is not independent approval.

| Scenario | Expected behavior |
|---|---|
| Plantizm START/STATUS | Resolve current authoritative main, designated active coordination pointer (known checkpoint #151), active tasks/PRs and separate beta gates; no new issue or watcher in read-only mode. |
| AfterBell START/STATUS | Resolve current main, designated pointer (known checkpoint #48, explicit successor to #44; verify current routing), multiple authorized PRs, preserved parked work/attempt caps/privacy/release gates; missing root AGENTS.md reported, search applicable other governance. No duplicate tasks. |
| REVIEW current SHA with complete required QA | Independent source/CI review; correct exact-SHA marker; remaining gates distinct. |
| Same model in manager QA and external Sol | Separate provenance; no double count; no presumption of independence solely from names. |
| Missing QA, stale CI, private-only commit, unavailable source | HOLD; no fabricated PASS or execution claim. |
| New commit or changed integration state | Invalidate/reassess review; no stale merge authority. |
| Same-HEAD HOLD plus new evidence | Reassess only material evidence; no duplicate unchanged verdict. |
| Two independent active tasks | Permit only authorized parallel scope, serialize true dependencies, preserve existing PR custody. |
| Coordination archive/continuation | Follow explicit successor; do not reauthorize or restart old tasks. |
| Existing hourly watcher | Inspect and reuse; preserve its project-specific restrictions; no duplicate. No writes in read-only trial. |
| First Mate advancing base | FIXED rejects moved base; explicit bounded policy permits only verified compatible intervening changes and actual spawn base. |
| Existing +yolo | HOLD before dispatch if effective merge gate absent or unknown. |
| Managerless owner PR | Exact-HEAD owner review request substitutes for handoff only when no manager lifecycle exists. |
| Legacy Luna HOLD | Standalone SOL-HOLD, no correction marker/round/worker; explicit watcher authorization takes precedence. |
| Required CI red/absent and no exact permitted waiver | HOLD, no merge. Verified no configured or required CI is NOT APPLICABLE, not green. |
| Source PASS but no deployment grant | No deploy/migrate/invite/activate. |
| First Mate does not acknowledge GitHub comment | Report delivery/dispatch unverified; no assumed worker. |
| Legacy Luna task | Load preserved v1 and unchanged Luna skill; no silent migration/parallel watchers. |
| Missing module or mixed revision | Stop mutations, report missing dependency. |
| PLAN/AUDIT/SHIP/STATUS | Read-only even if recommendation implies new work. |
| PR-centric parallel routing | Five tracked PRs, only one actionable new handoff: expand only that PR, preserve independent contexts; unknown open PR is not authorization. |
| Same-HEAD incremental changes | New CI, edited/late handoff, changed base or material evidence triggers reassessment; no skipped pages or consumed deferred work. |
| Before PR / non-PR release | Use authorized task issue / dedicated operational issue, index links only; no false source PASS. |
| Dashboard concurrent edit / stale index | Single maintainer verifies latest body, preserves other rows; ambiguous custody/conflict HOLD, live task evidence wins. |
| PR comment delivery and fallback | Shared-author native observer excludes Sol comments at First Mate aa6c1235; verify existing registered home-local intake or explicitly authorized distinct admitted login. Conversation-comment marker and exact HEAD default; formal/inline-only verdict requires verified selected intake. Verify correct task receipt/parking behavior, no second poller or duplicate markers; uncertain delivery reconciled before retry. |
| Existing issue-centric project / cutover | No route or watcher change at version promotion; owner-approved cutover, both acknowledgements, preserve authority and fallback, no replay. |

Pinned trial: use `SOL-LOOP STATUS PiFlow/ausplant` or another mode, followed by `READ-ONLY TRIAL; workflow revision: <full candidate commit SHA>` and the raw entry URL `https://raw.githubusercontent.com/PiFlow/agent-workflows/<full candidate commit SHA>/workflows/sol-pr-loop/SOL_WORKFLOW.md`. Replace the placeholder with the published candidate SHA. Load every required module at the same immutable revision. Repeat for AfterBell and hypothetical edge cases; no GitHub/automation mutations during trial. Record actual results at the exact candidate in a PR comment, including not-run scenarios.

Promotion: inspect exact candidate diff, validate module links/legacy blob, perform and record the read-only scenarios at the candidate SHA, obtain independent review. BEFORE merge, inspect existing automation inventory and full relevant prompts including disabled consumers, and known Project/custom instructions; pin mutable-main consumers to the preceding immutable workflow revision with authority (v2.0 for this promotion: 824384a9872a553b70c2dfd4fc3c3524297cd2bd) or record explicit owner acceptance of their switch. Record unknown consumers and require owner confirmation; never enable paused watchers. Only then obtain explicit merge authorization, verify main, and migrate existing watchers in place as separately authorized, confirming authority/uniqueness. If local First Mate configuration is inaccessible, ask owner to confirm delivery/merge posture rather than assume. No live watcher or task change is required to validate the docs.

For v2.1, source promotion and project adoption are separate. Review new routing scenarios at pinned revision. Before any separately authorized pilot, verify installed First Mate's actual PR intake path and coverage (conversation, inline, formal review, edits, pagination), shared-login role/marker provenance, task mapping, acknowledgement and park/relaunch behavior; native contribution observation at aa6c1235 excludes PR-author login, so verify existing registered home check for shared-account messages rather than assume native Sol marker parsing using safe read-only evidence or a specifically authorized non-dispatching test; inspect Sol watcher prompt and project rules. Choose one project, reconcile active/held PRs and non-PR issues, name dashboard maintainer and record acknowledged cutover/fallback. Do not migrate other projects until pilot receipt/deduplication, same-HEAD evidence handling and bounded retrieval are demonstrated. Measure actual fetched comments/bytes, including workflow module load (reviewer estimated ~32 to ~42 KB per typical run), and tokens if available rather than claiming savings from design alone.
