# Learning log

The goal is that I can explain every line of evolve and change any part of it without Claude writing the code, while still learning Next.js and Python through it. Each area below gets a walkthrough, a note in my own words, a small change I write myself, and a cold gate. The plan is `docs/superpowers/plans/2026-12-16-ownership-and-learning.md`.

## Areas

| Area | Topic | Plan task |
|---|---|---|
| B1 | App skeleton and config | Task 1 |
| B2 | Authentication | Task 2 |
| B3 | Students | Task 3 |
| B4 | Programs and classes | Task 4 |
| B5 | The test setup | Task 5 |
| F1 | App Router and the auth boundary | Task 7 |
| F2 | Data fetching with TanStack Query | Task 8 |
| F3 | Forms and validation across both layers | Task 9 |

## The gate

Run it in a **fresh session**, notes closed, at least a day after the walkthrough. Claude asks, and Michael answers out loud or in chat:

1. **Trace:** follow one real request or user action through the area from start to finish, naming each file.
2. **Why:** explain one design choice in the area and the alternative it rejected.
3. **What breaks:** say what fails if a named line or piece is removed. Claude picks which.
4. **Two interview follow-ups,** at the level an intermediate developer interview would ask.

Claude grades each answer **solid**, **shaky** or **missed**, honestly, with one line of reason. **Pass** = no "missed", and the area's change exercise is done by Michael with green checks. A shaky answer gets revisited at the start of the next session's quiz.

Attempts are recorded in `gate-log.md`.
