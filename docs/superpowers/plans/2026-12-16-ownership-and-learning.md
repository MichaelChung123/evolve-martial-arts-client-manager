# Ownership and Learning Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:executing-plans to work this plan task by task, **inline, under the Teaching Contract in `CLAUDE.md`** (as amended in Task 0). Subagents stay disabled. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** Michael can explain every line of evolve and change any part of it without Claude writing the code, while still learning Next.js and Python through it.

**Architecture:** Three phases. **Phase 1** (Tasks 0–5) walks through the backend that already exists, one area at a time, ending each area with a cold gate and a small change Michael writes himself. **Phase 2** (Tasks 6–9) finishes the enrollment backend under the new learning method, then walks through the frontend the same way. **Phase 3** (Task 10 onward) is new MVP features written by Michael, with about a quarter of the time spent on the October agentic-practice plan.

**Tech Stack:** Next.js (App Router), React 19, TypeScript, TanStack Query, react-hook-form, Zod, Vitest, Testing Library; Python 3.12, FastAPI, Pydantic, SQLAlchemy, Alembic, pytest, ruff, mypy; Postgres via `compose.yaml`; pnpm 11 and Turborepo.

**Spec:** None. This is a learning plan. The decisions behind it (Michael, 2026-12-15 and 2026-12-16):
- evolve stays a learning project for Next.js and Python. A real studio will use it, with no launch date.
- He wants to be able to talk about everything in it. He learned little from filling in `TODO(you)` blanks.
- Budget: 8–10 hours a week, alongside a full-time job search (`~/dev/projects/experience/CLAUDE.md`).
- evolve goes back on his resume, and the GitHub link goes back in his resume header, once the resume gate in Task 10 passes.

## How to start a session

Paste this into a fresh Claude Code session in this repo:

> Continue `docs/superpowers/plans/2026-12-16-ownership-and-learning.md` with superpowers:executing-plans, inline, under the Teaching Contract in `CLAUDE.md`. Read `docs/learning/gate-log.md` to see where I am. Start with the 5-minute cold quiz on my last session, then pick up at the first unchecked step. Before we stop, tick off the steps we finished in this plan.

**First session only** (no gate log or quiz yet):

> Start `docs/superpowers/plans/2026-12-16-ownership-and-learning.md` at Task 0, with superpowers:executing-plans, inline, under the Teaching Contract in `CLAUDE.md`. This is the first session, so there's no quiz or gate log yet. Before we stop, tick off the steps we finished in this plan.

## Global Constraints

- Teaching Contract applies to every task, including the Task 0 amendment once it's committed. **Claude writes no concept-critical code.** Escape hatches still work, but `just write it` or `production speed` on a gate exercise means that gate doesn't count.
- **Notes in `docs/learning/` are Michael's words only.** Claude may add review comments under a `> Claude:` prefix, never rewrite his text.
- **Gates are cold:** a fresh session, notes closed, on a different day from the walkthrough.
- **Time box:** 8–10 hours a week. If a week runs over, log it in the experience Friday review and cut evolve time the next week. The job search comes first.
- From `CLAUDE.md`: pnpm 11.13.0 only, never npm or yarn. Local services from `compose.yaml`. Synthetic data only. Never read or edit `.env`. Ask before deleting files, resetting the database, or running destructive commands. Never claim a command passed without running it.
- Git: short-lived branches, PRs to merge (`CONTRIBUTING.md`). **Michael merges.** Claude never merges a PR.
- API checks after any backend change: `pnpm turbo test lint typecheck --filter=@evolve/api`, plus `.venv/bin/ruff format --check` on only the files the task touched (run from `apps/api`). Web checks: `pnpm turbo test lint typecheck --filter=web`. Known exceptions from the Oct handoff still hold: mypy `return-value` errors on routes, and the existing format drift in `config.py` and `models/session.py`.

## Review Focus

The failure modes most likely to waste this plan, each with the step that guards it:

