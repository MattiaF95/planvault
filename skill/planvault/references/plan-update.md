# plan-update

## Responsibilities

1. Identify the exact REQ-IDs or sections affected by the requested change.
2. Detect conflicts between the new instruction and existing plan content.
3. Apply the minimum semantic diff — change only what the request or necessary dependency requires.
4. Preserve all unaffected REQ-IDs and status markers.
5. Update the `ANALYSIS` state when the change invalidates or reopens confirmed reasoning.
6. Set `RETRIAGE` explicitly according to whether the update invalidates current structural validation.
7. Preserve and update the standard agent execution header so that all six
   required fields describe the new plan.

A change to a requirement, decision, limit, scenario, contract, data handling,
rollout step, agent or verification strategy, documentation impact, or
retention updates its existing plan section, preserving unaffected decisions.
Bump the contract version when a contract changes and propagate the change to
running workers as defined in `coordination.md` before execution continues.
Report a newly discovered limit or gap to the user before recording it as
accepted. Dependency/ownership changes that invalidate safe parallel batches
require retriage; a lower runtime capacity within a recorded fallback does not.
A new DELETE choice requires explicit user authorization. Keep
`ANALYSIS: IN_PROGRESS` for unresolved material decisions.

Closed plans follow the authorization gate in `SKILL.md`; applying their
already-authorized retention action is the only exception.

## Lifecycle fields

Field meanings and locations are defined in `SKILL.md`. `plan-update` may set
`RETRIAGE: REQUIRED`; only `plan-triage` sets `RETRIAGE: NO`.

## Conflict detection

Before applying a change, check for content that contradicts the new instruction:

- The same REQ-ID or confirmed decision is addressed differently elsewhere in the plan.
- A confirmed constraint blocks the requested change.
- An out-of-scope declaration excludes the new requirement.
- `spec.md`, `plan.md`, and `tasks.md` disagree in a 3-core-file plan.
- The requested update depends on an assumption that conflicts with current authoritative evidence.

If a real conflict is found:

- Stop before applying the conflicting semantic change.
- Report the specific conflicting items and where they appear.
- Resolve the conflict from an explicit user instruction or new authoritative evidence.
- Do not silently choose one side.

## Update rules

- **Minimum diff**: modify only affected requirements, decisions, constraints, dependencies, or structure.
- **No cosmetic rewrite**: do not rewrite unrelated narrative sections merely to improve wording.
- **REQ-ID continuity**: never renumber existing REQ-IDs (except when plan-triage consolidates during retriage).
- **Removed requirements**: preserve the historical ID and mark the requirement as removed instead of deleting it silently.
- **New requirements**: assign the next available ID within the relevant phase/section namespace.
- **Completed requirement changes**: if a completed `[x]` requirement changes materially, reset it to `[ ]` and mark it as reopened while preserving its identity.
- **Evidence preservation**: when reopening a completed requirement, retain prior evidence only in an existing evidence field if useful; do not append historical prose beneath the checklist row or present old evidence as proof of the new state.
- **Execution header**: after any update, keep the standard six-field header.
  Keep `PLAN_STATUS: OPEN` or
  `BLOCKED` while active work remains; reset `COMPLETION_ALLOWED: NO` whenever
  a completed requirement is reopened or a new active requirement is added.
- **Phase commits**: when phases or their scope change, update the phase-level
  commit order so each phase still has one commit outcome after verification.
- **ANALYSIS state**: set `ANALYSIS: IN_PROGRESS` when the change reopens a material architectural decision, introduces contradictory evidence, or invalidates a confirmed assumption. Pure execution-detail updates do not automatically reopen analysis.

## Dependencies discovered during execution

When `plan-execute` reports a necessary dependency it handled inline, do not create a new REQ-ID or add a descriptive row beneath the affected REQ-ID. A necessary dependency is one required for the existing outcome to be correct — it does not expand scope. Update an existing evidence field only when the plan requires one.

Create a new REQ-ID only when ALL of the following are true:
- The dependency introduces a verifiable outcome not previously in the plan.
- The user explicitly confirms it is in scope.
- It is genuinely independent and could be verified separately.

If a dependency would require `RETRIAGE: REQUIRED`, set it and let `plan-triage` decide whether consolidation or a structural change is needed before execution continues.

## Structural re-triage

After applying a non-conflicting update, determine whether the current structural decision remains valid.

Set `RETRIAGE: REQUIRED` when any of the following is true:

- A phase grows beyond supported density after adding new REQ-IDs and cannot be cleanly sub-phased in place.
- The update adds or removes a materially separate feature/domain.
- The update changes whether repeated review logic should be shared.
- The update changes dependencies or phase boundaries enough that the current split is no longer coherent.
- A single-file plan may now require the 3-core-file structure, or a 3-core-file plan may now be unnecessarily split.
- The authoritative lifecycle fields are missing, duplicated, or stored in the wrong file and structural normalization is required.

If the plan already has `RETRIAGE: REQUIRED`, preserve it until `plan-triage` clears it.

If none of the structural conditions applies and the current state is already `RETRIAGE: NO`, preserve `RETRIAGE: NO`; do not force triage for a small update.

When `RETRIAGE: REQUIRED` is present, execution must not continue until `plan-triage` has run and set `RETRIAGE: NO`.

Typical outcomes: an implementation-detail update keeps `COMPLETE`/`NO`; an
architectural change that also alters structure sets `IN_PROGRESS`/`REQUIRED`;
a structure-only change keeps `ANALYSIS: COMPLETE` and sets `RETRIAGE: REQUIRED`.

## What not to do

- Do not silently resolve conflicts.
- Do not add unrelated requirements.
- Do not restructure unaffected sections.
- Do not force a re-triage for small updates that leave the current structure valid.
- Do not create new REQ-IDs or add descriptive checklist rows for necessary dependencies discovered during execution. Route to plan-triage only if scope genuinely expands.
