# plan-draft

## Responsibilities

1. Draft only after the `planvault` authorization gate confirms an explicit request to create a plan.
2. Persist decisions incrementally as they stabilise, within the authorized scope.
3. Group requirements by verifiable outcome, never by file or internal step.
4. Group REQ-IDs into flows so that every file is changed in one pass. Flows group REQ-IDs; they never replace them.
5. Record the decisions already taken, the contracts, the test design and the documentation impact, so that executors do not redo the analysis.
6. Draft as a single file; triage decides later whether a split is needed.

## Plan file format

Sections marked *(omit when ...)* are left out entirely when the condition holds.
A **minimal plan** (one flow, no subagents, at most about 3 REQ-IDs) keeps the
same sections in short form: agent strategy in one line, one test table,
documentation and closure in a few lines.

```markdown
# Plan: [title]
ANALYSIS: [IN_PROGRESS or COMPLETE]
RETRIAGE: REQUIRED

PLAN_STATUS: OPEN
EXECUTION_READINESS: NOT_READY
EXECUTION_SCOPE: FULL_PLAN
CURRENT_REQ: none
NEXT_ACTION: complete triage, then execute the first open REQ-ID
COMPLETION_ALLOWED: NO

Execute with the planvault skill (`plan-execute`): this plan is the operational
prompt and source of truth.

## Objective
[What and why, 3–5 sentences.]

## Context and constraints
- Where the functionality lives: [entry points, modules, files an agent without
  session memory needs to find it]
- Authoritative evidence: [files, reports, prior fixes already analysed]
- Confirmed decisions:
  - D-1: [decision; one-line rationale; evidence or best practice behind it]
- Known limits: [limits the work does not remove, disclosed to the user]
- Open questions: [material questions still unanswered; ANALYSIS stays
  IN_PROGRESS while any remains; or none]
- Project rules that apply: [repository instructions and skills on tests,
  agents, commits; or none]
- Out of scope: [explicitly excluded]

## Phase N — [name]
Outcome: [observable result of the phase and how it is verified]

### N.M [logical area or capability]
- [ ] REQ-N.M.1 [short label]: [what must be true afterwards; one verifiable outcome, any number of files]
- [ ] REQ-N.M.2 [short label]: [...]

## Flows
*(omit when the plan has a single flow and no interface shared with another flow)*

### F1 — [flow name]
- REQ-IDs: [REQ-1.1.1, REQ-1.2.1]
- Wave: [1 | 2 | ...]
- Consumes contracts: [C-n, or none] · Produces contracts: [C-n, or none]
- Owned files (file -> every change required by this flow's REQ-IDs):
  - [path]: [change for REQ-x; change for REQ-y]
- Hub entries (applied by the coordinator): [file: entry, or none]
- Directives: [D-n ids that constrain the flow; what not to do; repository
  conventions to follow]
- Fixtures: [public identifiers, accounts, sample data, endpoints the worker
  needs; never left for the worker to guess]
- Test cases: [rows of this flow in the test table]
- Done when: [verifiable conditions]

### Hub files
*(omit when no file is shared by several flows)*
| File | Edited by flows | Applied by | When |
|---|---|---|---|
| [path] | [F1, F2] | integrator, serially | after each flow returns, before its verification |

## Contracts
*(omit when no interface is shared between flows)*
| ID | Producer -> consumers | Interface | Example | Status |
|---|---|---|---|---|
| C-1 | F1 -> F2 | [endpoint/method, request, response, errors, auth] | [concrete request and response, an error case, and the missing, late or old-version case] | PLANNED |

## Agent strategy
- User limit: [maximum simultaneous subagents excluding the coordinator, and its
  source; or 0 as sequential fallback]
- Per wave: [flows, contracts that must be READY, safe concurrent count, shared
  services or test resources, integration order]
- Roles: [role, proposed model and effort, reason; or "sequential, no subagents"]
*(minimal plan: one line, e.g. "Sequential, no subagents: one flow.")*

## Verification strategy
- Checks selected: [unit, integration, black-box, E2E, other; each excluded
  category with a one-line reason; project test rules that apply]
- Test table per flow (frozen when the flow starts):
  | Flow | REQ-ID | Case | Input | Expected output | Expected error |
  |---|---|---|---|---|---|
  Cover the acceptance case and the likely or harmful adversarial cases for each REQ-ID.
  In a single-flow plan the Flow column is `F1` (or is dropped).
- Black-box and E2E: [per phase, required or not, with reason; environment, data
  and how to start it when required]
- Rollout: [build, release, data migration, cleanup or trigger needed to make
  each outcome live, who performs it, and the recovery for steps that can fail
  partially; or none with reason]
- Review: [per flow, plus one integration review per phase when flows share
  contracts or hub files]
- Evidence limits: [what stays mocked, unverified, or dependent on providers]

## Documentation
| Document path | Action | Required change | REQ-IDs | Update at | Verification |
|---|---|---|---|---|---|
| [exact path] | CREATE or UPDATE | [accumulated content] | [REQ-IDs] | [phase N or closure] | [consistency criterion] |
*(or: "No project documentation changes: [reason]")*

## Noted findings
*(omit while empty; use the plan's language for the title, e.g. "Rilievi annotati")*
- [case; effect today; where it was found]

## Closure and retention
- Final action: [ARCHIVE (default) or DELETE (explicit user choice)]
- Artifacts: [exact plan files, including flow and support files]
- Destination: [confirmed existing archive directory and target paths; or
  "to confirm before plan-execute Step 4"; not applicable for DELETE]
- Retained evidence: [durable location outside deleted files, or archive contents]
- References to update: [exact indexes or links, or none]
- Authorization: [user instruction covering this action, or pending]
- Finalization status: PENDING
- Recovery: [how to resume a failed move or delete without reopening work]

## Commit order
*(omit when the repository does not use Git)*
- Authorization: [user instruction or repository rule that allows commits; or
  "not authorized: changes are left uncommitted"]
1. [commit message for phase 1]
2. [commit message for phase 2]

## Exit criteria (required before closure)
- [ ] [binary, measurable condition]
- [ ] [observable proof that the overall objective was achieved]

## Final delivery conditions (checked after closure)
- [ ] Recorded retention action verified; Finalization status: DONE.
- [ ] [finalization commit or reference checks, if any]
```

