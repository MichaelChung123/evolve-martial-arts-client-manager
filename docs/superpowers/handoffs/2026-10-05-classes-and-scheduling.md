# Handoff — Classes and Scheduling (resume at Task 5, Step 9)

Written 2026-10-05 to continue the implementation in a fresh session.

## How to resume

Paste this into the new session:

> Continue implementing `docs/superpowers/plans/2026-08-19-classes-and-scheduling.md` using
> `superpowers:executing-plans` inline, under the Teaching Contract in `CLAUDE.md`. Read
> `docs/superpowers/handoffs/2026-10-05-classes-and-scheduling.md` first — it has the current
> state, decisions that deviate from the plan, and the exact next step. We're on branch
> `feature/enrollment-backend`, mid-Task 5.

## Source documents

- Plan: `docs/superpowers/plans/2026-08-19-classes-and-scheduling.md` (6 tasks)
- Spec: `docs/superpowers/specs/2026-08-19-classes-and-scheduling-design.md`
- Working mode: `executing-plans` inline (not subagents). Teaching Contract applies — the
  assistant writes scaffolding/wiring/services/routes/fixtures/test stubs; the user writes
  model columns, Pydantic/Zod schemas, and test assertions (`TODO(you)` markers).

## Progress

| Task | Branch | PR | State |
|---|---|---|---|
| 1. Program backend | `feature/program-backend` | #10 → `main` | Done, open |
| 2. Programs UI | `feature/programs-ui` | #11 → #10's branch | Done, open |
| 3. Class + Schedule backend | `feature/class-schedule-backend` | #12 → #11's branch | Done, open |
| 4. Classes list UI | `feature/classes-ui` | #13 → #12's branch | Done, open |
| 5. Enrollment backend | `feature/enrollment-backend` | — | **In progress (uncommitted)** |
| 6. Classes detail page | — | — | Not started |

