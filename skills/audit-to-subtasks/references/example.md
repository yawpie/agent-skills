# Example: group by outcome, not source rows

Illustrative audit (not a real project):
- A-01 (High): order detail returns another tenant's order.
- A-02 (High): order cancellation accepts another tenant's ID; audit identifies the same missing ownership policy.
- A-03 (Medium): order writes have no idempotency contract; current stored records may contain duplicates.
- A-04 (Low): UI displays raw exception text.
- A-05 (Medium): audit suspects an outdated dependency but reports no version or lockfile evidence.

Possible plan after inspecting current source:

| Task | Findings | Depends on | Deliverable |
| --- | --- | --- | --- |
| T001 | A-01, A-02 | none | Enforce ownership consistently on both order operations, with negative and positive tests. |
| T002 | A-03 | none | Define compatible idempotency key/uniqueness policy and inspect existing duplicate records; record remediation decision. |
| T003 | A-03 | T002 | Add the approved data/contract changes and idempotent behavior, with migration and retry checks. |
| T004 | A-04 | none | Render safe UI errors without changing the response contract. |
| T005 | A-05 | none | Read resolved versions, verify the applicable advisory/behavior and produce a confirmed fix task, evidence of non-applicability, or a specific blocker. |

Do not split T001 just because two endpoints or several files change. Split T002/T003 only because the compatibility/data decision is a real prerequisite; if already known and a small change is safe, combine them. If T003 also changes the order service edited by T001, serialize them or define non-overlapping boundaries before scheduling. Do not make T004 wait on unrelated backend changes if it preserves the contract.

Example brief fragment for T001:
- Context: audit A-01 and A-02; the reported invariant is that a tenant can read/cancel only its own orders. Confirm actual authorization boundaries in the order operations.
- Change: use the shared ownership policy for both operations; retain authorized behavior and existing denial response convention.
- Accept: cross-tenant detail and cancellation are denied by the existing API convention; the denied cancellation leaves the order unchanged; the owner retains authorized access.
- Verify: run focused integration tests with two tenants and inspect persisted order state after denied cancellation. Discover exact test command from repo instructions.
