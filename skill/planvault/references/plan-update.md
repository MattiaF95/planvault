# plan-update

## Responsibilities

1. Identify the exact REQ-IDs, decisions, flows or sections affected by the change.
2. Detect conflicts between the new instruction and the existing plan.
3. Apply the minimum semantic diff; change only what the request or a necessary dependency requires.
4. Preserve unaffected REQ-IDs, markers and decisions.
5. Set `ANALYSIS` and `RETRIAGE` according to the impact, and keep the six-field header consistent.

Authorization follows SKILL.md: an open plan changes only on an explicit request
to update it; a closed plan needs an explicit request to update, reopen or
resume it. Applying a closed plan's already-authorized finalization is not an
update.

## Conflict detection

Before applying a change, look for content that contradicts it: the same
REQ-ID or decision addressed differently elsewhere; a confirmed constraint or an
out-of-scope declaration that blocks it; disagreement between `spec.md`,
`plan.md` and `tasks.md`; an assumption contradicted by current evidence.

On a real conflict: stop before the conflicting change, report the items and
where they appear, and resolve it only from an explicit user instruction or new
authoritative evidence. Never choose a side silently.

## Update rules

- **Minimum diff**: change only affected requirements, decisions, constraints,
  dependencies or structure; no cosmetic rewrites.
- **REQ-ID continuity**: never renumber (only triage consolidation may).
- **Removed requirement**: keep its ID and mark it `(removed)`.
- **New requirement**: next free ID in its phase and section.
- **Changed completed requirement**: reset `[x]` to `[ ]`, append `(reopened)`
  to the row, and rewrite its text to the new outcome; the ID is its identity.
  Old evidence is never presented as proof of the new state.
- **Changed decision**: update the D-n text and add "(changed: previous decision
  in one line)" so the history stays in the plan.
- **Test table**: only an update may change frozen rows; a reopened flow restarts
  from the updated table.
- **Header**: keep the six fields; `PLAN_STATUS: OPEN` or `BLOCKED` while work
  remains; `COMPLETION_ALLOWED: NO` whenever a requirement is reopened or added;
  `EXECUTION_READINESS: NOT_READY` while `ANALYSIS: IN_PROGRESS` or
  `RETRIAGE: REQUIRED`, otherwise `READY`. Once the conflict that blocked
  execution is resolved, set `PLAN_STATUS: OPEN` and clear the `[!]` marker.
- **New limit**: report a newly discovered limit to the user before recording
  it as accepted under Known limits.
- **Phases and commits**: when phases change, update the commit order so each
  phase still has one commit outcome.
- **Planning decisions**: changes to agent strategy, models, verification,
  flows, contracts, documentation or retention update their existing sections.
  A new DELETE choice needs explicit user authorization.

## ANALYSIS state

- An update the user ordered and fully specified keeps `ANALYSIS: COMPLETE`,
  even when it changes a confirmed decision.
- Set `ANALYSIS: IN_PROGRESS` when material details remain unresolved, evidence
  contradicts a confirmed assumption, or a decision is reopened without a
  replacement. Set it back to `COMPLETE` as soon as they are resolved.
- Pure execution-detail updates never reopen analysis.

## Reopening a closed plan

With explicit authorization: set `PLAN_STATUS: OPEN`, `COMPLETION_ALLOWED: NO`,
`CURRENT_REQ` and `NEXT_ACTION` to the new open work, and keep Finalization
status PENDING: the retention action runs again at the next closure. New
REQ-IDs go in a new phase when the original phases are complete. If the plan is
already archived, restore it to its original location only with explicit
authorization; otherwise update it in place in the archive.

## Contract and flow changes

- **Contract change**: set it CHANGED and update interface, example and the
  producer's test rows. Consumer flows not yet completed get a STALE note and
  only their brief and test rows are refreshed (references by ID need no edit);
  remove the note once they are refreshed.
  For completed consumer flows, reopen only the REQ-IDs whose outcome depends on
  the changed part. The contract returns to READY when the producer passes the
  contract check again.
- **Decision change**: update the flows that reference it, and check whether
  data already written by the earlier implementation becomes invalid: record a
  migration or a known limit. If a flow is
  running, only that flow stops; the coordinator sends the change or relaunches
  it (plan-execute, Coordination).
- **Moving a REQ-ID between flows, changing owned files, hub files or waves**:
  set `RETRIAGE: REQUIRED`.
- **Documentation**: a new impact adds the REQ-ID to the document's existing
  ledger row, or adds one row for a new document; never one row per REQ-ID.

## Dependencies discovered during execution

A necessary dependency handled inline needs no new REQ-ID or row. Create a new
REQ-ID only when it adds a verifiable outcome not in the plan, is independently
verifiable, and the user confirms it is in scope.

## Structural re-triage

Set `RETRIAGE: REQUIRED` when the update:
- grows a phase beyond what can be sub-phased in place;
- adds or removes a separate feature or domain;
- changes whether review logic should be shared;
- changes dependencies or phase boundaries so that the current structure no
  longer fits;
- changes flow membership, file ownership, hub files or waves;
- makes a single file need the split, or a split plan unnecessary;
- finds lifecycle fields missing, duplicated or in the wrong file.

Otherwise keep the current `RETRIAGE` value; never force triage for a small
update, and never set `RETRIAGE: NO`.

| Update | Before | After |
|---|---|---|
| Implementation detail | COMPLETE / NO | COMPLETE / NO |
| User-specified decision change, same structure | COMPLETE / NO | COMPLETE / NO |
| Open decision plus structural change | COMPLETE / NO | IN_PROGRESS / REQUIRED |
| Structure only | COMPLETE / NO | COMPLETE / REQUIRED |

## What not to do

- Do not resolve conflicts silently or add unrelated requirements.
- Do not restructure unaffected sections or renumber REQ-IDs.
- Do not create REQ-IDs for necessary dependencies.
- Do not set `RETRIAGE: NO`.
