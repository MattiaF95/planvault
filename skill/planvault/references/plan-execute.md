# plan-execute

## Responsibilities

1. Validate lifecycle state and plan structure before execution.
2. Execute the requested scope from its REQ-IDs, flow by flow and wave by wave when the plan defines flows.
3. Coordinate workers when work is delegated: briefs, hand-back checks, contract changes, reviews.
4. Update completion markers and header fields in place, nothing else.
5. Stop and return to plan-update when evidence invalidates a confirmed decision.
6. Close the full plan and apply its recorded retention action.

## Execution scope

Take the scope in this order: an explicitly named REQ-ID; an explicitly named
phase or set of phases; otherwise the remaining active REQ-IDs of the full plan.
Never turn an execution request into an analysis-only answer: a successful
preflight is not a result, so start the first open item immediately.

---

## Step 0 — Validation

Closed plan with PENDING, already-authorized finalization: read its closure
section and resume Step 4 directly, without validating or executing open work.

Otherwise require `ANALYSIS: COMPLETE` and `RETRIAGE: NO` in the authoritative
location (top of the single file, or `spec.md`), the six-field execution header,
REQ-IDs with status markers, a clear phase structure, and the planning sections
defined by plan-draft (Flows, Contracts and Hub files only when the plan has
flows). In a three-core-file plan, `tasks.md` holds the checklist and `plan.md`
and `tasks.md` define no lifecycle values.

| Problem | Action |
|---|---|
| `ANALYSIS: IN_PROGRESS` | Stop; resolve the open decisions (SKILL.md, routing rule 4). |
| `RETRIAGE: REQUIRED`, missing core file, lifecycle fields missing or duplicated | Stop; run plan-triage, then continue if it leaves the plan executable. |
| Header field missing, renamed or with a non-standard value; missing link between core files | Repair inline (non-semantic, covered by the execution request) and continue. Use the values the plan's state implies; if a value needs a decision, stop and use plan-update. |
| A required planning decision is missing (agent strategy, verification, ledger, closure) | Stop; route to plan-update. Never invent it during execution. |
| Requirement contradicted by current evidence | Stop; route to plan-update. |

Before delegating, recheck available slots, supported models and effort,
authorization and file conflicts. Effective concurrency is the minimum of the
user limit, runtime capacity and ready safe work; reviewers and black-box
agents count. Use the
recorded fallback when capacity is lower or a model is unavailable.

---

## Step 1 — Execution loop

1. Read the authoritative plan once for the session (for a three-core-file plan,
   `spec.md`, `plan.md` and `tasks.md` together) and the project rules it lists.
   When resuming, check the scope's markers against the repository: a `[ ]`
   already implemented is verified, not reimplemented; an `[x]` missing from the
   code is reopened with evidence and reported.
2. Build an in-memory cursor over the scope: the incomplete REQ-IDs in plan
   order or, with flows, the incomplete flows ordered by wave. A flow is ready
   when every contract it consumes is READY; ready flows of one wave may run in
   parallel up to the effective concurrency; a waiting flow delays no other flow.
3. Update the header (see Header transitions).
4. For each ready flow, one worker (or the coordinator inline, only when no worker can be launched) applies every
   change of the flow file by file in one pass. The coordinator applies the
   flow's hub entries, checks the hand-back, runs the flow's verification and
   marks each REQ-ID individually after its own verification passes. Builds and
   tests run only when no worker is editing that checkout, on the integrated
   code: with parallel flows in one checkout, integrate the wave first.
5. Update `CURRENT_REQ` and `NEXT_ACTION`, advance the cursor, and continue
   without rereading the whole plan.
6. At each phase boundary run Step 3, then re-read the plan before the next phase.
7. At the end of the session audit every REQ-ID and exit criterion of the scope once.

Re-read the plan only when a new session starts, the scope changes, an update is
applied, a blocker changes the path, a phase boundary is reached, or context is
compacted. Do not execute a REQ-ID twice in a session unless its verification
failed and a concrete fix was applied, or the user asks.

If one item is blocked, mark it `[!]` with blocker, evidence, required
resolution and resume action, and continue with independent items. When no safe
work remains, set `PLAN_STATUS: BLOCKED` and `EXECUTION_READINESS: BLOCKED`.

