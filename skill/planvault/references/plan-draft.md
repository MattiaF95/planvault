# plan-draft

## Responsibilities

1. Draft only after the `planvault` authorization gate confirms an explicit request to create a plan.
2. Capture requirements before writing REQ-IDs (see "Requirements capture").
3. Within the authorized scope, persist decisions incrementally as they stabilise.
4. Group requirements by verifiable outcome — never by file or internal implementation step.
5. Never pre-empt triage: draft as a single file; triage decides later whether a structural split is needed.

## Plan file format

```markdown
# Plan: [title]
ANALYSIS: [COMPLETE | IN_PROGRESS]
RETRIAGE: REQUIRED

## Agent execution header
- `PLAN_STATUS: OPEN`
- `EXECUTION_READINESS: NOT_READY`
- `EXECUTION_SCOPE: FULL_PLAN`
- `CURRENT_REQ: none`
- `NEXT_ACTION: complete triage, then execute the first open REQ-ID`
- `COMPLETION_ALLOWED: NO`

## 1. Objective
[What and why, for whom. Keep it to 3–5 sentences.]

## 2. Context and constraints
- Authoritative evidence: [files, reports, prior fixes already analysed]
- Current state: [what already exists, verified in the repository]
- Confirmed decisions: [decision, reason, who confirmed]
- Known limits and accepted gaps: [what the plan will not achieve, residual
  risks, costs or quotas; each disclosed to the user, with their answer]
- Out of scope: [explicitly excluded from this plan]
- Open questions: [unresolved items; ANALYSIS stays IN_PROGRESS while any is material]

[Repository orientation: where the relevant functionality lives, enough for an
agent without session memory. Keep one authoritative context location.]

## 3. Phase N — [name]

### N.M [logical area or capability]
- [ ] REQ-N.M.1 [short outcome label]: [what must be true after this is done — one verifiable outcome, any number of files]
- [ ] REQ-N.M.2 [short outcome label]: [what must be true after this is done]

## Contracts and scenarios
- REQ-N.M.n scenarios: [happy path; adversarial and edge cases that matter;
  "n/a: reason" for categories that do not apply]
- REQ-N.M.n contract (only when it crosses layers, processes, or agents):
  [table defined in `coordination.md`, with version]

## Data and rollout
- Existing data affected: [selector derived from the new rule, expected count
  or query, handling (migration, cleanup, none) and how coverage is verified]
- Rollout path per environment: [what must be built, released, migrated,
  re-indexed, triggered, or configured for the outcome to be live; who does it;
  how it is verified there]

## Agent strategy
- User limit: [maximum simultaneously active subagents, excluding the coordinator;
  source, or explicit sequential fallback]
- Runtime capacity: [verified capacity or unknown; recheck at execution]
- Per phase or batch: [flows and their REQ-IDs, owner per flow, dependencies,
  safe concurrent count, shared files and their integrator, integration order]
- Roles: [scope, proposed available model and effort, rationale, capability
  still to verify; black-box and review roles; or no subagents with reason]

## Verification strategy
- Per phase and overall objective: [unit, integration, black-box, E2E, and other
  checks selected or excluded with a brief reason]
- For each selected check: [REQ-ID, scenarios covered, command/procedure,
  expected result, environment, fixtures, evidence]
- Evidence limits: [real, mock, provider/runtime dependencies, unavailable checks]

## Documentation updates
| Document path | Required change | Phase or closure | Verification |
|---|---|---|---|
| [exact path] | [content to align] | [checkpoint] | [consistency criterion] |

If no documentation updates are needed, state that explicitly with a reason.
Keep direct implementation documentation within its outcome's REQ-ID.

## Closure and retention
- Final action: [ARCHIVE or DELETE; propose ARCHIVE unless the user chooses DELETE]
- Artifacts: [exact plan/core/support files; never an unspecified parent folder]
- Destination: [user-confirmed existing archive directory in the plan's
  repository plus exact target paths; not applicable for DELETE]
- Retained evidence: [durable location outside files to delete, or archive contents]
- References to update: [exact affected indexes/links, or none with reason]
- Authorization: [user instruction covering this final action; pending if unresolved]
- Finalization status: PENDING [allowed values: PENDING | DONE]
- Recovery: [how to resume a failed move/delete without reopening completed work]

## Commit order
1. [phase-level commit message for phase 1]
2. [phase-level commit message for phase 2]

Each phase defines one atomic commit, created only after its REQ-IDs,
verification, review, and evidence are complete.

## Exit criteria (required before closure)
- [binary, measurable condition — not "it works"]
- [observable proof that the overall objective was achieved in the target
  environment, or the accepted equivalent proof when it is not reachable]

## Final delivery conditions (checked after closure)
- Recorded retention action verified; Finalization status: DONE.
- [any required finalization commit or reference/evidence checks]

## Execution instructions
- The plan is the operational prompt and source of truth during execution;
  follow `plan-execute` and, when delegating, `coordination`.
- Without a narrower scope, execute all remaining active REQ-IDs, starting with
  the first open one after validation. Do not stop after preflight.
- Do not mark a REQ-ID complete without implementation, its scenarios verified,
  its contract fields located on both sides, review, and evidence.
- A blocked item records blocker, evidence, required resolution, and resume action.
- For risky or partially failing operations, follow the recovery noted here: [...]
```

