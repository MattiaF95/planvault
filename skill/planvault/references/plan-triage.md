# plan-triage

## Responsibilities

1. Consolidate over-granular REQ-IDs before counting or splitting.
2. Validate flows: file ownership, hub files, size, contracts and waves.
3. Decide whether the plan stays single-file or uses the three-core-file split.
4. Detect repeated review patterns and, if found, create `review-audit-template.md`.
5. Validate the planning decisions and the execution header.
6. Set `RETRIAGE: NO` only after structural validation succeeds.

## Preconditions

Triage runs when a draft or an update has set `RETRIAGE: REQUIRED`, when a core
file is missing, or when a plan has no lifecycle fields (written outside
PlanVault). For such a plan, add the lifecycle fields and header first:
`ANALYSIS: COMPLETE` only if every material decision is already confirmed in the
plan, otherwise `IN_PROGRESS`. Never clear `RETRIAGE` while structural
conflicts remain.

## Step 0 — REQ-ID consolidation (always first)

Merge two or more REQ-IDs into one when ALL are true: they would always be
implemented together; neither can be verified alone; they belong to the same
observable outcome; keeping them apart adds no planning or review value.

After merging, renumber the consolidated REQ-IDs within their section. This is
the only time renumbering is allowed, and only before any of them is `[x]`.
Report it to the user in the triage output: *"Consolidated N micro-tasks into M
REQ-IDs in phase X (same outcome: [label])."*

Do not merge REQ-IDs that are independent even if they touch the same file:
they stay separate and share a flow.

## Step 1 — Flow validation

Skip for a single-flow plan with no shared interface.

Verify, and repair or route to plan-update:
- The REQ-ID-to-files map comes from the repository. Recompute the connected
  components: REQ-IDs sharing a file in different flows are merged into one flow
  unless the file is a declared hub file.
- Within a wave no file (production, test, generated) has two owners. Hub files
  are applied only by the coordinator, serially.
- Each flow is within size limits (order of magnitude 8-10 files, one concern,
  no independently verifiable sub-flows) or records a justified exception.
  Oversized flows are split at a contract boundary into sequential waves.
- Every consumed contract has a producer in an earlier wave or is already READY;
  no dependency cycles; statuses only PLANNED, READY, CHANGED; every contract has
  an example with an error case.
- Each flow has the brief fields of the plan-draft template and references
  decisions, contracts and test rows by ID.

## Decision: single file vs three-core-file split

Keep a **single file** (flows inline) when ALL are true: one feature or a
tightly related set of changes; cohesive phases; no phase with more than 10
REQ-IDs after consolidation that cannot be grouped into sub-phases; splitting
would not materially reduce context drift.

Split into **three core files** when ANY is true: the plan spans unrelated
features or domains; a phase has more than 10 independent REQ-IDs that cannot be
sub-phased; the plan will span several sessions and separating spec, strategy
and task state materially reduces drift; the plan has four or more flows, or its
flow briefs make a single file hard to navigate (order of magnitude: over 300
lines).

Raw REQ-ID count alone is never the criterion: 35 well-scoped REQ-IDs in 4
cohesive phases may stay single-file; 20 micro-REQ-IDs across 2 domains may
need a split.

### Three-core-file structure

```text
spec.md    what and why: lifecycle, header, objective, constraints, decisions (D-n), exit criteria, closure and retention
plan.md    how: phases, flows index, contracts, hub files, waves, agent and verification strategy, commit order
tasks.md   REQ-ID checklist with status markers
flows/F<n>-<name>.md   one brief per flow when the plan has two or more flows
```

When converting a single file:
- Move lifecycle fields and header to `spec.md`; never duplicate them.
- Link `spec.md` to `plan.md` and `tasks.md`; both link back to `spec.md` and to
  each other. `plan.md` links to each flow file and each flow file links back.
- Put the documentation ledger in `plan.md` or `spec.md` and link to it.
- Move inline flow briefs to `flows/` unchanged.
- Update Closure and retention so that its artifact list matches the real files.
- Repair relative paths; preserve every decision.

A three-core-file plan may keep a `Decision log` in `spec.md` for decisions
changed by updates; it is optional.

### Sub-phase split

A dense phase in an otherwise single-file plan: consolidate first (Step 0), then
split it with headings (`### Phase 2A — [sub-objective]`), keeping REQ-IDs in
their normal format. Never introduce identifiers such as `REQ-2a.1.1`.

## Reusable review pattern

If the same review or verification steps repeat across at least 2 phases,
create `review-audit-template.md` next to the plan, replace each repeated block
with `[review-audit-template]`, and keep phase-specific checks inline. Otherwise
do not create it.

```markdown
# review-audit-template

## Independent review
- Every active REQ-ID of the phase is implemented, with no silent omission.
- No redundant, duplicated, or unused code was introduced.
- Targeted tests and required verification pass.
- No regression of pre-existing behavior.
- Each flow changed only its owned files; shared interfaces match their READY contract.

Fix or note each confirmed finding (plan-execute, "Main path first") and repeat the relevant verification before marking the phase complete.
```

## Validate planning decisions

The plan must contain, in the form of the plan-draft template (short form for a
minimal plan):
- agent strategy: user limit or explicit sequential fallback, safe count per
  wave, roles with model and effort proposals or "no subagents" with reason;
- verification strategy: selected and excluded checks with reasons, a test table
  per flow covering acceptance and likely or harmful adversarial cases, black-box/E2E decision per
  phase, rollout, review, evidence limits, and a proof of the overall objective;
- flows, hub files, waves and contracts validated as in Step 1, or a single flow;
- a documentation ledger with exact paths, one row and one checkpoint per
  document, or a justified "no changes". Reject plan documents in the ledger,
  rows per REQ-ID, and separate documentation REQ-IDs;
- closure and retention: ARCHIVE or DELETE, exact artifact paths, destination
  (confirmed or "to confirm before plan-execute Step 4"), retained evidence, references,
  authorization, Finalization status PENDING, recovery. Retention is never an
  exit criterion or a REQ-ID;
- exit criteria and final delivery conditions as checkboxes.

Never invent missing user decisions: route semantic gaps to plan-update and keep
the plan not ready. Runtime capacity and model availability may stay unverified
until execution when a fallback is recorded.

## Finalise lifecycle state

- Set `RETRIAGE: NO` in the authoritative location.
- Keep the current `ANALYSIS` value; triage does not decide semantic completeness.
- Validate the six header fields and repair missing or renamed ones.
- Set `EXECUTION_READINESS: READY` only when `ANALYSIS: COMPLETE` and the
  structure is valid; otherwise `NOT_READY`. Keep `PLAN_STATUS: OPEN` and
  `COMPLETION_ALLOWED: NO` while work remains.

## Output

Report in the response, not in the plan: consolidation result, structure
decision and reason, active REQ-ID count, flows and contracts validated (or
single flow), whether `review-audit-template.md` was created, sub-phase splits,
final `RETRIAGE` and readiness. The plan itself only receives the structural
changes and state fields.

Do not ask for extra confirmation when the structure follows confirmed
decisions and changes no semantics; ask only when triage exposes a real
structural or requirements conflict.
