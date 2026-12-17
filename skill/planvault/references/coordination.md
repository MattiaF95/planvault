# coordination

Rules that keep parallel agents coherent. `plan-draft` records them in the plan,
`plan-triage` validates them, `plan-update` keeps them current, and
`plan-execute` applies them. Brief, hand-back, and mid-flight rules apply only
when work is delegated; contracts, black-box tests, and review apply to every
plan, sequential included.

## Split by flow, not by layer

- One agent owns a small flow end to end whenever possible. Splitting by file,
  layer, or component separates the emitter of a value from its consumer.
- Several agents may share one flow only after its contract is fixed. Exclusive
  file ownership separates different flows; it does not make one flow safe to
  split.
- Files touched by several flows (shared schemas, registries, generated
  outputs, fixtures) get one integrator: the coordinator, or, when it only
  orchestrates, one named worker that alone edits them for the whole batch.
- The coordinator owns decisions, plan writes, integration checks, and Git.
  When the user asks for an orchestrating coordinator, it delegates
  implementation, research, and test execution and keeps only those duties.

## Contracts

Every REQ-ID that crosses a layer, a process, or more than one agent has a
contract table in the plan before any worker starts:

| Field or artifact | Emitter | Consumer(s) | Format and values | Missing, late, or old-version case |
|---|---|---|---|---|

- Each field has exactly one emitter and one owning agent.
- Give the contract a version (`C1`, `C2`, ...) and bump it on every change.
- A REQ-ID with a contract stays open until every declared field is located in
  the emitting code and in each consuming code. A field no longer needed is
  removed through `plan-update`, not left dangling. For a consumer outside the
  repository (third party, already shipped client), record the alternative
  evidence used instead: published contract, compatibility test, or a recorded
  pending check.

## Worker brief

The brief is the worker's only context. Write it from the plan, not from
conversation memory, and include:

1. Goal and REQ-IDs, with their acceptance scenarios.
2. Contract rows the worker emits or reads, with the contract version.
3. Files owned; files and areas it must not touch.
4. What to read (exact docs, sections, entry points) and what not to read
   (unrelated areas, history, and implementation internals for black-box work).
5. Confirmed decisions and known limits that constrain the work; state that
   they are not to be reopened.
6. Public fixtures it needs: test accounts, identifiers, sample records,
   endpoints, commands. Never let a worker guess identifiers; if fixtures are
   missing, supply them or let the worker stop and ask.
7. Verification to run and the environment it may use.
8. The hand-back format below.

Keep briefs minimal: link to the plan's authoritative sections instead of
pasting long context, and omit what the worker does not need.

## Hand-back

Each worker returns:

- changed files and the REQ-IDs they serve;
- contract fields emitted or consumed, with their location;
- deviations from the brief, assumptions made, and anything left undone;
- commands run with their actual results (pass, fail, not run and why);
- open questions and suspected defects outside its scope.

Before integrating, the coordinator checks each hand-back against the contract
table and the brief. A missing field, an unlisted assumption, or a "not run"
check keeps the affected REQ-ID open.

## Changes mid-flight

When a contract, decision, or scenario changes while workers run:

1. Apply the change through `plan-update` first and bump the contract version.
2. Send the delta to every affected worker, or stop and relaunch it with a new
   brief when the delta changes its scope.
3. Reject hand-backs built on an older contract version until reconciled.

Workers never change a contract on their own; they report the need.

## Black-box tests

- Plan them from the acceptance scenarios and write them in parallel with the
  implementation once the contract is fixed, by an agent that does not read
  implementation internals and uses only public surfaces (API, UI, CLI,
  documented data) and the public fixtures in its brief.
- Their job is to find flaws, not to confirm the happy path. Cover invalid and
  boundary input, missing or late data, duplicates and concurrency, permission
  and ownership violations, old clients or data versions, and partial failure
  with retry, as relevant.
- The black-box agent never fixes product code. The coordinator classifies each
  failure as a product defect, a test defect, or an environment problem.
- If delegation is unavailable, not authorized, or the limit is zero, the
  coordinator writes these tests itself from the scenarios before reading the
  implementation diff.

## Review

A fresh reviewer (new agent or clean context, no conversation history)
receives the requirements, scenarios, contracts, rollout path, and the diff.
It checks what is missing, not only the changed lines: unemitted or unconsumed
fields, scenarios with no test, data the new rule affects but the change does
not handle, and rollout steps (build, release, migration, cleanup, trigger)
that nobody performs. Reviewers count against the concurrency limit. If no
reviewer can be launched (delegation unavailable, not authorized, or limit
zero), the coordinator runs the same checklist itself after re-reading the plan,
starting from requirements and scenarios rather than the diff, and records that
the review was not independent.

## Structured orchestration

If the client offers a structured orchestration tool, propose it only for a
phase with several dependent stages (parallel implementation, integration,
black-box tests, review). Show the stages and contracts first and run it only
after the user opts in.
