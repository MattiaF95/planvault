---
name: planvault
description: Lifecycle of technical implementation plans for long agentic coding sessions, from drafting and triage to updates, execution and closure. During execution it guides the coordinator through flows, contracts and waves, worker briefs and hand-backs, black-box tests, reviews, commits and archiving. Use when the user asks to write, update, triage, resume, execute, close or archive a plan (for example "scrivi un piano", "aggiorna il piano", "esegui il piano", "riprendi il piano"), or works on a plan with REQ-IDs. Not for small, self-contained tasks that have no plan.
---

# planvault

Entry point of the planvault skill. Detect the lifecycle state, load the matching
reference and follow it. This file holds the rules shared by every step; the
references hold the procedures. Do not implement code from this level.

## When a plan is needed

PlanVault manages plans; it does not require a plan for every task.

- Handle small, self-contained requests directly when the user has not asked
  for a plan and the work is not part of an existing plan's scope (a focused
  edit, a lookup, a small isolated fix).
- The absence of a plan is not a reason to create one or to block authorized
  work. Task complexity alone does not authorize drafting.
- If the user names PlanVault for a task without asking for a plan, ask once
  whether they want a plan or the task done directly. If the task is small and
  no answer is available, do it directly.
- Apply the lifecycle rules only to plan work and to the execution of an
  existing plan, not to unrelated tasks merely because this skill is loaded.

## Required planning decisions

A plan defines from its first draft: the flows (REQ-IDs grouped by shared files,
one agent per flow by default), the contracts between flows and their waves, the
decisions already taken, the agent strategy, the verification strategy (test
table per flow with acceptance and adversarial cases, black-box/E2E decision,
review), the project documentation ledger, and the final ARCHIVE or DELETE
action. `references/plan-draft.md` defines them, `plan-triage.md` validates
them, `plan-update.md` changes them, and `plan-execute.md` applies them. These
decisions do not create permission to delegate or to perform external actions
beyond the user's authorization and the environment's rules.

Project rules take precedence over the generic rules of this skill on how and
when to run tests, which agents and models to use, and how to commit: repository
instructions (CLAUDE.md, AGENTS.md) and project skills such as test runbooks.
The plan records which project rules apply and follows them.

## Plan location

Write a new plan where the repository already keeps plans (for example
`.planning/`, `docs/plans/`, or the location named in its instructions), with a
short kebab-case name. If no convention exists, propose a location and ask
before creating a new directory. The archive follows the same rule: never create
a new archive directory without explicit authorization.

## Authorization before plan writes

- **New plan:** write a plan only after the user explicitly asks to create,
  draft, or write one. Discussing work, invoking PlanVault, or supplying a plan
  as context does not by itself authorize drafting.
- **Open plan:** change requirements only when the user explicitly asks to
  update the plan or add, remove, or change planned work. A request to execute
  the open scope authorizes the normal state updates of execution, including the
  non-semantic repairs described in `plan-execute.md` (header fields, links
  between core files).
- **Closed plan:** a plan marked `PLAN_STATUS: COMPLETE`,
  `COMPLETION_ALLOWED: YES`, or explicitly closed/archived is read-only. Reopening
  it, adding requirements, or changing its completion state requires an explicit
  request to update, reopen, or resume that plan. A reference to the plan or
  newly discovered work is not authorization. The only exception is applying the
  plan's already-authorized finalization exactly as recorded.
