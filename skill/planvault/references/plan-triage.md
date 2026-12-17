# plan-triage

## Responsibilities

1. Consolidate over-granular REQ-IDs before counting or splitting.
2. Count total active REQ-IDs after consolidation.
3. Decide whether the plan remains single-file or uses the 3-core-file split.
4. Detect repetitive review/test patterns across phases.
5. If a reusable pattern is detected, create `review-audit-template.md` alongside the plan files.
6. Leave the plan in an execution-ready structure and set `RETRIAGE: NO` only after structural validation succeeds.

## Preconditions

Triage runs when:
- a new draft has `RETRIAGE: REQUIRED`;
- an update has set `RETRIAGE: REQUIRED`;
- the current plan structure is missing or malformed.

Do not clear the retriage state while unresolved structural conflicts remain.

## Step 0 — REQ-ID consolidation (always first)

Before deciding single-file vs split, scan each phase for over-granular REQ-IDs and consolidate them.

Merge two or more REQ-IDs into one when ALL of the following are true:
- They would always be implemented together in a single session.
- Neither can be meaningfully verified in isolation.
- They belong to the same observable outcome or the same logical capability.
- Separating them adds no planning or review value.

After merging, renumber the consolidated REQ-IDs within their section to keep the namespace clean. This is the only time renumbering is permitted.

Report consolidated REQ-IDs to the user: *"Consolidated N micro-tasks into M REQ-IDs in phase X (all described the same outcome: [label])."*

Do not merge REQ-IDs that are genuinely independent even if they touch the same file.

## Decision: single file vs 3-core-file split

Keep the plan as a **single file** when ALL of the following are true:
- The plan covers a single feature or a tightly related set of changes.
- Phases are cohesive with clear boundaries.
- No phase contains more than 10 REQ-IDs after consolidation that cannot be grouped into clear sub-phases.
- Separating spec, plan, and tasks would not materially reduce context drift.

Split into **3 core files** when ANY of the following is true:
- The plan spans multiple unrelated features or domains.
- A single phase contains more than 10 independent REQ-IDs after consolidation that cannot be cleanly separated into sub-phases.
- The plan is expected to span multiple execution sessions and separating specification, implementation strategy, and task state materially reduces context drift.
- The total REQ-ID count after consolidation makes a single file unwieldy for execution navigation.

Do not use raw REQ-ID count as the sole split criterion. A plan with 35 well-scoped REQ-IDs across 4 cohesive phases may remain single-file. A plan with 20 micro-granular REQ-IDs across 2 unrelated domains may need a split.

### 3-core-file structure

```text
spec.md    ← what and why: lifecycle state, objective, constraints, confirmed decisions, out-of-scope, exit criteria
plan.md    ← how: architecture, phases, dependencies, commit order
tasks.md   ← active and historical REQ-ID checklist with completion status
```

These are the **three core plan files**. Optional supporting artifacts such as `review-audit-template.md` may exist alongside them.

When converting, move the lifecycle fields and execution header to `spec.md`
only and add the cross-links required by `SKILL.md` ("Plan structure").

For a 3-core-file plan, `spec.md` must also maintain the living-document
sections `Decision Log`, `Surprises & Discoveries`, and `Outcomes &
Retrospective`. These sections are not required for a single-file plan unless
the plan itself chooses to include them.

### Sub-phase split

If a single phase is dense but the plan otherwise qualifies as single-file, first consolidate REQ-IDs (Step 0), then split the phase with headings if density remains high.

```markdown
## Phase 2 — [name]

### Phase 2A — [sub-objective A]
- [ ] REQ-2.1.1 ...
- [ ] REQ-2.1.2 ...

### Phase 2B — [sub-objective B]
- [ ] REQ-2.2.1 ...
- [ ] REQ-2.2.2 ...
```

Do not introduce alternate identifiers such as `REQ-2a.1.1`.

## Detecting a reusable review pattern

Scan the plan for sections that:
- Repeat identical or near-identical review/verification steps after multiple phases.
- Use the same independent-review criteria across phases.
- Repeat the same REQ-ID completion audit.

If the same pattern appears across at least 2 phases:
- Create `review-audit-template.md` alongside the plan files.
- Replace each duplicated review block with an explicit reference such as `[review-audit-template]`.
- Preserve phase-specific verification inline when it differs materially from the shared template.