## Requirements capture

Before writing REQ-IDs, resolve or record as open questions:

- **Actors and triggers:** who or what starts the behavior, and every consumer
  of its result (other services, clients, jobs, reports, documentation).
- **Observable result:** what a user or caller sees when it works, and when it
  fails; this becomes the REQ text and its scenarios.
- **Current state:** what already exists, verified in code and data, not in
  older plans or task lists.
- **Inputs and edge data:** invalid, empty, duplicate, very large, concurrent,
  legacy, and permission-restricted cases that are realistic for this feature.
- **Existing data:** which persisted records the new rule changes; derive the
  selector from the rule itself, never from an existing script's scope.
- **Rollout:** every environment involved and what makes the change live there.
- **Non-functional limits:** performance, cost, quotas, security, compatibility
  with deployed clients or data.
- **Limits and trade-offs:** anything the plan will not achieve. Tell the user
  before setting `ANALYSIS: COMPLETE`, not at review.

Mark requirements inferred by the agent as proposals until the user confirms
them. Batch open questions into one focused message; do not ask what the
repository can answer.

A plan contains: objective, verified context, confirmed decisions with reasons,
known limits, REQ-IDs, scenarios, contracts, data and rollout, agent and
verification strategy, documentation, retention, and exit criteria. It does not
contain narrative logs, pasted code, speculative alternatives presented as
settled, or step-by-step instructions an agent can derive from the code.

## Planning decision rules

### Agent strategy

Ask for the user's maximum simultaneous subagents when it is not already known.
Continue independent planning while waiting. If no answer is available, record
zero subagents as a conservative sequential fallback, not as a user preference.

Derive the safe concurrency ceiling from independent flows and non-conflicting
ownership, independently of runtime capacity and the user limit. Split work and
assign owners following `coordination.md`. Different files alone do not prove
independence: shared contracts, generated outputs, databases, services,
fixtures, and test resources can conflict. Record dependency barriers and
integration order.

Effective concurrency is the minimum of the user limit, runtime capacity, and
safe independent work available now; reviewers and black-box agents count.
Sequential execution remains valid when delegation is unavailable or not
authorized.

Propose a model and effort for each role with a task-specific reason: the
cheapest capable option for mechanical work, stronger options for design,
ambiguous, or adversarial work, unless the user or repository instructions say
otherwise. Use identifiers supported by the current environment; label
unverified ones as proposals to check before launch. Do not invent a model
catalogue or silently substitute an unavailable model.

### Verification

Evaluate test categories rather than requiring every one:

- **Unit:** isolated logic.
- **Integration:** contracts between parts, persistence, and providers.
- **Black-box:** observable behavior through public interfaces, planned from
  the scenarios and written in parallel with implementation as defined in
  `coordination.md`. Plan it for every REQ-ID with a contract or user-visible
  behavior; a trivial change may record "n/a: reason".
- **E2E:** required when the outcome is observable only across a deployed
  boundary (client to service to storage), when a build, release, migration, or
  configuration step is part of the outcome, or when a contract cannot be
  proven at a lower level. Not required for logic provable in isolation. When
  the E2E environment is unavailable, record the equivalent proof accepted by
  the user or the pending step.

Scenarios include adversarial cases, not only the happy path. A mock or static
check must not stand in for an unverified runtime or provider result.

A sampled or comparative check names the sample, both sources, the identity
keys, and the fields compared. Equal counts or totals prove only equal counts.
A data cleanup or migration is verified by re-running the rule's selector and
finding no remaining affected records.

### Documentation and retention

Identify exact affected documentation paths during drafting, including final
cross-document consistency checks. Do not leave a generic "update docs later"
task. New impacts discovered during execution go through plan-update.

Inspect retention conventions and existing archive directories in the
repository where the plan was created, resolving paths against that repository,
never the skill installation or the current working directory; there is no
universal archive location.
Propose ARCHIVE by default with concrete artifact paths. Ask the user to confirm
the discovered archive directory unless an earlier instruction already approves
that exact destination. If none exists, ask where to archive. Creating any new
directory, including a per-plan subdirectory, requires explicit authorization.
DELETE requires the user's explicit choice. An execution request covering a
disclosed ARCHIVE authorizes the local move only when the destination is
confirmed; it never implies DELETE, a new directory, or external actions. Keep
`ANALYSIS: IN_PROGRESS` while the action or destination is unresolved.