## Planning decision rules

### Flows, contracts and waves

Build flows after listing the REQ-ID candidates:

1. Map every REQ-ID to the files it will touch, reading the repository rather
   than guessing. Include test files and generated files.
2. REQ-IDs that share a file belong to the same flow (connected components), so
   each file is changed once with all its changes. REQ-IDs stay separate: own
   ID, own verification, own checkbox.
3. Hub files are files that several flows touch with small additive edits
   (registries, routes, config, manifests, barrels, i18n). They do not merge
   flows. Each flow lists its hub entries; one integrator (the coordinator, or a
   named worker when the coordinator only orchestrates) is the only writer of
   hub files and applies them serially after each flow returns and before that
   flow's verification.
4. Split a flow when it holds independently verifiable sub-flows, mixes
   unrelated concerns (a refactor and a new feature), or exceeds what one agent
   holds in one pass (order of magnitude: more than 8-10 files). Split only at a
   contract boundary and run the parts in sequence.
5. Every interface one flow produces and another consumes gets a contract.
   Status: PLANNED (expected shape, not usable by consumers), READY (recorded
   from the real implementation and verified; consumers may start), CHANGED
   (modified after READY; consumers wait until the producer passes the contract
   check again and the coordinator sets READY). A contract that already exists
   and is stable is READY from the start. Marking a simple contract READY before
   implementation is an explicit choice in the plan, never the default.
6. Waves are numbered across the whole plan; a phase may contain several waves.
   Wave n holds the flows whose consumed contracts are produced in earlier
   waves. Flows of the same wave run in parallel up to the effective
   concurrency, and within a wave no file has two owners.
7. Default: one agent per flow, covering every layer. Several agents on one flow
   only when its contract already exists, is stable, and wall-clock time matters.
   When flows can only run in sequence and nothing is delegated, keep the flows
   for file grouping and ordering, but do not write separate worker prompts.
8. Single source of truth: a decision lives once (D-n), a contract once, the
   test table once. Flows reference IDs and never copy them; the coordinator
   inlines contract text into the worker prompt at launch.

### Agent strategy

Ask for the user's maximum simultaneous subagents when it is not already known
(repository instructions may state it). Continue independent planning while
waiting. Without an answer, record 0 as a conservative sequential fallback, not
as the user's preference.

For each wave, derive the safe concurrent count from independent flows and
non-conflicting ownership. Different files alone do not prove independence:
shared contracts, generated outputs, databases, services, fixtures and test
resources can conflict. A plan with one flow has a safe count of 1. Effective
concurrency at launch is the minimum of the user limit, runtime capacity and the
ready safe work; reviewers and black-box agents count against it.

Propose a model and effort per role with a task-specific reason, using
identifiers the current environment supports; label unverified ones as
proposals to verify before launch. Follow the project's own rules on models and
agents when they exist. Never invent a model catalogue or substitute an
unavailable model silently.

### Verification

Select proportionate checks and explain exclusions: unit tests for isolated
logic, integration tests for contracts between parts, black-box checks for
observable behavior through public interfaces. A mock or static check never
stands in for an unverified runtime or provider result. When project test rules
exist (selection by change, levels, budgets, rounds), the plan follows them.

Design tests in the plan. For each flow build one table from the REQ-IDs and
contracts: the acceptance case of each REQ-ID plus the adversarial cases that
apply (invalid and boundary input, missing or late data, duplicates and
concurrency, permission or ownership violations, old clients or data versions,
partial failure with retry). Include an adversarial case only when it is likely in
real use or would lose data, break security or regress existing behavior; list
remote cases under "Noted findings" instead of planning them. Tests of a flow are written together from it.

Black-box checks use only the public interface (API, CLI, UI, documented data)
and are written from the contract and the outcome, not from the implementation.
E2E checks only for critical flows crossing two or more components, one per
flow, never repeating what component or black-box tests prove (record what each
adds). An E2E that cannot run in the available environment is an evidence
limit, not a pass.