1. **Claude drifts back to writing concept code to save time.** Guard: Task 0 Step 3 puts the rule in `CLAUDE.md`. Each gate exercise step says "Claude writes no code in this step", and the gate log records who wrote the change.
2. **A gate passes on recognition rather than recall** (he re-reads the explanation, then "explains"). Guard: every gate step runs in a fresh session, with notes closed, on a later day.
3. **Notes turn into Claude's words.** Guard: Global Constraints, plus Task 10 Step 1 checks the notes before the resume gate.
4. **evolve eats job-search time.** Guard: the time box in Global Constraints, checked in the experience Friday review.
5. **Walkthrough sessions become passive reading.** Guard: every area task ends with a change Michael wrote and committed. No area passes without one.

## The gate (used by Tasks 1–5 and 7–9)

Run it in a **fresh session**, notes closed, at least a day after the walkthrough. Claude asks, and Michael answers out loud or in chat:

1. **Trace:** follow one real request or user action through the area from start to finish, naming each file.
2. **Why:** explain one design choice in the area and the alternative it rejected.
3. **What breaks:** say what fails if a named line or piece is removed. Claude picks which.
4. **Two interview follow-ups,** at the level an intermediate developer interview would ask.

Claude grades each answer **solid**, **shaky** or **missed**, honestly, with one line of reason. **Pass** = no "missed", and the area's change exercise is done by Michael with green checks. A shaky answer gets revisited at the start of the next session's quiz.

Record each attempt in `docs/learning/gate-log.md`:

| Area | Date | Trace | Why | What breaks | Follow-ups | Change exercise (who wrote it, PR) | Result |
|---|---|---|---|---|---|---|---|

---

## Phase 1: Own the backend that exists

### Task 0: Set up the learning method

**Files:**
- Modify: `CLAUDE.md` (Teaching Contract, section 2)
- Create: `docs/learning/README.md`, `docs/learning/gate-log.md`

- [x] **Step 1: Park the in-progress enrollment work.** It's uncommitted on `feature/enrollment-backend`, and its tests fail with 404 because there are no routes yet. Michael commits it as a WIP so branches can be switched: `git add apps/api` then `git commit -m "wip: enrollment backend models, migration, tests (routes pending)"`. **Ask Michael** whether to delete the untracked `apps/web/src/app/(app)/programs/page copy.tsx`. Don't add it to the commit.
- [x] **Step 2: Branch** `docs/learning-method` off `main`.
- [x] **Step 3: Propose this replacement for Teaching Contract section 2** ("Write the skeleton, not the solution"). Michael edits the wording and approves it before it's committed:

  > ### 2. Michael writes whole units, not blanks (amended 2026-12-16)
  >
  > Filling in `TODO(you)` blanks taught little, so for concept-critical code:
  > - **He explains first.** Before any explanation, he says what he thinks the code does or how he'd build it. Then you correct.
  > - **He writes whole units.** You give a short spec and the test names. He writes the assertions and the whole unit (function, route, schema, component). You scaffold only imports, wiring and config, never the body of a concept-critical file.
  > - **Hints before code.** When he's stuck, give the next hint: first a question, then the concept or doc to look up, then pseudocode. Code only on "show me the answer", and then he retypes it and explains it back.
  > - **Cold quiz first.** Every session opens with a 5-minute quiz on the last session's material, before any work.
  > - **His notes are his.** `docs/learning/` is in his words. You comment under a `> Claude:` prefix and never rewrite.

- [x] **Step 4: Create** `docs/learning/README.md`: a one-paragraph purpose, the list of areas (B1–B5, F1–F3, matching Tasks 1–5 and 7–9), and the gate definition copied from this plan. Create `docs/learning/gate-log.md` with the table header above.
- [x] **Step 5: Commit, push and open a PR.** Stage `CLAUDE.md`, `docs/learning/`, this plan file and `docs/superpowers/handoffs/` (both are untracked and carried over from the old branch). Commit message: `docs: amend teaching contract and add learning log`. Michael merges.

### Task 1: B1, app skeleton and config

**Read** (Michael reads first, then writes his explanation in `docs/learning/b1-skeleton.md`): `apps/api/app/main.py`, `core/config.py`, `db/session.py`, `db/base.py`, `api/deps.py` (the `get_db` part), `api/routes/health.py`, `alembic.ini`, `alembic/env.py`.