PRs are **stacked and deliberately unmerged** (user's instruction: open PRs, do not merge).
Each new task branches off the previous task's branch, and its PR targets that branch. When
Task 5 is done: commit, push, `gh pr create --base feature/classes-ui`.

## Task 5 — exact state

Done (uncommitted on `feature/enrollment-backend`):

- **Step 1** `apps/api/app/models/class_enrollment.py` — columns + partial unique index
  (`postgresql_where=removed_at.is_(None)`), verified to resolve to
  `class_enrollments.removed_at IS NULL`.
- **Step 2** registered in `app/models/__init__.py`.
- **Step 3** migration `221e20d468e5_create_class_enrollments_table.py` generated and applied.
  Autogenerate *did* keep `postgresql_where` this time (checked by hand, as the plan warns).
- **Step 4** `make_enrollment` fixture in `tests/conftest.py` (requires `class_id=`/`student_id=`
  keyword args — no defaults).
- **Steps 5–8** `tests/test_class_roster.py` and `tests/test_student_classes.py` — assertions
  written and reviewed. All currently fail only with `404` (no routes yet), which is expected.
- **Step 9 (partial)** `apps/api/app/schemas/class_enrollment.py` scaffolded: `EnrollmentCreate`
  written; the three response schemas are still a `TODO(you)`.

**Next action (user's to write):** before the schemas, add two relationships to
`ClassEnrollment` (none exist yet):

```python
student: Mapped["Student"] = relationship()
class_: Mapped["Class"] = relationship()
```

Reason: the service returns raw `ClassEnrollment` ORM objects through
`response_model=RosterEntryResponse`, so `RosterEntryResponse.student` needs `enrollment.student`
to exist. The plan's Step 12 note only mentions `class_`; `student` is needed for the same reason.
One-directional is fine — `Student`/`Class` don't need `back_populates`.

Then: the user fills in `EnrolledStudent`, `RosterEntryResponse`, `StudentClassResponse`.

### Open question to raise when reviewing Step 9

`StudentClassResponse.class_name` is not an attribute on `ClassEnrollment` — even with the
`class_` relationship, `from_attributes=True` looks for `enrollment.class_name` and won't find it.
It needs a deliberate choice (the same problem `ClassResponse.schedule` had in Task 3):
a `model_validator(mode="before")`, a `validation_alias`/`AliasPath("class_", "name")`, or a
property on the model. Let the user pick; verify with a quick `model_validate(...)` check.

### Remaining Task 5 steps (assistant writes these)

- **Step 10** `class_enrollment_service.py` — put `from datetime import UTC, datetime` at the
  top of the file, not inline as the plan's snippet shows.
- **Step 11** roster routes in `routes/classes.py` (409 via `IntegrityError` + `db.rollback()`).
  Worth watching: the test `db_session` binds to a connection with an outer transaction; confirm
  the `db.rollback()` in the 409 path doesn't discard the test's earlier setup in a way that
  breaks assertions that come after it.
- **Step 12** `GET /students/{id}/classes` in `routes/students.py`.
- **Step 13** pytest (targeted + full), `ruff check`, `ruff format --check`, `mypy app`.
- **Step 14** commit `feat: add class roster and student enrollment lookup`, push, open PR.

## Decisions made during implementation (deviations from the plan)

- **mypy `return-value` errors on routes are accepted.** Routes return ORM objects and rely on
  `response_model` for conversion; `students.py`/`auth.py` already had these on `main`. User
  chose to keep `programs.py`/`classes.py` consistent rather than fix them. Expect new ones in
  Task 5's routes too — not a regression.
- **Pre-existing `ruff format` drift** in `app/core/config.py` and `app/models/session.py` is
  out of scope — leave untouched; only format files the task touches.
- **`ClassResponse` uses `model_validator(mode="before")`**, not a `field_validator`, to build
  `schedule` from `schedule_days`/`start_time`/`end_time`. A field-level validator never runs
  when the source object has no matching attribute (verified empirically).
- **`ClassScheduleDay.weekday` is `Integer`**, not `SmallInteger` (user's call).
- **Unused `from datetime import UTC, datetime`** removed from the `test_class_roster.py`
  stub — the plan's template included it but nothing used it.
- **Manual browser checks (Tasks 2, 4, and later 6):** Playwright can't run here — headless
  Chromium needs 26 apt packages and there's no passwordless sudo. User chose the fallback:
  start dev servers, sign up a synthetic user via `POST /api/auth/signup`, `curl` the
  authenticated page with the session cookie to confirm SSR content, and exercise the full
  workflow through the real API. Note this limitation in the PR description.

## Review practices that worked well this session

- **Run the test, don't eyeball it.** Report actual failure output.
- **Discriminating check:** after a test passes, temporarily break the rule it claims to test
  (neuter a `.refine`, drop a `.min(1, ...)`, flatten a `.transform`) and confirm it goes red;
  then restore. This caught several tests that passed for coincidental reasons.
- Recurring mistakes to watch for in the user's tests: `.attr` access on `response.json()`
  (it's a dict/list), calling a factory fixture twice when the same object is needed,
  reassigning a fixture name to its result (`make_class = make_class()`), passing JSX props to
  components that take none, and not `await`ing `userEvent` calls.
- When the user says "give me the answer" / "can you fix these", write it with reasoning and
  verify it — the Teaching Contract's escape hatch.

## Environment

- Docker Desktop must be started manually on Windows; until then `docker` isn't available in WSL
  and `pnpm db:up` fails. Then `pnpm db:up` and `pnpm db:migrate`.
- Backend commands from `apps/api`: `.venv/bin/pytest`, `.venv/bin/ruff`, `.venv/bin/mypy app`,
  `.venv/bin/alembic`.
- Frontend: `pnpm --dir apps/web test|lint|typecheck`.

## Task 6 heads-up (from reading the plan ahead)

- First nested route (`/classes/[id]`): Step 2 changes `nav-list.tsx` to prefix-match nav
  highlighting, keeping `/` exact-match.
- `[id]/page.tsx` stays a thin Server Component; data is fetched client-side in `ClassDetail`
  (no precedent for authenticated Server Component fetches in this codebase).
- Branch it off `feature/enrollment-backend`; PR base is that branch.
- Before finishing the feature: `CLAUDE.md`'s domain glossary needs a "Class" entry (spec's
  Consequences section), and the user strips the `TODO(you)` scaffolding comments themselves.