Record the rollout: an outcome is delivered only when it is live where it must
be (build, release, migration of existing data, cleanup, trigger). Existing data
affected by a new rule needs a migration or an explicit decision: derive a
selector from the rule and verify the migration by re-running it and finding no
remaining records. Inside one flow, a REQ-ID that crosses layers lists in its
test rows the emitter and the consumers of each field.

### Documentation

Inspect repository documentation while drafting and list exact paths: UPDATE an
existing file or CREATE a new one. One row per document, with the REQ-IDs that
affect it and one checkpoint (end of phase N or closure) at which the
coordinator applies all accumulated changes once. Documentation is not a
separate REQ-ID: the REQ-ID states the outcome, the ledger row schedules the
document. Plan documents (spec, plan, flows) belong to the plan and are never
listed in the ledger. Never write a generic "update docs later" task.

### Closure and retention

Inspect retention conventions and existing archive directories in the plan's
repository; there is no universal folder name. Propose ARCHIVE by default with
concrete artifact paths. Ask the user to confirm the archive directory unless an
earlier instruction already approves that destination; confirming the directory
is enough, file names derive from the artifacts. If no archive directory exists,
ask where to archive; never invent or create one, nor a per-plan subdirectory,
without explicit authorization.

An unresolved destination does not keep ANALYSIS open: record it as "to confirm
before plan-execute Step 4"; execution asks before finalizing. DELETE requires the user's
explicit choice. An execution request covering a disclosed ARCHIVE action
authorizes the local move only when the destination is confirmed; it never
implies DELETE, a new directory, or external actions.

Retention is a post-closure delivery condition: never a REQ-ID or exit criterion
required before closure. Finalization status uses only PENDING and DONE.

## REQ-ID rules

- Format: `REQ-{phase}.{section}.{n}`.
- One REQ-ID = one verifiable outcome, any number of files. Ask: can this be
  verified as a single observable outcome? Two independent outcomes: split.
  One step inside a larger outcome: merge into the parent.
- Do not list file paths in the REQ-ID text; the flow maps files.
- Section headings (`N.M`) name logical areas or capabilities, not files.
- Never renumber an existing REQ-ID to make the list look cleaner.
- A phase with 8–10 well-sized REQ-IDs is healthy; above 10, check whether some
  are sub-steps of the same outcome.

## Anti-patterns

**File-driven splitting** — one REQ-ID per file:
```
❌ - [ ] REQ-1.1.1 run-block.mjs: accept several --block
❌ - [ ] REQ-1.1.2 scenario-catalog.json: declare required adapters
✅ - [ ] REQ-1.1.1 Multi-block selection: several --block values select the
      union of their scenarios and every selected scenario has an explicit result.
```

**Function-level atomicity** — one REQ-ID per internal step:
```
❌ - [ ] REQ-2.1.1 validate input   - [ ] REQ-2.1.2 normalize   - [ ] REQ-2.1.3 write output
✅ - [ ] REQ-2.1.1 Input pipeline: valid input is written in the required format;
      malformed input produces an explicit error.
```

**Documentation as its own REQ-ID:**
```
❌ - [ ] REQ-3.1.1 update function X   - [ ] REQ-3.1.2 document X in usage.md
✅ - [ ] REQ-3.1.1 Syntax update: X accepts the new syntax.
      Ledger: usage.md | UPDATE | new syntax of X | REQ-3.1.1 | phase 3
```

**Same file edited in separate passes:**
```
❌ REQ-1.1.1 create order and REQ-1.1.2 cancel order executed one after the
   other: OrderService and OrderController change twice.
✅ F1 Orders — REQ-1.1.1, REQ-1.1.2
     OrderService: createOrder (REQ-1.1.1); cancelOrder (REQ-1.1.2)
     OrderController: POST (REQ-1.1.1); DELETE (REQ-1.1.2)
```

Smell test: if two adjacent REQ-IDs always become `[x]` together and neither
makes sense verified alone, they are one REQ-ID written on two lines.

## Lifecycle and checkpoints

- A new draft always has `RETRIAGE: REQUIRED`; draft never sets `RETRIAGE: NO`.
- Set `ANALYSIS: COMPLETE` when every material question is resolved, by user
  confirmation or authoritative evidence; keep `IN_PROGRESS` otherwise.
- Ask open questions in one batch, and never ask what the repository answers.
  Requirements the agent infers stay proposals until the user confirms them.
  Disclose known limits to the user before setting `ANALYSIS: COMPLETE`.
- Persist a decision once losing it would cause drift; do not persist
  speculative branches as settled. Update the plan incrementally during long
  sessions instead of reconstructing it at the end.

## What not to do

- Do not create one REQ-ID per file, or a separate REQ-ID for documentation.
- Do not add requirements not supported by the request, confirmed decisions, or
  necessary dependencies.
- Do not implement code or run triage logic from draft.
- Do not copy decisions, contracts or test tables into flow briefs: reference IDs.
- Do not list plan documents in the ledger or create one ledger row per REQ-ID.