**Concepts to cover:** pydantic-settings and `.env` loading, `@lru_cache` on `get_settings`, FastAPI dependency injection with `Depends`, session-per-request with `yield`, CORS with credentials, how Alembic finds the models. Vue/Express contrast: Express middleware vs FastAPI dependencies.

- [ ] **Step 1:** Michael writes his explanation of how a request reaches a route and gets a DB session. **Then** Claude corrects it, and he updates the note in his words.
- [ ] **Step 2: Change exercise (Claude writes no code in this step).** `GET /api/health` returns `{"status": "healthy", "environment": <settings.environment>}`, using `get_settings` through `Depends` rather than importing a module global. He writes the test `test_health_reports_environment`, which overrides the settings dependency through `app.dependency_overrides` and asserts `environment == "test"`. Branch `learn/b1-health-environment`, then API checks, then a PR. Michael merges.
- [ ] **Step 3: Gate B1,** in a later fresh session. Log it.

### Task 2: B2, authentication

**Read:** `core/security.py`, `models/user.py`, `models/session.py`, `schemas/auth.py`, `services/auth_service.py`, `api/routes/auth.py`, `api/deps.py` (`get_current_user`), the users and sessions migration. Note: `b2-auth.md`.

**Concepts:** password hashing (which library, and why not your own), server-side sessions vs JWTs, the httpOnly cookie, `get_current_user` as a router-level dependency, why login gives the same error for an unknown email and a wrong password.

- [ ] **Step 1:** Explain first (login request to cookie to `/me`), then Claude corrects, then he updates the note.
- [ ] **Step 2: Change exercise (Claude writes no code in this step).** Emails are normalized (whitespace stripped, lowercased) on signup and login, using a Pydantic validator on `SignupRequest` and `LoginRequest`. Tests he writes:
  - `test_signup_normalizes_email`: signup with `"  Coach@Studio.COM "` returns `email == "coach@studio.com"`.
  - `test_login_is_case_insensitive`: after that signup, login with `"COACH@studio.com"` returns 200.
  - `test_signup_rejects_case_variant_duplicate`: a second signup with `"coach@STUDIO.com"` gets the same status code as the existing duplicate-email case.

  Then API checks and a PR.
- [ ] **Step 3: Gate B2.** Log it.

### Task 3: B3, students

**Read:** `models/student.py`, `schemas/student.py`, `services/student_service.py`, `api/routes/students.py`, the students and `archived_at` migrations, `tests/test_students_archive.py`, `tests/test_students_filter.py`. Note: `b3-students.md`.

**Concepts:** route, service and model layering, `StudentCreate` vs `StudentUpdate` (PATCH semantics with `exclude_unset`), archive instead of delete, the `StrEnum` status filter, `from_attributes`.

- [ ] **Step 1:** Explain first (the PATCH path in particular), then Claude corrects, then he updates the note.
- [ ] **Step 2: Change exercise (Claude writes no code in this step).** Name search, which is an MVP item. `GET /api/students?search=<text>` matches first or last name, case-insensitively, combined with the existing `status` filter. Blank or whitespace-only `search` behaves like no search. Tests he writes in `tests/test_students_search.py`:
  - `test_search_matches_first_or_last_name_case_insensitive`
  - `test_search_combines_with_status_filter`: an archived match is excluded under `status=active`.
  - `test_blank_search_returns_all`

  Then API checks and a PR.
- [ ] **Step 3: Gate B3.** Log it.

### Task 4: B4, programs and classes (review and merge the stacked PRs)

**Read by reviewing:** PRs #10 (Program backend), #11 (Programs UI), #12 (Class and schedule backend), #13 (Classes list UI), in that order. Use `gh pr diff <n>`. Note: `b4-programs-classes.md`.

