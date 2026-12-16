# Output contract

Use plain Markdown, stable IDs, repo-relative links and paths, concise imperative bullets. Write only the files below; do not copy the entire audit into the package. Keep index metadata small enough to schedule from it alone.

```text
audit-remediation/
  INDEX.md
  T001-verb-object.md
  T002-verb-object.md
  ...
```

Use unique task IDs (`T001`, `T002`, ...; zero-pad to at least three digits). Keep filenames stable across revisions; never reuse retired IDs. Treat IDs in the templates as placeholders, not required tasks.

## INDEX.md

```markdown
# Remediation index

- Source: <audit path/title, revision/date or unknown>
- Target: <repo, revision or unknown>
- Scope: <audit scope and key constraints>

## Findings

| ID | Severity (source) | Evidence / finding | Disposition | Tasks |
| --- | --- | --- | --- | --- |
| <original ID or generated F001> | <source severity or unknown> | <source item/location + concise claim> | <disposition + reason if necessary> | <task IDs or none> |

## Tasks

| ID / brief | Priority | State | Depends on | Blocker |
| --- | --- | --- | --- | --- |
| [T001: <verb + outcome>](T001-verb-object.md) | P1 | ready | none | none |

## Execute

- Start with the highest-priority ready task; read its brief, relevant source and repo rules.
- Respect dependencies, scope and verification criteria. Reread affected briefs if a predecessor changes their assumptions.
- Serialize tasks with overlapping write surfaces unless the plan explicitly establishes independent boundaries. List known conflict groups by task ID in this section; ready does not imply safe to run concurrently.
- Mark done only after recording actual acceptance/check results; if checks are blocked or reality differs from the plan, update state and record the gap, then re-evaluate dependents.
```

Finding dispositions:
- `planned`: one or more linked tasks are intended to address the finding.
- `investigate`: evidence is insufficient; link a decision-producing task.
- `duplicate of <ID>`: link the canonical finding and its task IDs.
- `defer proposed`: not scheduled; give reason and approval needed.
- `accepted risk` / `out of scope`: require an explicit user/audit decision or documented scope basis.
- `not reproduced`: give evidence and its limits; retain follow-up if uncertainty remains.
- `resolved`: use only with actual verification evidence (e.g., pre-existing fix or previously completed plan).

Task states:
- `ready`: no unfinished predecessors, external blockers or known unmet preconditions.
- `waiting`: at least one unfinished predecessor (list IDs).
- `blocked`: unresolved external blocker or required decision (state it).
- `done`: verified completion; retain a reference to evidence below.
- `superseded`: retained historical task; link replacement, do not schedule.

Priority and state live in the index; no duplicate fields in briefs. Separate severity from priority. List direct dependencies, not all transitive predecessors. If a task has both dependency and external blockers, use blocked and list both. List ready work in priority order or mark a deterministic tie-breaker. Use unknown explicitly for unverified metadata. Add a short completion/history section to the index only if needed, with task IDs and evidence references.

## Task brief (TNNN-verb-object.md)

```markdown
# T001: <verb + desired outcome>

- Findings: <finding IDs or prerequisite/verification and related finding IDs>
- Depends on: <direct TNNN IDs or none>
- Type: <fix | investigate | verify | contain | migrate>

## Context

- <observed/reported behavior, impact and relevant evidence/source anchor>
- <target invariant; prerequisite output if applicable>

## Change

- Scope: <known or candidate paths/symbols; allowed boundaries>
- <focused change or investigation procedure; concrete deliverable>
- Exclude: <unrelated work or protected contracts, if relevant>

## Accept

- [ ] <observable expected behavior/decision>
- [ ] <regression/negative/edge case, if relevant>

## Verify

- <known check or manual procedure> -> <expected result>
- <if exact command unknown: discover it via repo instructions/package scripts; run the relevant check>
```

Keep Context to the minimum local evidence needed, with audit references (path + section/ID) and target paths/symbols where known. Do not invent code references. For an investigation, require evidence and a decision (confirmed with follow-up task, disproved with evidence, or still blocked with specific missing information). For migration/containment, include safety checks and rollback/exit conditions. Each acceptance item must be verifiable by a listed check or deliverable inspection. Add a short conditional note only if it changes execution. Do not use generic acceptance like "works correctly" or "all tests pass" alone.

When implementation is later authorized, an agent may update task states and add concise check evidence in the index. A finding is not resolved just because one of several linked tasks is done. Verify the finding's original impact is eliminated or handled by an explicitly approved disposition.