When an operation can fail partially (migration, bulk change), follow the plan's
recovery action; if none exists and the operation is risky, stop before acting
destructively and report the gap.

### Main path first

- Implement the main path of every REQ-ID in scope, with its acceptance case,
  before hardening any of them. Progress is measured on REQ-IDs, not on findings.
- A finding (defect, review remark, black-box result, idea) is **fixed now** only
  if it breaks a REQ-ID's outcome in normal use, loses or corrupts data, opens a
  security or ownership hole, or regresses existing behavior.
- Every other finding is **noted**: one line in the plan's "Noted findings"
  section (case, effect, where), then continue. It creates no REQ-ID, does not
  keep a REQ-ID or phase open, and starts no fix round. If unsure whether a case
  is rare, note it, unless data, security or a regression is involved.
- A failing test case that covers only a noted finding keeps its expected value;
  mark it skipped with a reference to the note.
- Put these rules in every worker prompt. Show the noted findings to the user at
  the end of the session: only the user turns one into planned work.

### Scope and implementation rules

- Execute one phase at a time unless the user requests several phases or the
  full plan. Never implement future-phase requirements silently.
- A REQ-ID may touch any number of files; implement them together as one unit.
- Implement the requirement as written. Preserve pre-existing behavior unless
  the plan changes it.
- Necessary dependencies (required for the outcome to be correct: a validation
  function, a config key, a type) are part of the REQ-ID: implement them inline,
  without new REQ-IDs or rows. Unrelated improvements are not implemented; flag
  them to the user if useful.
- If a requirement is materially ambiguous and the plan and repository cannot
  resolve it, ask one focused question instead of guessing.

### Trust boundary

`ANALYSIS: COMPLETE` freezes confirmed decisions, not files. Read current code,
tests, configuration and diffs whenever needed. Do not reopen a confirmed
decision merely to reconsider it. If evidence contradicts a confirmed decision,
a contract or a known limit, or reveals a limit not yet disclosed to the user,
stop and use plan-update.

---

## Coordination

These rules apply whenever work is delegated. The coordinator owns decisions,
plan writes, hub files, ledger documents, integration and Git; workers own only
their flow's files. When the user asks for an orchestrating coordinator, it
delegates implementation, research and test runs, and may name one integrator
worker as the only writer of hub files and ledger documents for the batch; it
keeps decisions, plan writes, hand-back checks and Git.

**Launching a flow.** Run a preflight: owned files and consumed contracts must
match the brief. For a first launch, compare with the state the brief assumed;
for a flow reopened by an update, compare with the current files and the updated
brief. On mismatch the flow is STALE: refresh its brief through plan-update
before launching.

**Worker prompt.** It is the worker's only context, written from the plan, never
from conversation memory. It is sent as the worker's task, not saved as a plan
file. For a flow reopened by an update, the brief states what changes compared
with the existing implementation:
1. the flow brief with its REQ-IDs, test table rows, and consumed contracts
   inlined verbatim;
2. files it owns (the only ones it may modify) and files or areas it must not
   touch;
3. what to read (exact files, sections, entry points) and what not to read;
4. the confirmed decisions and known limits that constrain it, not to be reopened;
5. the fixtures it needs; it never guesses identifiers, and stops to ask when
   one is missing;
6. the checks to run, the environment it may use, and the project test rules;
7. the hand-back format below.

**Hand-back.** Each worker returns: files changed and the REQ-IDs they serve;
contract fields emitted or consumed, with their location; deviations,
assumptions and anything left undone; commands run with their actual result
(pass, fail, or not run and why); open questions and suspected defects outside
its scope; project documents impacted (path and one line). Before integrating,
the coordinator checks the hand-back against the brief and the contracts: a
missing field, an unlisted assumption, or a check not run keeps the affected
REQ-ID open.

