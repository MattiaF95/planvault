# plan-execute

## Responsibilities

1. Validate lifecycle state and plan structure before execution.
2. Execute the requested phase, task, or full plan from its REQ-IDs.
3. Preserve requirement text and update each existing completion marker in place.
4. Apply shared or phase-specific review checks when required.
5. Stop and return to plan-update if current evidence invalidates a confirmed plan decision.

## Scope

Execution intent is defined in `SKILL.md`. Determine the scope in this order:
- an explicitly named REQ-ID;
- an explicitly named phase or set of phases;
- the full plan's remaining active REQ-IDs when no narrower scope is stated.

Do not convert an execution request into an analysis-only response.

---

## Step 0 — Lifecycle and structure validation

Recovery exception: for a closed plan with PENDING, already-authorized
finalization, read its closure/retention section and resume Step 4 only. Do not
rerun validation or implementation, or reopen requirements.

Require the execution gate of `SKILL.md` (`ANALYSIS: COMPLETE`, `RETRIAGE: NO`)
and the standard six-field execution header in the authoritative file.

- **Single-file plan:** one file with lifecycle fields and header at the top,
  REQ-IDs with status markers, and a clear phase structure.
- **3-core-file plan:** `spec.md` (lifecycle fields and header), `plan.md`, and
  `tasks.md` (REQ-ID checklist), with no conflicting lifecycle values in
  `plan.md` or `tasks.md`. Optional support files such as
  `review-audit-template.md` may exist alongside.

On failure, stop and report exactly what is missing or inconsistent:
- lifecycle fields missing, inconsistent, or misplaced, or other structural
  problems → `plan-triage`;
- header missing or using custom fields → `plan-update` or `plan-triage`;
- `ANALYSIS: IN_PROGRESS` or a semantic problem → planning/`plan-update`;
- `RETRIAGE: REQUIRED` → `plan-triage`.

The lifecycle fields authorize execution only, not a completion claim; open
REQ-IDs stay tracked until implementation, verification, review, and required
evidence are complete.

### Status reconciliation

When execution starts or resumes in a new session, check the markers of the
REQ-IDs in scope against the repository before implementing. A `[ ]` outcome
already present is verified, not reimplemented; an `[x]` outcome absent from
code is reported and reopened. Correct markers only with evidence and report
each discrepancy.

### Planning decisions and runtime checks

Require the decisions defined by plan-draft and validated by triage (scenarios,
contracts, data and rollout, agent and verification strategy, documentation,
closure). Route missing decisions to plan-update/triage; do not invent them.

Before delegation, recheck available slots, supported models/effort,
authorization, and conflicts. Apply the minimum of user limit, runtime
capacity, and safe ready work, counting reviewers and black-box agents. Use the
recorded fallback if capacity is lower or models are unavailable. Delegated
work follows `coordination.md`: briefs, hand-back checks, mid-flight changes,
black-box tests, and review.

---

## Step 1 — Execution

### Mandatory execution loop

After lifecycle and structure validation succeed:

1. Read the authoritative plan once for the current session (for a 3-core-file
   plan, `spec.md`, `plan.md`, and `tasks.md` together).
2. Resolve the requested scope into an in-memory ordered cursor of active
   incomplete REQ-IDs, grouped into the plan's validated parallel batches
   within phase boundaries, dependencies, and integration order.
3. Set `PLAN_STATUS: IN_PROGRESS`, `CURRENT_REQ` to the first open item, and
   `COMPLETION_ALLOWED: NO`.
4. For each cursor item or batch: fix its contract first, then launch
   implementation and black-box test writing in parallel when delegated.
   Workers return hand-backs and do not edit the plan or commit. The
   coordinator integrates, audits each contract field in emitting and
   consuming code, runs the scenarios, and only then marks REQ-IDs complete.
   `CURRENT_REQ` stays a single coordinator-owned cursor item.
5. At the REQ-ID checkpoint, update its marker (Step 2), `CURRENT_REQ`, and
   `NEXT_ACTION`, then advance.
6. At each phase boundary, re-read the authoritative plan before the next phase.
7. Audit all REQ-IDs and exit criteria in scope once, at the end of the session.

Re-read the plan only when execution resumes in a new session, the scope
changes, a plan update is applied, a blocker changes the path, a phase boundary
is reached, or context is compacted.

Do not execute the same REQ-ID twice in a session unless verification failed
and a concrete fix was applied, or the user asks for a rerun. If the cursor
does not advance after one implementation/verification cycle, stop and report
the blocking condition.

A successful preflight is not an execution result. If prerequisites pass, begin
the first open REQ-ID immediately.

If one REQ-ID is blocked, record the blocker and continue with independent
REQ-IDs when safe. If no safe work remains, set `PLAN_STATUS: BLOCKED` and
preserve the exact resume action.

When an operation can fail partially, follow the plan's recovery action. If
the plan has none and the operation is risky, stop before proceeding
destructively and report the gap.

### Trust boundary

`ANALYSIS: COMPLETE` freezes confirmed decisions, not files. Read current code,
tests, configuration, diffs, and data whenever required to implement or verify
a REQ-ID. Do not reopen a confirmed decision merely to reconsider it. If
evidence contradicts a confirmed decision, a contract, or a known limit, or
reveals a limit not yet disclosed to the user, stop and go to `plan-update`.

### Implementation rules

- Execute one phase at a time unless the user requests more; follow plan order
  except for validated batches or documented dependencies.
