# Agent guidance

## Implementation standards

These engineering rules apply to staged, one-shot, and Direct work. Before adding markup, styles, helpers, behavior, or API payloads, inspect existing implementations and reuse or extend canonical components/contracts; record source paths and reasons for necessary new equivalents in the task's existing record. Define the normal-entry outcome and required failure/retry recovery, resolve material risks before dependent work, and stay within authorized scope. Verify affected consumers and the relevant user/environment, disclose missing evidence, and review the diff for duplication, scope, and documentation before completion. Apply proportionate document-integrity checks to documentation-only work. Skipping Railspike planning does not waive these rules or automatically enroll a Direct task in Railspike or an effort study.

## Railspike

Use Railspike by default when a task would benefit from comparing approaches, staged planning, or work across sessions, unless the user opts out. Read `docs/railspike/RAILSPIKE.md` and begin the appropriate planning step; wait for each required `Approved Step N`, then follow the approval commit gate before advancing. Small, straightforward changes can proceed directly outside Railspike. For explicitly requested, bounded Railspike one-shot execution, use its one-shot workflow: create a feature branch, write a plan recording actual authorization, commit it before implementation, then commit the work with the updated plan (unless commits are explicitly prohibited); questions and plan references grant no new authority. Honor a decline for the same task without repeated offers. This guidance does not approve implementation.
