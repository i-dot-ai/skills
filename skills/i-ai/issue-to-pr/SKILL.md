---
name: issue-to-pr
description: Take one named ready-for-agent issue to a reviewed, CI-green pull request. Use when the user or a calling skill gives a specific issue (`#12`, `INS-12`) to implement through to a PR, or to resume one parked earlier.
---

# Issue to PR

Takes one issue from the tracker to a pull request that is ready for a human to merge. Never merge.

## The tracker

Read `docs/agents/issue-tracker.md` and `docs/agents/triage-labels.md` from the default branch (`git show origin/<default>:docs/agents/issue-tracker.md`; the local checkout may be on another branch). Every **bold** operation below (**Read for the gate**, **Claim**, **Branch**, **Park** and the rest) is defined in its `## Agent work` section. Use that definition, and the label names from `triage-labels.md` wherever this skill says `ready-for-agent` or `needs-info`. If either file or the section is missing, stop and tell the user to run `/onboard-repo`.

`<id>` below is the issue's reference as the tracker writes it.

## Decisions

A decision is the user's only when nothing an agent can reach settles it: not the issue and its comments, ADRs, docs, the code, nor a second agent asked to weigh the evidence. Settle everything else yourself and record it as a judgement call in the PR body.

How a user decision is handled depends on the mode, given as an argument after the issue:

- **Default:** bring it back to the user. Ask, with the options and your recommendation, wait for the answer, record it on the PR, and continue. If you are a subagent, return the question to your caller and stop until you are resumed with the answer.
- **`autonomous`** (only when the user or a calling skill asks for it): never wait. **Park** the issue as in "Stopping", with the question, its options and your recommendation as the reason. The human answers on the issue and swaps the label back; re-running the skill on the issue resumes the work (see step 1).

For a plan of several dependent tickets on one integration branch, use `implement-spec` instead.

## 1. Check the gate, then claim

**Read for the gate**. Continue only if all hold:

- The issue is **Open** and labelled `ready-for-agent`.
- The **Assignee check** says it is free, or yours.
- No blocker is **Open**.
- No **Linked PR** is open, except a draft on a **Branch** of this issue (a resume).
- It states acceptance criteria or a testable outcome.

If any fails, stop and report which, changing nothing on the tracker. Otherwise **Claim** it.

**Resume** when a **Branch** of this issue exists on the remote: it is this skill's own stopped work. Keep that branch name in step 2, and read the issue comments: an answer to the question it was parked on settles that decision.

## 2. Branch and draft PR

- `git fetch origin`, then `git worktree add --no-track -b <branch> <repo>/worktrees/<dir> origin/<default>`, where `<branch>` is the issue's **Branch** name and `<dir>` is that name with `/` replaced by `-`. Push with `git push -u origin <branch>` (a tracking branch would push to the default branch). When resuming, after `git fetch origin` run `git worktree add -B <branch> <repo>/worktrees/<dir> origin/<branch>` instead (this resets any stale local copy) and skip the push; skip opening a draft PR if one is open.
- If `.pre-commit-config.yaml` exists and `git rev-parse --git-path hooks/pre-commit` names no file, run `uvx pre-commit install`.
- Make the first commit as soon as there is real work, push, and open a **draft** PR whose body starts with the **PR link line**, so the tracker shows the issue in progress. A change that fits in one commit opens the draft with it. If draft PRs are unavailable, open a normal PR titled `[WIP] ...`.

## 3. Implement

Read the code around the change before writing any. Call the Skill tool with `tdd` where the change has a testable seam. Choose the seams yourself from the acceptance criteria (this overrides `tdd`'s step of confirming them with the user), and list them in the PR body as judgement calls. Format and lint only the files you changed (the hooks do this on commit). Run single test files as you go, and the repo's default test run (what CI runs, with the environment its workflow sets and dummy values for its secrets) once before step 4; never tests that need live services or real credentials. If a test fails, run it on `origin/<default>`: a failure there too is pre-existing, so note it in the PR body and continue.

Then **exercise** the change the way a user would reach it. For a change a user meets in a running app (a page, a flow), call the Skill tool with `acceptance-check` once the change is pushed, giving it the issue, the branch and `origin/<default>` as the base, and put its report in the PR body with its images attached. Fix each **fail** and run it again, up to two more runs. A **could not verify** is fixed the same way when the cause is in the change, and is a stop reason otherwise. **Needs criteria** and **needs a run guide** are user decisions (see "Decisions"). An **unknown** is listed, not chased. Otherwise run the CLI command or call the endpoint, and for a config or docs change, observe its effect (the collected tests, the rendered page). Passing tests are not evidence the feature works. Use dummy credentials only, and run nothing with outward side effects (deploys, writes to shared databases, messages).

Done when every acceptance criterion is met and exercised.

## 4. CI, review, fix

Up to three review rounds:

1. Push and wait for CI. Wait until `gh pr checks <pr>` lists checks (if none appear within five minutes, treat the repo as having no CI), then `gh pr checks <pr> --watch`. On failure, find the run with `gh run list --branch <branch>`, read `gh run view <id> --log-failed`, fix and push; after three failed fixes in one round, stop. If the repo has no CI, run the full suite and `pre-commit run --all-files` locally instead and say so in the PR body.
2. Call the Skill tool with `code-review`, with `origin/<default>` as the fixed point, issue `<id>` as the spec, and the worktree path. Tell it the reviewers are read-only (no checkout, edit or commit in the worktree), and give them the findings already answered in the PR body so they are not raised again. Its reviewers run as subagents, each started with a fresh context window, that did not write the change. Wait for both reports before going on: dispatch them so you block on their results, and never end your turn while one is running.
3. Fix every hard Standards violation and every Spec finding (missing, partial, wrong or unrequested). Fix each judgement-call finding or answer it in the PR body. A finding that needs a user decision (see "Decisions"; for example a deliberate deviation from the issue) is handled as that section says. A finding that a decision already recorded on the issue or PR settles is answered in the PR body by citing that decision. Run another round only if this round's fixes changed behaviour.

Done when CI is green and no hard Standards violation or Spec finding is open, or three rounds are spent.

## 5. Hand over

Rewrite the PR body (call the Skill tool with `pr` if available), keeping the **PR link line** at the top: what changed and why, how you exercised it (keeping the last acceptance check's report and its images as they are), the seams you chose, review findings you answered rather than fixed, and every other judgement call you made without asking. Once everything is pushed, remove the worktree (`--force` is fine then; it only discards ignored files such as `.venv`).

Mark the PR ready (`gh pr ready <pr>`) only if CI is green on the last pushed commit, no hard Standards violation, Spec finding or user decision is open, the last acceptance check (where step 3 ran one) has no **fail** and ended **checked**, and the review ran in subagents. Otherwise leave it as a draft and stop as in "Stopping", with what is open as the reason.

Stop there. The human merges.

## Stopping

When you stop early, or are made to report before finishing:

- **Park** the issue with the reason, so it leaves the agent queue until a human clears it.
- If a draft PR exists, link the issue comment at the top of its body.
- Remove the worktree, and keep the assignment, so the issue shows who stopped and why.

End your final message with the same reason.