- Implement each REQ-ID fully, including all necessary files, as one unit.
- If a requirement is materially ambiguous and the plan or repository cannot
  resolve it, ask one focused question rather than guessing.
- Do not skip, silently defer, or narrow an active REQ-ID, and do not implement
  future-phase requirements.
- Preserve pre-existing observable behaviour unless the plan changes it.

| | Necessary dependency | Unrelated improvement |
|---|---|---|
| **Required for correctness?** | Yes — the REQ-ID outcome is wrong or incomplete without it | No — the REQ-ID works correctly without it |
| **Action** | Implement inline; no new task or narrative row | Do not implement; flag to user if genuinely useful |
| **Creates new REQ-ID?** | Never | Only if user explicitly adds it to the plan |

Examples of necessary dependencies: a validation function needed by the
feature; a config key required to enable it; a type consumed by changed code.

---

## Step 2 — Update status in place

Change an existing row from `[ ]` to `[x]` only when:
- the outcome is implemented;
- its scenarios pass, including the adversarial ones planned;
- every contract field it declares is emitted and consumed;
- affected existing data is handled and verified with the rule's selector.

A red test is acceptable only with a recorded reason showing it does not affect
the required outcome, kept in an existing evidence field or the verification
artifact.

```markdown
- [x] REQ-N.M.n [original requirement text]
```

Do not append tasks, subtasks, recaps, or evidence bullets beneath rows or
narrate work after the list. Update an evidence field only when the plan
defines one, with a concise pointer. Otherwise keep evidence in verification
artifacts and summarize it in the response.

Use these states when the plan supports them:

```text
[ ] NOT_STARTED
[~] IN_PROGRESS
[!] BLOCKED
[x] COMPLETE
```

In-progress, blocked, partial, skipped, planned, or unverified work is not
complete. A blocked item includes blocker, evidence, required resolution, and
resume action.

A phase is complete only when every active REQ-ID is `[x]` and its outcome is
verified. The full plan is complete only when every active REQ-ID is `[x]`,
every exit criterion is checked with evidence, the rollout path has been
carried out (a step owned by the user or not runnable here, such as a release
or an E2E in an unavailable environment, keeps the plan `BLOCKED` with the step
as resume action, unless the plan records an accepted equivalent proof), planned documentation is updated
and consistent, no blocker or pending review remains, and the header says
`PLAN_STATUS: COMPLETE` and `COMPLETION_ALLOWED: YES`. The final audit
demonstrates the overall objective through an observable result.

---

## Step 3 — Review

After all active REQ-IDs in a phase are implemented:

1. Apply the phase's inline verification criteria.
2. If the phase references `[review-audit-template]`, require
   `review-audit-template.md` alongside the plan and apply it; phase-specific
   criteria add to it. Do not apply the template merely because it exists.
3. Delegated or not, the review follows `coordination.md` ("Review").

Fix normal implementation defects within the phase and rerun the relevant
verification. If review finds evidence that contradicts the plan itself, stop
and return to `plan-update`.

After review and plan-state updates succeed, create one atomic phase-level Git
commit when the repository uses Git and committing is authorized; do not
advance to the next phase until it succeeds. If committing is blocked, preserve
the implementation, report the blocker and resume action, and do not claim
final delivery.

---

## Step 4 — Close and finalize the full plan

Run this step only after all active REQ-IDs, required documentation, reviews,
and pre-closure exit criteria for the full plan are verified. Completing a
requested subset never archives or deletes a plan with remaining work.

1. Record closure in the authoritative plan: `PLAN_STATUS: COMPLETE`,
   `COMPLETION_ALLOWED: YES`, `CURRENT_REQ: none`, and `NEXT_ACTION` describing
   the recorded finalization action. Keep Finalization status: PENDING.
2. Apply only the recorded, authorized action to the exact listed artifacts.
   ARCHIVE: move core/support files together into the user-confirmed archive
   directory in the plan's repository; ask before creating or substituting any
   directory, including a per-plan subdirectory, unless already authorized; do
   not overwrite an existing archive; preserve links between plan files, rebase
   relative links, and update recorded external references. DELETE: require the
   recorded explicit user choice and preserve a closure/verification record at
   the declared durable location first. Do not remove unrelated contents.
3. Verify the originals are absent from the active location and that archive
   contents, retained evidence, and references are correct. Set Finalization
   status: DONE and `NEXT_ACTION: none` in the archived authoritative file, or
   record DONE in the retained closure record for DELETE. This administrative
   update does not reopen the plan.
4. If finalization fails, keep COMPLETE for the implementation and PENDING for
   finalization, recording the error and exact recovery action. Resume only the
   missing steps; never overwrite an archive or repeat deletion blindly.

Include finalization in the last phase commit when authorized, otherwise in a
separate scoped commit under the same authorization. Do not claim delivery
while finalization or its required commit is pending. Report the archive or
closure-record location in the final response.

---

## What not to do

- Do not reinterpret confirmed decisions without contradictory evidence or an explicit user request.
- Do not mark a phase or the plan complete because one scenario, test, or batch passed.
- Do not treat a diff review, a matching count, or a passing happy path as proof of the outcome.
- Do not create new REQ-IDs for necessary dependencies or add rows beneath existing REQ-IDs.
- Do not create, modify, or delete `review-audit-template.md` during implementation; Step 4 may move/delete it as a listed artifact.
- Do not redesign the plan structure during execution, and never set `RETRIAGE: NO`.
