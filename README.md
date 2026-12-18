<h1 align="center">PLANVAULT</h1>

<p align="center">
  <img src="planvault-logo.png" alt="planvault logo" />
</p>

`planvault` is an AI agent skill for creating, updating, and executing reliable
technical implementation plans without losing requirements, decisions, or
execution state.

The plan is more than project documentation. Once its decisions are confirmed
and its requirements are executable, it also becomes the agent's operational
prompt: it tells the agent what to do, what to verify, where to record evidence,
and when the work is actually complete.

## What PlanVault solves

PlanVault gives long-running AI coding sessions a stable workflow for software
implementation, code changes, testing, debugging, and technical delivery.
It helps the agent to:

- keep every requirement under a stable REQ-ID;
- preserve confirmed architectural decisions;
- avoid silently skipping tasks;
- resume from the correct open task after an interruption;
- separate product bugs, test errors, and environment blockers;
- prevent false completion without implementation and verification evidence.

## Skill structure

```text
skill/planvault/
├── SKILL.md
└── references/
    ├── plan-draft.md
    ├── plan-triage.md
    ├── plan-update.md
    └── plan-execute.md
```

`SKILL.md` is the entry point. The reference files define how an AI agent
drafts, reviews, updates, and executes a structured technical plan, including
how parallel agents split the work into flows and stay coherent through
contracts.

## Plan lifecycle

```text
draft → triage → update when needed → execute → verify → close → archive/delete
```

<p align="center">
  <img src="planvault-agentic-flow.png" alt="PlanVault agentic flow: draft, triage, update, execute with an orchestrator and parallel agents gated by contracts, verify, close, archive or delete" />
</p>

### Planning decisions

PlanVault does not require a plan for small, self-contained tasks. A new plan
is written only on an explicit user request.

From its first draft, each plan defines:

- **Flows**: REQ-IDs grouped by the files they touch, read from the repository.
  REQ-IDs that share a file belong to the same flow, so each file is changed
  once with all its required changes. By default one agent owns one flow across
  every layer.
- **Contracts and waves**: every interface one flow produces and another
  consumes gets a contract (`PLANNED → READY → CHANGED`) with a concrete
  example. A flow starts only when every contract it consumes is READY; flows of
  the same wave run in parallel and no file has two owners in a wave.
- **Hub files**: shared registries, routes, config or i18n files edited with
  small additive entries. One integrator (the coordinator, or a named worker
  when the coordinator only orchestrates) writes them, serially.
- **Decisions already taken** (`D-n`), written once and referenced by ID.
- **Agent strategy**: the user's concurrency limit, safe parallel work per wave,
  proposed models and effort, and a sequential fallback.
- **Verification strategy**: an input/output test table per flow, frozen when
  the flow starts, covering the acceptance case and the relevant adversarial
  cases of each REQ-ID; black-box and E2E decided per phase (E2E only for
  critical flows crossing two or more components); the rollout that makes each
  outcome live (build, release, data migration); a review per flow.
- **Project documentation ledger**: one row per document to CREATE or UPDATE,
  with the REQ-IDs that affect it and a single checkpoint. Documentation is
  never a separate REQ-ID.
- **Closure and retention**: the final ARCHIVE or explicitly chosen DELETE
  action, artifact paths, retained evidence, and recovery.

A minimal plan (one flow, no subagents, a few REQ-IDs) keeps the same sections
in short form. Project rules (CLAUDE.md, AGENTS.md, project skills such as test
runbooks) take precedence over PlanVault's generic rules on tests, agents and
commits, and the plan records which ones apply.

New plans go where the repository already keeps them; otherwise the agent
proposes a location and asks before creating a directory. The archive belongs
to the plan's repository and must be confirmed: if the destination is still
open, execution can start and the question is asked before finalization. A new
archive directory is never created without explicit authorization.

In a three-core-file plan with two or more flows, each flow brief lives in
`flows/F<n>-<name>.md`, linked from `plan.md`.

### Coordination during execution

PlanVault guides the coordinator for the whole execution, not only while the
plan is written:

- **Worker prompt**: written from the plan, never from conversation memory:
  flow brief and test rows, consumed contracts inlined, owned and forbidden
  files, what to read and not read, constraining decisions and known limits,
  fixtures (never guessed), checks and environment, hand-back format.
- **Hand-back check**: files changed, contract fields with their location,
  deviations and assumptions, commands with their actual result. A missing
  field, an unlisted assumption or a check not run keeps the REQ-ID open.
- **Changes while workers run**: plan-update first, then the change goes to the
  affected workers or they are relaunched; hand-backs built on the previous
  contract are rejected. Workers never change a contract themselves.
- **Black-box tests**: written from the test table through public interfaces
  only, by an agent that does not read the implementation and never fixes
  product code.
- **Failures**: classified as product, test or environment; all fixed in one
  grouped pass, only failed cases rerun, at most two fix rounds before the item
  is marked blocked.
- **Review**: a fresh reviewer checks what is missing (unconsumed fields,
  untested cases, unhandled existing data, rollout steps nobody performs), not
  only the diff. Without subagents the coordinator runs the same checklist and
  records that the review was not independent.

The coordinator owns decisions, plan writes, hub files, ledger documents,
integration and Git; on request it only orchestrates and delegates the rest.

### Draft

A new plan starts with:

```text
ANALYSIS: IN_PROGRESS | COMPLETE
RETRIAGE: REQUIRED
```

The plan records the objective, constraints, confirmed decisions, phases,
REQ-IDs, commit order, and measurable exit criteria.

Each REQ-ID must describe one verifiable outcome, not one file or one internal
implementation step.

