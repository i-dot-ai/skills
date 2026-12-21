---
name: onboard-repo
description: Set a repo up for the i-ai agent skills (Linear or GitHub tracker, triage labels, an optional Slack updates channel, a run recipe for web apps) and open one PR.
disable-model-invocation: true
---

# Onboard a repo

Sets one repo up for `issue-to-pr`, `acceptance-check`, `work-queue`, `status-update` and the upstream engineering skills, then opens a single PR. Changes made outside the diff (tracker labels) are made directly and listed in the PR body. Never merge.

This skill runs the process of `setup-matt-pocock-skills`, with i-ai defaults and the Linear template it lacks. That skill's folder is `../../engineering/setup-matt-pocock-skills/` from this skill's folder when installed as a plugin, and `setup-matt-pocock-skills/` beside this skill's folder when symlinked by `scripts/link-skills.sh`. Read its `SKILL.md` now; the steps below say which of its parts to use.

## 1. Explore

Read before changing anything:

- Everything that skill's "1. Explore" lists.
- The default branch and `git worktree list` (another session may own the main checkout).
- Whether `worktrees/` is in `.gitignore`.
- The Linear MCP: `whoami`, then `get_user` with `me` for the teams the user belongs to. If the tools are missing, note it; a Linear tracker then needs the Linear plugin installed (`/plugin install linear@claude-plugins-official`) before step 4.
- The Slack MCP: whether its tools are available.
- If the repo has a web app: how it starts (README, compose files, scripts), what loads synthetic data, and anything those touch whatever copy they run for (a fixed container, port or database).

## 2. Ask

One question at a time, recommended answer first, each skipped when exploration settled it:

1. **Tracker.** Recommend **Linear** when the user belongs to a team that tracks this repo's work, and **GitHub** Issues otherwise.
2. **Linear team** (Linear only): pick from the user's teams. If none fits, the user creates one in the Linear app (Settings, Teams) and you list teams again.
3. **Narrowing** (Linear only): ask only if the team's work spans several repos. Then choose a Linear project or a label that marks this repo's issues.
4. **Updates channel**: an optional Slack channel for `status-update` and `work-queue` summaries. Recommend none unless the user names one. Resolve a name with the Slack MCP's channel search, and show the channel's topic so the user can confirm it fits.

Triage labels are the five defaults and domain docs are single-context; write both without asking.

Then show the drafts that skill's "3. Confirm and edit" lists, plus `docs/agents/updates.md` and `docs/agents/run.md`, and wait for the user's go-ahead.

## 3. Work in a worktree

`git fetch origin`, then create `<repo>/worktrees/onboard-agent-skills` on a new branch `onboard-agent-skills` from `origin/<default>`. Add `worktrees/` to `.gitignore` if missing; `issue-to-pr` puts its worktrees there.

## 4. Write

Follow that skill's "4. Write", with these files in place of its seed choices:

- **`docs/agents/issue-tracker.md`**:
  - **Linear**: this skill's [issue-tracker-linear.md](./issue-tracker-linear.md). Replace `<TEAM_KEY>` and `<TEAM_NAME>`. With no narrowing, delete `<SCOPE_SENTENCE>`, `<SCOPE_CREATE>` and `<SCOPE_LIST>`. With a project, they become `` in project `<project>` ``, `` and `project: "<project>"` `` and `` and `project: "<project>"` ``; with a label, `` with issues labelled `<label>` ``, `` and `labels: ["<label>"]` `` and `` and `label: "<label>"` ``. Leave `<id>` and `<identifier>`: the skills fill those per issue.
  - **GitHub**: that skill's `issue-tracker-github.md`, with "PRs as a request surface" left at **no**, then this skill's [agent-work-github.md](./agent-work-github.md) appended after its "When a skill says" sections.
- **`docs/agents/triage-labels.md`** and **`docs/agents/domain.md`**: that skill's seeds, defaults and single-context.
- **`docs/agents/updates.md`**: this skill's [updates.md](./updates.md), with `<CHANNEL>` replaced by `#<channel>` or `none`.
- **`docs/agents/run.md`** (web apps only): this skill's [run.md](./run.md). `<START>`: the commands from a clean checkout and the URL. `<SECOND_COPY>`: what to change (ports, project and container names) to run another copy beside it. `<DATA>`: the command that loads synthetic data into a given copy. `<TRAPS>`: what exploration found touching fixed resources, and what to use instead, or `None`.

Add these sub-blocks to the end of the `## Agent skills` block (the second for web apps only):

```markdown
### Updates

[Slack channel `#<channel>` for agent queue updates | No updates channel; updates are reported in chat]. See `docs/agents/updates.md`.

### Run recipe

How to start the app, a second copy beside it, and its test data. See `docs/agents/run.md`.
```

Done when every placeholder is gone (`grep -n '<[A-Z_]*>' docs/agents/*.md` prints nothing) and the block names each file written.

## 5. Labels

Create each of the five triage labels the tracker lacks:

- **Linear**: check with `list_issue_labels` and `name`, with no team. A workspace label with that name covers every team, so use it. Otherwise create it with `save_issue_label` and no team, so other teams share it. If the workspace refuses, create it on the chosen team instead and say so in the PR body.
- **GitHub**: `gh label create <name> --force`.

## 6. PR

Commit, push, and open the PR (call the Skill tool with `pr` if available). The body lists the files written, the labels created and where (workspace or team), and that Linear's GitHub integration must have access to this repo for PRs to link to issues. Remove the worktree once pushed.

Tell the user the repo is ready once the PR merges: mark an issue `ready-for-agent` and run `/work-queue`, or ask for a status update.