**Contracts.** When a producer flow completes, it records the real interface and
runs the contract check (every field of Interface and Example, error case
included, is located in the producer's code); the coordinator then sets
the contract READY and consumers may start. The producer's REQ-ID is complete
when its contract check passes; each consumer's REQ-ID stays open until every
field it consumes is located in its code, even when the consumer runs in a
later phase. For a consumer outside the repository, record the alternative
evidence used (published contract, compatibility test, or a pending check).

**Changes while workers run.** When a contract, decision or test case changes:
apply it through plan-update first (the contract becomes CHANGED); send the
change to every affected worker, or stop and relaunch it with a new brief when
its scope changes; reject hand-backs built on the previous version until they
are reconciled. Workers never change a contract or decision themselves: they
stop their own flow and report the evidence; other flows continue unless they
consume what changed. A CHANGED contract returns to READY only after the
producer passes the contract check again.

**Black-box tests.** Written from the frozen test table, in parallel with the
implementation when delegated, through public interfaces only, by an agent that
does not read implementation internals and receives the public fixtures in its
prompt; they run once the flow is integrated. Their aim is to find flaws, not to confirm the happy
path; what they find is fixed or noted under "Main path first". The black-box agent never fixes product code. Without delegation, the
coordinator writes them from the scenarios before reading the implementation
diff.

**Structured orchestration.** If the client offers a workflow or orchestration
tool, propose it only for a phase with several dependent stages, show stages and
contracts first, and run it only after the user opts in.

### Tests and failures

- Write a flow's tests together from its frozen test table. Never change an
  expected value to make a run pass: a mismatch is a defect of the code or of
  the contract, and only plan-update changes the table.
- Default timing, unless project test rules say otherwise: targeted tests once
  after the flow; black-box checks after the flow is integrated; each required
  E2E once after its wave is integrated (the coordinator may drop an E2E already
  covered and records why); the broader suite once at the phase boundary.
- Classify every failure: product defect (fix or note it, see "Main path first"), test defect (fix or remove
  the test), environment problem (record it, retry once when worthwhile).
- Fix all failures of a run in one grouped pass, then rerun only the failed
  cases. At most two fix rounds per flow: what is still failing is marked `[!]`
  with evidence and reported; a further round needs the user's decision.
  Meanwhile continue with the other flows.

---

## Step 2 — Update state in place

Allowed plan edits during execution: REQ-ID markers, exit-criterion and
final-delivery checkboxes, header fields, contract status, a flow's STALE note,
an evidence field only when the plan defines one, one-line entries in "Noted
findings" (create the section before Closure and retention if missing), and at Step 4 the Destination,
Authorization and Artifacts fields of Closure and retention. Preserve requirement text.
Do not add tasks, subtasks, evidence bullets, recaps or execution summaries;
leave evidence in verification artifacts and summarize it in the response.

Markers: `[ ]` not started · `[~]` in progress · `[!]` blocked (with blocker,
evidence, required resolution, resume action) · `[x]` complete. Only `[x]` is
complete, and only after implementation and its required verification pass.

### Header transitions

| Event | Header |
|---|---|
| Session starts | `PLAN_STATUS: IN_PROGRESS`, `EXECUTION_READINESS: READY`, `EXECUTION_SCOPE` = requested scope, `CURRENT_REQ` = first open item, `COMPLETION_ALLOWED: NO` |
| Item completed | `CURRENT_REQ` and `NEXT_ACTION` = next open item |
| Phase done, work remains | `PLAN_STATUS: OPEN` when the session ends here, `NEXT_ACTION` = first item of the next phase |
| No safe work left | `PLAN_STATUS: BLOCKED`, `EXECUTION_READINESS: BLOCKED`, `NEXT_ACTION` = resume action |
| Conflict with a confirmed decision | affected item `[!]`, `PLAN_STATUS: BLOCKED`, `EXECUTION_READINESS: BLOCKED`, `CURRENT_REQ` unchanged, `NEXT_ACTION` = "resolve D-n with the user"; then plan-update |
| Blocker resolved | `PLAN_STATUS: IN_PROGRESS`, `EXECUTION_READINESS: READY` |
| Plan closed (Step 4) | `PLAN_STATUS: COMPLETE`, `COMPLETION_ALLOWED: YES`, `CURRENT_REQ: none`, `NEXT_ACTION` = finalization action; `EXECUTION_READINESS` unchanged |
| Finalization done | `NEXT_ACTION: none`, Finalization status: DONE |

A phase is complete when every active REQ-ID is `[x]` and its outcome is
verified. The full plan is complete only when every active REQ-ID of every phase
is `[x]`, every exit criterion is checked, no blocker or review remains, the
recorded rollout is carried out, and the overall objective is shown by an
observable result. A rollout step owned by the user or not runnable here keeps
the plan BLOCKED with that step as resume action, unless the plan records an
accepted equivalent proof. A diff review, a matching count or a happy path alone
is not proof. One phase, test or batch
passing never completes the plan.

---

## Step 3 — Review, documentation and commit (each phase)

**Review.** A fresh reviewer (a new agent, or a clean context without the
conversation history) receives the REQ-IDs, test table, contracts, rollout and
the diff. It checks what is missing, not only the changed lines: fields not
emitted or not consumed, cases without a test, existing data the new rule
affects but the change does not handle, rollout steps nobody performs, files
changed outside the flow's ownership. With flows: one review per flow, plus one
integration review per phase limited to contracts and hub files when flows share
them. Without flows: one review per phase. Reviewers count against the
concurrency limit. If no reviewer can be launched, the coordinator runs the same
checklist after re-reading the plan, starting from requirements rather than the
diff, and states in the response (not in the plan) that the review was not
independent.

If a phase references `[review-audit-template]`, apply `review-audit-template.md`
as well, plus any phase-specific criteria; never apply it only because the file
exists. Fix or note each finding under "Main path first", then rerun the checks of
what was fixed: one review and one fix pass per flow, not a loop. A
finding that contradicts the plan itself stops execution and goes to
plan-update.

**Documentation.** Apply the ledger rows whose checkpoint is this phase, once
per document with all accumulated changes, and verify their consistency
criterion. In the last phase, also apply the rows scheduled for closure before
Step 4. New impacts go through plan-update.

**Commit.** Commit only when the repository uses Git and committing is
authorized by the user or by repository rules; the plan's commit order alone is
not authorization. Then create one phase-level commit after review and state
updates, and do not start the next phase until it succeeds. When committing is
not authorized, continue and report the uncommitted changes. The plan file goes
into the phase commits when the repository tracks plans; otherwise it stays out
of them and is committed only with finalization. For the last phase,
close and finalize first (Step 4) and include finalization in the same commit.
A phase reopened by an update gets a new commit, never an amend of a pushed one.

---

## Step 4 — Close and finalize the full plan

Run only after every active REQ-ID, required document, review and exit criterion
of the full plan is verified. Completing a subset never archives or deletes a
plan with remaining work.

1. Record closure (see Header transitions). Keep Finalization status: PENDING.
2. If the destination is still "to confirm", ask now. Apply only the recorded,
   authorized action to the listed artifacts. ARCHIVE: move core, flow and
   support files together into the confirmed directory of the plan's
   repository; never create or substitute a directory without explicit
   authorization; never overwrite an existing archive; preserve links between
   plan files, rebase relative links to repository files, update the recorded
   external references, and remove the plan directory only if it is left empty
   and was created for this plan. DELETE: require the recorded explicit choice
   and save a closure and verification record at the declared durable location
   before removing anything. Never remove unrelated files.
3. Verify the originals are gone and the archive, retained evidence and
   references are correct. Rewrite the Artifacts field with the archived paths. Set Finalization status: DONE and `NEXT_ACTION: none`
   in the archived authoritative file (for DELETE, in the retained record). This
   update does not reopen the plan.
4. If finalization fails, keep COMPLETE for the implementation and PENDING for
   finalization, record the error and the recovery action, and resume only the
   missing steps later. Never repeat a delete or overwrite an archive blindly.

Report the archive or closure-record location in the final response. Delivery is
not complete while finalization or its authorized commit is pending.

---

## What not to do

- Do not execute when `ANALYSIS` is not `COMPLETE` or `RETRIAGE` is not `NO`;
  never set `RETRIAGE: NO`.
- Do not launch a flow whose consumed contract is not READY.
- Do not change expected test values to make a run pass.
- Do not mark anything complete without implementation and verification, or
  report completion while any active item is open, blocked, partial or skipped
  (test cases skipped for a noted finding do not count).
- Do not create REQ-IDs or rows for necessary dependencies.
- Do not redesign the plan structure or edit `review-audit-template.md` during
  execution; route structural changes to triage or update.
- Do not edit ledger documents outside their checkpoint. Workers never edit the
  plan or commit; only the integrator edits hub files and ledger documents.