```markdown
- [ ] REQ-2.1.1 Token validation: reject expired tokens and verify the behavior
  with the required test.
```

### Triage

Triage validates the plan structure and decides whether the plan should remain
in one file or use the three core files:

```text
spec.md   what and why
plan.md   how and in which order
tasks.md  REQ-ID status and evidence
```

Only triage can change:

```text
RETRIAGE: REQUIRED → NO
```

Execution is allowed only when:

```text
ANALYSIS: COMPLETE
RETRIAGE: NO
```

These values make the open work executable. They do not mean that the plan is
complete.

### Update

When requirements or decisions change, PlanVault preserves traceability:

- only the affected plan content is changed;
- existing REQ-IDs are not silently renumbered or removed;
- a completed requirement is reopened when its meaning changes;
- conflicts are reported instead of being resolved silently.

### Execute

Any user instruction that means execute, implement, apply, carry out, complete,
run, or otherwise perform the work described by the plan is an execution
request. The exact wording does not matter.

The AI agent must then use the plan as an operational prompt. It validates the
plan, selects the requested scope, starts from the first open REQ-ID, implements
the complete outcome, runs the required verification, records evidence, and
continues with the next open REQ-ID. When the plan defines flows, it works flow
by flow in wave order and launches a flow only after a preflight confirms that
its owned files and consumed contracts still match the brief.

If no narrower scope is stated, the scope is all remaining active REQ-IDs.
A successful preflight is not an execution result: when prerequisites pass,
execution must begin.

## Bounded execution

The execution loop is bounded. The agent reads the plan once at the start of an
execution session and creates an in-memory ordered cursor for the selected
REQ-IDs, allowing validated batches of independent work within phase boundaries.
It does not reread or rewrite the full plan between every task.

The plan is updated at meaningful checkpoints: after a REQ-ID is completed or
blocked, when the execution cursor advances, and at the final scope audit. The
same REQ-ID is not repeated in one session unless verification failed and a
concrete fix was applied, or a rerun was explicitly requested.

The agent stops when the requested scope is complete, a real blocker prevents
safe progress, a plan conflict requires an update, or an essential decision
cannot be resolved. If the cursor cannot advance after one execution cycle, the
agent reports the blocker instead of retrying forever.

## Current execution state

Every plan must show its current operational state near the beginning, using
these exact field names:

```text
PLAN_STATUS: OPEN
EXECUTION_READINESS: READY
EXECUTION_SCOPE: FULL_PLAN
CURRENT_REQ: REQ-2.1.1
NEXT_ACTION: implement and verify REQ-2.1.1
COMPLETION_ALLOWED: NO
```

Allowed values are:

```text
PLAN_STATUS: OPEN | IN_PROGRESS | BLOCKED | COMPLETE
EXECUTION_READINESS: NOT_READY | READY | BLOCKED
EXECUTION_SCOPE: REQ_ID | PHASE | FULL_PLAN
```

`plan-execute` defines how each field changes: at session start, after each
item, at a phase boundary, on a blocker or a conflict with a confirmed
decision, at closure and after finalization.

REQ-ID states are:

```text
[ ] NOT_STARTED
[~] IN_PROGRESS
[!] BLOCKED
[x] COMPLETE
```

An in-progress, blocked, partial, planned, skipped, or unverified requirement
is not complete. A blocker must include the blocker, evidence, required
resolution, and resume action.

The current state is authoritative in the execution header, the REQ-ID
checklist, and the exit criteria. A requirement changed after completion is
reset to `[ ]` and marked `(reopened)`, keeping its ID.

## Completion rules

The plan can be marked complete only when:

- every active REQ-ID in every phase is `[x]`;
- every requirement has implementation, verification, and evidence;
- every exit criterion is explicitly verified;
- no blocker, review, or follow-up action remains;
- `PLAN_STATUS` is `COMPLETE` and `COMPLETION_ALLOWED` is `YES`.

Passing one phase, scenario, test, or group of tasks does not complete the
whole plan.

A verified plan is first closed, then archived or deleted according to its
recorded, authorized retention action. The plan keeps pre-closure exit criteria
separate from post-closure delivery conditions: cleanup is never a requirement
that must pass before the plan can close.

Finalization uses `PENDING | DONE`. Final delivery requires verified cleanup;
marking the plan COMPLETE alone is insufficient. Archiving moves only the
listed artifacts to the confirmed destination, preserves links, updates affected
references, and never overwrites an existing archive. Deletion requires an
explicit user choice and a durable closure/evidence record outside the deleted
artifacts. Completing only part of a plan never triggers full-plan cleanup.

Failed finalization leaves verified implementation COMPLETE and finalization
PENDING, with an error and recovery action. The already-authorized cleanup can
resume without reopening requirements or repeating implementation.

## Evidence

The original requirement text must remain in the plan. Update its existing
status marker only after the outcome and required verification pass:

```markdown
- [x] REQ-3.1.1 Syntax update: X accepts the new syntax.
```

Keep evidence in verification artifacts and summarize it in the delivery
response. If the plan explicitly defines an evidence field, update that field
concisely; do not append duplicate tasks or evidence prose beneath every row.

A changed file alone is not proof. Evidence must show that the requested
outcome was implemented and verified.

## Installation

Install the skill directly from the `skill/planvault` directory in this
repository with:

```bash
npx skills add https://github.com/MattiaF95/planvault/tree/main/skill/planvault
```

The source directory is available on
[GitHub](https://github.com/MattiaF95/planvault/tree/main/skill/planvault) and
must contain `SKILL.md` and the `references/` directory.

## License

MIT. See [LICENSE](LICENSE).