**Concepts:** relational modeling for `Class` and `ClassScheduleDay`, the `model_validator(mode="before")` that builds `schedule` (and why a field validator didn't work), the `weekday` integer choice, archive and restore symmetry across resources.

- [ ] **Step 1: Review each PR as if a teammate wrote it.** Michael writes his review comments first. Claude then adds what he missed, as review comments, not rewrites. He fixes anything blocking on the PR branch himself.
- [ ] **Step 2: Merge the stack.** Michael merges #10 into `main`, retargets #11 to `main` (`gh pr edit 11 --base main`) and merges it, then does the same for #12 and #13. After each merge, `git pull` on `main` and run the full API and web checks.
- [ ] **Step 3: Change exercise (Claude writes no code in this step).** `GET /api/classes?program_id=<id>` filters classes by program and combines with the status filter. An unknown `program_id` returns an empty list, not a 404. Tests: `test_filter_classes_by_program`, `test_unknown_program_returns_empty_list`. Branch off `main`, then a PR.
- [ ] **Step 4: Gate B4.** Log it.

### Task 5: B5, the test setup

**Read:** `tests/conftest.py`, the `db_session` fixture (outer transaction per test), the factory fixtures (`make_class`, `make_enrollment`), how the test client gets its session. Note: `b5-testing.md`.

**Concepts:** why each test runs inside a transaction that's rolled back, factory fixtures vs plain fixtures, `dependency_overrides`, the recurring mistakes listed in the Oct handoff (`.attr` on `response.json()`, calling a factory twice, reassigning a fixture name).

- [ ] **Step 1:** Explain first (how a test gets an isolated database), then Claude corrects, then he updates the note.
- [ ] **Step 2: Break and fix.** On a throwaway branch `learn/b5-break`, Claude makes **one** undisclosed change that breaks test isolation or a fixture, without telling Michael which one. Michael finds it using test output and `systematic-debugging` (he forms the hypothesis and runs the experiment). He writes the diagnosis in his note. Delete the branch afterward; nothing merges.
- [ ] **Step 3: Gate B5.** Log it.

## Phase 2: Finish enrollment, then own the frontend

### Task 6: Finish the enrollment backend (old classes plan Task 5) under the new method

Source: `docs/superpowers/handoffs/2026-10-05-classes-and-scheduling.md`. That handoff assigned steps 10–12 to the assistant. **Under the amended contract, Michael writes them.**

- [ ] **Step 1:** Rebase `feature/enrollment-backend` onto the new `main` (Michael runs it, Claude explains any conflicts). Its base PR (#13) is merged by now.
- [ ] **Step 2: Michael writes** the `student` and `class_` relationships on `ClassEnrollment`, then the three response schemas (`EnrolledStudent`, `RosterEntryResponse`, `StudentClassResponse`). He decides how `class_name` gets populated (a `model_validator`, an `AliasPath`, or a model property) and explains why. He proves it with a quick `model_validate(...)` check.
- [ ] **Step 3: Michael writes** `class_enrollment_service.py`, the roster routes in `routes/classes.py` (409 on a duplicate active enrollment via `IntegrityError` plus `db.rollback()`), and `GET /students/{id}/classes` in `routes/students.py`. Watch the rollback against the test's outer transaction, as the handoff warns.
- [ ] **Step 4:** Targeted and full `pytest`, then the rest of the API checks. All the tests written in October must pass without edits to their assertions.
- [ ] **Step 5:** Squash the WIP commit into `feat: add class roster and student enrollment lookup`, push, and open a PR to `main`. Michael merges.

### Task 7: F1, App Router and the auth boundary

**Read:** `apps/web/src/app/layout.tsx`, `app/(app)/layout.tsx`, `app/login/page.tsx`, `middleware.ts`, `lib/session.ts`, `lib/auth-server.ts`, `lib/auth.ts`. Note: `f1-app-router.md`.

**Concepts:** Server vs Client Components, route groups like `(app)`, `requireCurrentUser` in the layout, reading cookies on the server, and why the middleware only matches `/`, `/login` and `/signup` while the layout still protects `/classes`. Vue contrast: Vue Router guards vs server-side layout checks.

- [ ] **Step 1:** Explain first (what runs on the server and what in the browser when a signed-out user opens `/classes`), then Claude corrects, then he updates the note.
- [ ] **Step 2: Change exercise (Claude writes no code in this step).** An `/account` page in `(app)` that is a **Server Component** (no `"use client"`). It shows the signed-in user's email and account creation date from `requireCurrentUser`, plus a link in the account menu. Test: `account-menu.test.tsx` gains `links to the account page`. Then web checks and a PR.
- [ ] **Step 3: Gate F1.** Log it.

### Task 8: F2, data fetching with TanStack Query

**Read:** `lib/api.ts`, `lib/students.ts`, `providers/query-provider.tsx`, `components/students/student-list.tsx`, `student-row-actions.tsx`, `student-form.tsx` (the mutation and `invalidateQueries`). Note: `f2-data-fetching.md`.

**Concepts:** query keys, cache invalidation after a mutation, loading and error states, why server data doesn't go in global state. Vue contrast: a Pinia store holding fetched data vs the query cache.

- [ ] **Step 1:** Explain first (what happens to the list after archiving a student), then Claude corrects, then he updates the note.
- [ ] **Step 2: Change exercise (Claude writes no code in this step).** A search box on the student list, using Task 3's `search` parameter. The search text is part of the query key, input is debounced about 300 ms, and the empty state says no students match. Tests in `student-list.test.tsx` (new): `filters the list by search text`, `shows the no-match message`. Then web checks and a PR.
- [ ] **Step 3: Gate F2.** Log it.

### Task 9: F3, forms and validation across both layers

**Read:** `schemas/student.ts`, `components/students/student-form.tsx`, `components/classes/class-form.tsx` and its test, and the matching Pydantic schemas. Note: `f3-forms.md`.

**Concepts:** react-hook-form with the Zod resolver, Zod schema design, frontend validation for usability vs the backend as the source of truth, and how a 409 or 422 from the API gets shown in the form.

- [ ] **Step 1:** Explain first (what happens when a duplicate email is submitted), then Claude corrects, then he updates the note.
- [ ] **Step 2: Change exercise (Claude writes no code in this step).** A date of birth can't be in the future. The backend rule is a Pydantic validator on `StudentBase` and `StudentUpdate`, and it returns 422. The frontend rule is a Zod `refine` with the message `Date of birth can't be in the future`. Tests: `test_future_date_of_birth_rejected` (API), and `rejects a future date of birth` in a student form test (web). Then API and web checks and a PR.
- [ ] **Step 3: Gate F3.** Log it.

## Phase 3: Resume gate, then new features

### Task 10: Resume gate

- [ ] **Step 1: Check the gate log.** B1–B5 and F1–F3 all passed, each change exercise written by Michael. Skim the notes to confirm they're in his words.
- [ ] **Step 2: Michael writes the repo `README.md`** (Claude may suggest an outline only): what evolve is, the stack, how to run it (from `startup.md`), and one honest line that it's a learning project for Next.js and Python. Then a PR.
- [ ] **Step 3: GitHub.** Michael pins this repo, unpins or archives the 2019 bootcamp repos, and decides on "Include private contributions".
- [ ] **Step 4: Tell the experience session it passed.** The criteria live under "Header" in `~/dev/projects/experience/master_resume.md`. That session handles the resume:
  - evolve goes back on as a learning project.
  - Next.js joins the Skills section.
  - The GitHub link comes back after about a month of steady activity.
  - Python and FastAPI stay off the Skills section until Task 11's Python gate.

### Task 11 onward: MVP features, written by Michael

Each feature starts with `brainstorming` and then a design spec and a plan, as before, and runs under the amended contract. Order: the classes detail page (old classes plan Task 6, then the "After Task 6" glossary commit), guardians, households, attendance, then the staff dashboard.

- **Python gate,** after two backend features: a cold Python interview drill covering idiomatic Python, Pydantic, SQLAlchemy sessions, sync vs async in FastAPI, and pytest fixtures. Passing adds Python and FastAPI to the resume Skills section.
- **About a quarter of evolve time goes to** `docs/superpowers/plans/2026-10-05-agentic-engineering-practice.md`, starting with Phase A (Tasks 0–3) and then Phase B. That plan's evidence log lives in `~/dev/projects/experience/agentic-engineering/`.

## Rough calendar at 8–10 hours a week

Holidays may stretch this. The order matters more than the dates.

| Week of | Tasks |
|---|---|
| Dec 16 | 0, 1, 2 |
| Dec 23 | 3, 4 |
| Dec 30 | 5, 6 |
| Jan 6 | 7, 8 |
| Jan 13 | 9, 10 |
| Jan 20 on | 11 onward |