- An authorization already given in the current conversation is enough when it
  clearly covers the same plan and change (for example "scrivi un piano",
  "aggiorna questo piano", "aggiungi questa attività al piano", "riprendiamo
  questo piano con PlanVault").
- If authorization is missing, ask before writing and wait. Read-only inspection
  and reporting need no authorization.

## Execution intent

Any instruction that clearly asks to execute, implement, apply, carry out,
complete, run, or otherwise perform the work of an existing plan is an execution
request, whatever the wording. Then:
- treat the plan as the operational prompt and source of truth;
- take the scope from the instruction, or the full plan when no narrower scope
  is stated;
- follow `references/plan-execute.md` and start the execution loop once
  validation succeeds; never answer with validation or analysis only.

## Lifecycle routing

Apply the first rule that matches.

1. **Closed plan.** With PENDING finalization and a request to execute, finish,
   or resume it: read `references/plan-execute.md` and resume Step 4 only. A
   request to change its work: apply the closed-plan gate above, then rule 3.
   Otherwise report its state; it stays read-only.
2. **No plan, explicit request to create one:** satisfy the authorization gate,
   then read `references/plan-draft.md`. When the draft reaches
   `ANALYSIS: COMPLETE`, run triage (rule 5) in the same turn.
3. **Request to modify, correct, extend, or remove requirements:** read
   `references/plan-update.md`. If the same message also asks to execute, apply
   the update first, then continue with the rules below.
4. **`ANALYSIS: IN_PROGRESS`:** resolve the open questions with the user, then
   continue with `references/plan-draft.md` while the plan is being built or
   `references/plan-update.md` for an existing plan. Never execute. Set
   `ANALYSIS: COMPLETE` when no material question remains open, then go on with
   rule 5.
5. **`RETRIAGE: REQUIRED`, a plan without lifecycle fields (written outside
   PlanVault), or a missing core file:** read `references/plan-triage.md`. Never
   execute before triage sets `RETRIAGE: NO`; if the user asked to execute,
   continue with rule 6 once triage leaves the plan executable.
6. **Execution request with `ANALYSIS: COMPLETE` and `RETRIAGE: NO`:** read
   `references/plan-execute.md`.
7. **Execution finds evidence that invalidates a confirmed decision:** stop the
   affected work and go to `references/plan-update.md`; triage again only if the
   update sets `RETRIAGE: REQUIRED`.

## Lifecycle state

Every plan exposes both lifecycle fields:

```text
ANALYSIS: IN_PROGRESS | COMPLETE
RETRIAGE: REQUIRED | NO
```

- `ANALYSIS` describes plan reasoning, not implementation progress.
  `IN_PROGRESS`: material requirements, assumptions, or decisions are still
  unresolved. `COMPLETE`: the plan holds enough confirmed information to execute
  without reopening that reasoning; REQ-IDs may still be open. Reopen it only
  when new evidence or a requested change invalidates a confirmed decision, never
  because tasks remain.
- `RETRIAGE: REQUIRED` is set by draft and update; only `plan-triage` sets
  `RETRIAGE: NO`.

Every plan also contains one standard execution header, with these exact field
names, one per line:

```text
PLAN_STATUS: OPEN | IN_PROGRESS | BLOCKED | COMPLETE
EXECUTION_READINESS: NOT_READY | READY | BLOCKED
EXECUTION_SCOPE: REQ_ID | PHASE | FULL_PLAN
CURRENT_REQ: REQ-ID or none
NEXT_ACTION: concrete next action
COMPLETION_ALLOWED: NO | YES
```

`EXECUTION_SCOPE` is the scope of the current or last execution session; the
execute step sets it. `plan-execute.md` defines how every field changes.
Lifecycle fields and header live at the top of a single-file plan, or in
`spec.md` for a three-core-file plan; never duplicate them in other files.

Execution is allowed only when `ANALYSIS: COMPLETE` and `RETRIAGE: NO`. These
fields authorize executing the open work; they do not mean the plan is complete.

## Plan structure

- **Single-file plan:** one self-contained file with the lifecycle fields,
  header, objective, requirements, phases, flows (inline), and exit criteria.
  No core-file links.
- **Three-core-file plan:** `spec.md` (entry point, lifecycle, header, what and
  why), `plan.md` (execution strategy), `tasks.md` (REQ-ID checklist). Used only
  when triage's split criteria apply. `spec.md` links to `plan.md` and
  `tasks.md`; both link back to `spec.md` and to each other. With two or more
  flows, each flow brief is a supporting file `flows/F<n>-<name>.md`, linked from
  `plan.md` and linking back.

A missing core file is a structural defect repaired by triage. A missing link is
repaired inline (see `plan-execute.md`, Step 0). Do not infer that a standalone
file belongs to a core plan only from its directory name.

## Global rules

- Load only the reference needed for the current step. Sequential transitions
  are allowed when the workflow requires them.
- The plan is the source of truth; never reconstruct requirements from
  conversation memory when the plan exists.
- Never silently remove, renumber, merge, or reinterpret REQ-IDs. The only
  exception is the consolidation done by `plan-triage`, reported to the user.
- Do not reopen confirmed decisions without new contradictory evidence or an
  explicit user request.
- Reading current code, tests, diffs, and configuration is always allowed when
  needed to execute or verify the plan.
- Launch a flow only when every contract it consumes is READY.
- Ask a focused question only when a required decision cannot be resolved from
  the plan or the repository.
