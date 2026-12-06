# Handoff Plan Template

Every plan is written for an executor model that has **zero context**: it has not seen the advisor session, the audit, the other plans, or any prior conversation. It may be a smaller/cheaper model. Assume it is competent at following explicit instructions and weak at filling gaps, recovering from ambiguity, or knowing when to stop.

Three properties make a plan executable by a weaker model:

1. **Self-contained context** — everything needed is in the file: paths, code excerpts, conventions, commands.
2. **Verification gates** — explicit step checks, completed-block checks, advisor review and final integration checks with observable expected results. The executor never substitutes its own success claim for evidence.
3. **Hard boundaries and escape hatches** — explicit out-of-scope list, and "STOP and report" conditions instead of letting the model improvise when reality doesn't match the plan.

File naming: `<plan-dir>/NNN-short-slug.md`, numbered in recommended execution order. Use the skill-selected `plans/` or `advisor-plans/` directory. Group related steps into connected blocks; a small coherent plan can be one block.

---

## Template

```markdown
# Plan NNN: <Imperative title — what will be true after this plan>

> **Executor instructions**: Implement only the connected block and steps
> assigned by the advisor, following their order and required checks. Read
> the overall goal, relevant prerequisites and shared contracts. The full
> plan is reference material, not permission to execute unassigned blocks.
> Stop and report on STOP conditions. Do not update plan/index/checkpoints,
> commit, push or merge. The advisor reviews and owns completion status.
>
> **Drift check (run first)**: Inspect `git status --short`,
> `git diff <planned-at SHA> -- <assigned paths>` and relevant untracked files.
> Compare live code with Current state and the latest accepted checkpoint.
> Preserve protected pre-existing changes; stop on unexplained drift.

## Status

- **Priority**: P1 | P2 | P3
- **Effort**: S | M | L
- **Risk**: LOW | MED | HIGH
- **Depends on**: <plan-dir>/NNN-*.md (or "none")
- **Category**: bug | security | perf | tests | tech-debt | migration | dx | docs | direction
- **Planned at**: commit `<short SHA>`, <YYYY-MM-DD>

## Why this matters

2–5 sentences. The problem, its concrete cost, and what improves when this
lands. Written so the executor (and a human reviewer) understands the intent —
intent is what lets a correct judgment call happen when a detail is off.

## Current state

The facts the executor needs, inlined — never "as discussed" or "see audit":

- The relevant files, each with one line on its role:
  - `src/orders/api.ts` — order-list endpoint; contains the N+1 (lines 130–160)
- Excerpts of the code as it exists today (short, with `file:line` markers),
  enough that the executor can confirm it's looking at the right thing.
- The repo conventions that apply here, with a pointer to one exemplar file:
  "Error handling follows the Result pattern — see `src/lib/result.ts` and its
  use in `src/users/api.ts:40-60`. Match it."
- Any documented vocabulary or design constraints the plan must honor, inlined
  from the intent/design docs found in recon: the relevant `CONTEXT.md` terms
  the executor should use in names and comments, the `DESIGN.md` tokens/components
  to reuse, or the ADR whose decision this work must stay consistent with. Quote
  the specific lines — the executor has not read those docs.

## Connected assignment and prerequisites

- Overall goal, shared contracts and accepted prerequisite changes.
- Protected dirty files, their owners and pre-dispatch baseline; "none" if clean.
- Assigned block/steps and allowed files; stop at this boundary. For a small
  coherent plan, assign all steps as one block. Otherwise list blocks and
  dependencies; each independent block receives a fresh executor.
- Profile: `agent_foreman_executor`; model: `gpt-6-luna`; reasoning: `max`.
- Canonical full-plan path and relevant source/convention references.

## Commands you will need

| Purpose   | Command                  | Expected on success |
|-----------|--------------------------|---------------------|
| Install   | `pnpm install`           | exit 0              |
| Typecheck | `pnpm typecheck`         | exit 0, no errors   |
| Tests     | `pnpm test -- <filter>`  | all pass            |
| Lint      | `pnpm lint`              | exit 0              |

(Exact commands from this repo — verified during recon, not guessed. Include
an install command only when the approved assignment explicitly requires it.)

## Suggested executor tools

(Optional.) Name a skill or tool in the plan only if it is available to the
executor and helps implement or verify a specific step. Explain what to use it for.

- Reference docs worth reading before starting, by path or URL.

## Scope

**In scope** (the only files you should modify):
- `src/orders/api.ts`
- `src/orders/api.test.ts` (create)

**Out of scope** (do NOT touch, even though they look related):
- `src/orders/legacy-api.ts` — deprecated path, scheduled for deletion;
  changing it wastes effort and risks the v1 clients still pinned to it.
- Any change to the public response shape — clients depend on it.

## Git workflow

(Use the current user-selected checkout/worktree.)

- Workspace: <absolute repo/worktree path>.
- Do not create or switch branches, revert existing work, commit, push, merge
  or open a PR. Return the working diff for advisor review.

## Steps

### Step 1: <imperative title>

What to do, precisely. Reference exact files/symbols. Include the target code
shape when it's load-bearing (the pattern to produce, not necessarily every
line).

**Verify**: `<command>` → <expected output>

### Step 2: ...

(Each step small enough to verify independently. Order steps so the codebase
is never broken between steps when possible — e.g. add new path, switch
callers, then remove old path.)

## Test plan

- New tests to write, in which file, covering which cases (list them:
  happy path, the specific bug/regression this plan fixes, named edge cases).
- Which existing test to use as the structural pattern:
  "model after `src/users/api.test.ts`".
- Verification: `<test command>` → all pass, including N new tests.

### Verification schedule

| Gate | Owner / when | Exact command or procedure / expected result | Evidence path |
|------|--------------|----------------------------------------------|---------------|
| Step | Executor / relevant implementation step | Targeted check: ... | ... |
| Block | Executor / after last relevant block edit | Block bundle: ... | ... |
| Review | Advisor / completed block | Actual diff/contracts plus independent proportionate checks: ... | ... |
| Final | Assigned runner, advisor accepts / final relevant state | Required integration/runtime/acceptance checks: ... | ... |

Reuse an unchanged result only after verifying its command, result, source
state and relevant environment still match; record that reuse. Relevant edits,
failures, drift, new risks or an explicit requirement invalidate reuse. Keep
required independent checks and every approved gate; missing evidence is pending.

## Communication contract

The executor proceeds through the assigned steps without per-step permission.
Report a STOP/blocker or material risk/contract decision immediately; otherwise
return one final block report. No acknowledgment, routine per-step messages or
duplicate final reports via send_message. Higher-priority user updates still apply.
Include assigned/completed steps, changed files, contract decisions, exact checks
and evidence/source state, remaining work and blockers. The advisor waits using
event-driven wait_agent, follows runtime/update requirements, reviews completed
blocks and returns ordinary corrections as one actionable list.

## Done criteria

Machine-checkable. ALL must hold:

- [ ] `pnpm typecheck` exits 0
- [ ] `pnpm test` exits 0; new tests for <X> exist and pass
- [ ] `rg -n "<old pattern>" src/` returns no matches
- [ ] Executor changes stay in scope; protected pre-existing changes remain intact
- [ ] All assigned blocks reviewed and accepted; required final checks pass
- [ ] Required runtime, visual and owner acceptance completed where applicable;
      unavailable or pending gates keep the work unfinished
- [ ] Advisor updates `<plan-dir>/README.md` after review

## STOP conditions

Stop and report back (do not improvise) if:

- The code at the locations in "Current state" doesn't match the excerpts
  or accepted checkpoint, and the difference is not an accepted prerequisite
  or protected pre-existing change.
- A step's verification fails twice after a reasonable fix attempt.
- The fix appears to require touching an out-of-scope file.
- You discover the assumption "<key assumption>" is false.

## Review checkpoint (advisor-owned)

Update at reviewed block boundaries and before replacing an executor, not
after every internal step. Preserve accepted work when resuming this plan.

- Assigned block/steps, executor identifier and profile/model/effort.
- Executor-reported results versus advisor-accepted results.
- Changed files, accepted contracts and protected pre-dispatch dirty state.
- Exact checks, results, evidence/source state and any reused evidence.
- Remaining work, missing gates, blockers and next assignment.

Use this checkpoint and the next block's self-contained task packet for a
replacement; do not pass the previous conversation or unrelated plan sections.

## Maintenance notes

For the human/agent who owns this code after the change lands:

- What future changes will interact with this (e.g. "if pagination is added
  to this endpoint, the batching in step 2 must be revisited").
- What a reviewer should scrutinize in the PR.
- Any follow-up explicitly deferred out of this plan (and why).
```

