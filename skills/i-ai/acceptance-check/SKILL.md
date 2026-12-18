---
name: acceptance-check
description: Check a change in the running app the way a user would reach it, against the ticket's frozen acceptance criteria, with a fresh verifier and screenshot evidence. Use when the user asks to check, verify or acceptance-test a branch or ticket in the app, or when issue-to-pr reaches its exercise step.
---

Check the branch in the running web app against the acceptance criteria, and **report**; change no code. Every run ends **checked**, **needs criteria** or **could not verify**.

**Inputs:** a ticket or spec, the branch, the base (default `origin/<default>`). Evidence goes in `.acceptance/`, listed in `$(git rev-parse --git-common-dir)/info/exclude`.

## 1. Freeze the criteria

Quote the ticket's criteria verbatim and number them, each with its page. Tag those the app can't show (docs, tests) **not in the app**. One with a Then before any When, or that describes what a page shows before you act, gets an **image**: record its state's name ("Brent selected") and URL on the branch and on the base (the nearest state if the base lacks it).

A vague criterion gets a proposed Given / When / Then reading; a ticket with none gets proposed criteria. Interactive, ask and test the accepted wording; otherwise end with **needs criteria** (a human accepts by editing the ticket and re-running).

Write `.acceptance/criteria.md`: per criterion its number, verbatim text, page and any image URLs. It is now frozen.

## 2. Start the app

Start the branch, and for image criteria the base, each in its own `git worktree` with its own ports and container names (reuse the branch's dependencies if the lockfiles match); leave any stack you didn't start alone. Use the run recipe (`.claude/skills/verify`, `.claude/skills/run-*` or `docs/agents/`) from the branch, else the default branch; with none, note the steps that worked. Synthetic data only, identical on both sides; if the repo's loader fails for a reason outside the change, load its fixtures another way and say so.

If either app's first criterion page fails to load cleanly, end with **could not verify**.

## 3. Verify

Dispatch a subagent, started with a fresh context window, whose whole prompt is [VERIFIER.md](VERIFIER.md) filled in. Restrict it to browser and read-only tools where the harness allows.

## 4. Capture

For each image state, follow [CAPTURE.md](CAPTURE.md).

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

Each image goes above the first section it covers, never inside the list. Not-in-the-app criteria appear only in the list. Unknowns give the reason; notes, at most five. After Notes, uncounted, add when they apply "Verifier tools were not restricted" and a proposed run recipe. Keep image paths relative so `gh pr edit --attach` can upload them; images go nowhere else.