Retention is a post-closure delivery condition, never a REQ-ID or exit
criterion, to avoid a circular gate; Finalization status uses only PENDING and
DONE. For DELETE, preserve closure and verification evidence outside the
artifacts first. For ARCHIVE, keep all core/support files together and preserve
internal links.

## Lifecycle fields

Field meanings are defined in `SKILL.md`. A new or materially changed draft
starts with `RETRIAGE: REQUIRED`; plan-draft never sets `RETRIAGE: NO`.
`ANALYSIS: COMPLETE` requires no material open question, every limit disclosed
to the user, and resolved retention. User confirmation is one valid signal;
authoritative evidence resolving every question is another.

## REQ-ID rules

- Format: `REQ-{phase}.{section}.{n}`.
- One REQ-ID = one verifiable outcome. It may touch any number of files.
- A REQ-ID is the right size when it can be verified as a unit: either it works end-to-end or it does not.
- Do not list file paths in the REQ-ID definition. Add implementation evidence only when the plan explicitly requires it, and use an existing evidence field rather than appending paths beneath task rows.
- Never renumber an existing REQ-ID later to make the list look cleaner.
- The section heading (`N.M`) describes a logical area or capability, not a file name.

## Sizing a REQ-ID correctly

Ask: *"Can this be verified as a single observable outcome?"*

- YES → it is one REQ-ID regardless of how many files it touches.
- NO, it contains two independently verifiable outcomes → split into two REQ-IDs.
- NO, it is one step inside a larger outcome → merge it into the parent REQ-ID.

A phase with 8–10 well-sized REQ-IDs is healthy. If a phase has more than 10,
review whether REQ-IDs are really sub-steps of the same outcome before adding
more; triage may split the phase when independent density remains high.

## Anti-patterns

**❌ File-driven splitting** — one REQ-ID per file touched:
```
- [ ] REQ-1.1.1 run-block.mjs: supportare più --block
- [ ] REQ-1.1.2 run-block.mjs: validare scenari contro l'unione dei blocchi
- [ ] REQ-1.1.3 scenario-catalog.json: dichiarare adapter e gate obbligatori
- [ ] REQ-1.1.4 validate-scenarios.mjs: validare adapter, target, gate e report
```

**✅ Behavior-driven grouping** — one REQ-ID per verifiable outcome, any files:
```
- [ ] REQ-1.1 Multi-block selection: run-block.mjs accetta più --block, valida
  scenari contro l'unione dei blocchi e garantisce un risultato esplicito per
  ogni scenario selezionato; scenario-catalog.json dichiara adapter e gate
  obbligatori; validate-scenarios.mjs valida adapter, target, gate e report.
```

**❌ Function-level atomicity** — splitting a single feature by internal step:
```
- [ ] REQ-2.1.1 validare input
- [ ] REQ-2.1.2 normalizzare formato
- [ ] REQ-2.1.3 scrivere output
```

**✅ Feature-level atomicity** — one REQ-ID for the whole verifiable behavior:
```
- [ ] REQ-2.1 Input pipeline: valida, normalizza e scrive l'output nel formato
  richiesto; input malformati producono un errore esplicito.
```

**❌ Splitting implementation from its direct documentation:**
```
- [ ] REQ-3.1.1 aggiornare funzione X in run-block.mjs
- [ ] REQ-3.1.2 aggiornare SKILL.md con la sintassi di X
```

**✅ Same REQ-ID covers implementation and its direct documentation:**
```
- [ ] REQ-3.1 Syntax update: aggiorna funzione X e documenta la sintassi
  reale in SKILL.md.
```

**❌ Splitting one flow by layer** — the field the client reads has no emitter:
```
- [ ] REQ-4.1.1 servizio: aggiungere il limite di frequenza
- [ ] REQ-4.1.2 client: mostrare il tempo di attesa
```

**✅ One flow, one outcome, with its contract:**
```
- [ ] REQ-4.1 Rate limit visibile: il servizio rifiuta le richieste oltre il
  limite indicando il tempo di attesa e il client lo mostra (contratto C1).
```

**Smell test:** se due REQ-ID adiacenti diventano sempre `[x]` insieme e nessuno dei due ha senso verificato da solo, sono lo stesso REQ-ID scritto su due righe.

## Checkpoint rule

- Persist a decision once it is stable enough that losing it would create context drift.
- Prefer writing confirmed or evidence-backed decisions; do not persist speculative branches as if they were settled.
- During a long reasoning session, update the plan incrementally instead of reconstructing it from memory at the end.
- Use the amount of stable, not-yet-persisted information as the checkpoint trigger, not a fixed number of exchanges.

## What not to do

- Do not add implementation requirements not supported by the user's request, confirmed decisions, or necessary dependencies from authoritative evidence.
- Do not start implementing code.
- Do not run triage logic or set `RETRIAGE: NO`.