---

## Index file: `<plan-dir>/README.md`

Written and updated only by the advisor:

```markdown
# Implementation Plans

Generated by Agent Foreman on <date>. The advisor assigns connected blocks in
dependency order, reviews each result and maintains this index. Executors honor
their assignment and STOP conditions; they do not change status.

## Execution order & status

| Plan | Title | Priority | Effort | Depends on | Status |
|------|-------|----------|--------|------------|--------|
| 001  | ...   | P1       | S      | —          | TODO   |
| 002  | ...   | P1       | M      | 001        | TODO   |

Status values: TODO | ACTIVE | DONE | BLOCKED | STALE.
Record a one-line reason for BLOCKED or STALE. Preserve completed history.
Keep one plan ACTIVE unless the user explicitly selected batch execution.

## Dependency notes

- 002 requires 001 because <reason>.

## Findings considered and rejected

- <finding>: not worth doing because <one line>. (So nobody re-audits it.)
```

## Quality bar — check before finishing each plan

- Could a model that has never seen this repo execute this with only the plan file and the repo? If any step requires knowledge from the advisor session, inline that knowledge.
- Is every verification a command with an expected result, not a judgment ("make sure it works")?
- Does every step name exact files and symbols, not "the relevant module"?
- Are the STOP conditions specific to this plan's actual risks, not boilerplate?
- Would a reviewer reading only "Why this matters" + "Done criteria" understand what they're approving?
- No secret values anywhere in the file — locations and credential types only.
- "Planned at" SHA is filled in and the in-scope paths in the drift check match the Scope section.
- Assignments include a fresh-context packet, connected boundaries and checks.
- Only the advisor owns status; no instruction tells the executor to commit
  or execute an unassigned block. Every approved acceptance gate remains.
