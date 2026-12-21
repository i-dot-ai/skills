---
name: acceptance-check
description: Check a change in the running app the way a user would reach it, against the ticket's frozen acceptance criteria, with a fresh verifier and screenshot evidence. Use when the user asks to check, verify or acceptance-test a branch or ticket in the app, or when issue-to-pr reaches its exercise step.
---

Check the branch in the running web app against the acceptance criteria, and **report**; change no code. Scope: what a user can see or do in the browser, and the app's own URLs (API routes). Every run ends **checked**, **needs criteria**, **needs a run guide** or **could not verify**.

**Inputs:** a ticket or spec, the branch, the base (default `origin/<default>`). Evidence goes in `.acceptance/`, listed in `$(git rev-parse --git-common-dir)/info/exclude`.

## 1. Freeze the criteria

Quote the ticket's criteria verbatim and number them, each with its page. Tag those outside the scope (docs, tests) **not in the app**. One with a Then before any When, or that describes what a page shows before you act, gets an **image**: record its state's name ("Brent selected") and URL on the branch and on the base (the nearest state if the base lacks it).

A vague criterion gets a proposed Given / When / Then reading; a ticket with none gets proposed criteria. Interactive, ask and test the accepted wording; otherwise end with **needs criteria** (a human accepts by editing the ticket and re-running).

Write `.acceptance/criteria.md`: per criterion its number, verbatim text, page and any image URLs. It is now frozen.

## 2. Start the app

Follow the run guide, `docs/agents/run.md` from the branch, else the default branch; with none, end with **needs a run guide** (`/onboard-repo` writes one). Run one copy at a time from its own `git worktree`: the branch now, the base in step 4, with the same test data. If a stack you didn't start holds the ports, leave it: ask its owner if interactive, else end with **could not verify**. If the run must depart from the run guide (a loader down for a reason outside the change), say how in one line after Notes.

If the branch's first criterion page fails to load cleanly, end with **could not verify**.

## 3. Verify

Dispatch a subagent, started with a fresh context window, whose whole prompt is [VERIFIER.md](VERIFIER.md) filled in. Restrict it to browser and read-only tools where the harness allows.

## 4. Capture

For each image state, follow [CAPTURE.md](CAPTURE.md), the branch side first, then the base's. The verifier sees only the branch: make any base comparison yourself, marked "compared by the checker".

## 5. Report

Write `.acceptance/report.md` and show it or return it:

```markdown
### Acceptance check
**Checked by an agent in the running app, not tested with users.** <p> pass, <f> fail, <u> unknown, <n> not in the app. `<branch>` <sha> vs `<base>` <sha>.

**Criteria** (<from <ticket> | not in <ticket>; proposed by the agent, agreed by <name> before the check>):

1. Pass: <short name>
2. Fail: <short name>
3. Not in the app: <short name>

![<Page>, <state>: before and after](./<page>-<state>.png)

#### 1. Pass: <short name>

> <criterion, verbatim>

- <what the verifier did and saw, one step per bullet, citing marks: (**1.1**; before, <what it was>)>

#### Changes not in the criteria

- **?1** <where>: <what changed>

#### Notes

- <issue a user would see outside the criteria, and where>
```

Each image goes above the first section it covers, never inside the list. Not-in-the-app criteria appear only in the list. Unknowns give the reason; notes, at most five. After Notes, uncounted, add when they apply "Verifier tools were not restricted" and the departure line. Keep image paths relative so `gh pr edit --attach` can upload them; images go nowhere else.