If there is no meaningful repetition, do not create the file.

## `review-audit-template.md` format

```markdown
# review-audit-template

## Independent review
A fresh reviewer, as defined in `coordination.md`, checks the completed phase:
- Every active REQ-ID in the phase was implemented with no silent omission.
- Every scenario has a passing check and every contract field is emitted and
  consumed as declared, including behavior the diff does not touch.
- Affected existing data and rollout steps are handled, not only the code.
- No redundant, duplicated, or unused code was introduced by the phase.
- Targeted tests and required verification pass.
- No confirmed regression in pre-existing observable behaviour was introduced.

Fix confirmed findings and repeat the relevant verification before marking the phase COMPLETE.

## REQ-ID audit
For every active REQ-ID in the phase, preserve its requirement text and update its existing status marker:

- [x] REQ-N.M.n [original requirement text]

Do not add evidence bullets or narrative beneath checklist rows. If the plan
explicitly requires per-REQ evidence, update its existing evidence field
concisely. If any active REQ-ID is incomplete or lacks evidence explicitly
required by the plan, the phase cannot be marked COMPLETE.
```

## Validate planning decisions

Before declaring the structure ready, verify that the plan contains the
decisions required by `plan-draft`:
- Requirements capture: verified current state, confirmed decisions, known
  limits disclosed to the user, no material open question.
- Scenarios for every active REQ-ID, including adversarial cases where
  relevant, and a versioned contract for every REQ-ID that crosses layers,
  processes, or agents (`coordination.md`).
- Data and rollout: affected existing data with a rule-derived selector, and
  the steps that make each outcome live in every target environment.
- Agent strategy: user limit or zero-subagent fallback, safe ceiling derived
  independently of runtime capacity, flows with one owner each, integrator for
  shared files, black-box and review roles, justified model/effort proposals.
- Verification strategy: categories selected or excluded with reasons, the
  E2E criterion applied, concrete checks with fixtures and evidence limits,
  and an overall-objective proof.
- Exact documentation paths, or a justified statement that none are required.
- Closure and retention as defined in `plan-draft`, with a user-confirmed
  archive destination in the plan's repository and retention kept outside the
  exit criteria.

For an open plan, spot-check status markers against the repository: a `[ ]`
already implemented or an `[x]` not present in code is reported, and the marker
is corrected only with evidence. This is a status correction, not a
requirement change. Plans drafted before a rule existed get the missing
decisions for their open REQ-IDs only, through an authorized plan-update;
closed plans are not touched.

Do not invent missing user decisions during triage. Route semantic gaps to
plan-update/draft and keep execution not ready until resolved. Runtime capacity
and model availability may remain unverified until execution only with a safe
recorded fallback.

For a three-core-file plan, keep scenarios, contracts, data and rollout, agent
and verification strategy in `plan.md`; requirements context, limits, and
closure/retention in `spec.md`; the documentation table in one of them with a
link. Repair relative paths when splitting. Do not duplicate authoritative
sections.

## Finalise lifecycle state

After consolidation, structure, and review-pattern validation succeed:

- Set `RETRIAGE: NO` in the authoritative lifecycle location.
- Preserve the current `ANALYSIS` value; triage does not decide semantic completeness.
- If `ANALYSIS: IN_PROGRESS`, the plan remains non-executable even though structural triage is complete.
- Set `EXECUTION_READINESS: READY` only when lifecycle and required plan
  structure are valid. Keep `PLAN_STATUS: OPEN` and `COMPLETION_ALLOWED: NO`
  while any active REQ-ID or exit criterion remains incomplete.
- Validate that the authoritative plan file contains all six standard execution
  header fields. Repair missing or custom fields before setting
  `EXECUTION_READINESS: READY`.

Execution gating follows `SKILL.md`.

## Output

After triage, record or report:
- Consolidation result: how many REQ-IDs were merged and why.
- Structure decision and reason.
- Total active REQ-ID count after consolidation.
- Whether `review-audit-template.md` was created and why.
- Any phases split into sub-phases.
- Final `RETRIAGE` state.
- Whether the plan is ready for execution.

Do not require an extra user confirmation when the structure follows already-confirmed plan decisions and introduces no semantic change. Ask only when triage itself exposes a real structural or requirements conflict.
