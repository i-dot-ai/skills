# Issue tracker: Linear

Issues and specs for this repo live in Linear, team `<TEAM_KEY>` (<TEAM_NAME>)<SCOPE_SENTENCE>. Use the Linear MCP tools for every tracker operation, and `gh` only for pull requests. If the Linear MCP tools are unavailable, stop and tell the user to install the Linear plugin (`/plugin install linear@claude-plugins-official`) and authenticate it.

Issues are referred to by identifier, such as `<TEAM_KEY>-12`.

## Conventions

- **Create an issue**: `save_issue` with `team: "<TEAM_KEY>"`<SCOPE_CREATE>, a title, and a Markdown `description`. Check `list_issues` with a `query` first, so you don't create a duplicate.
- **Read an issue**: `get_issue` with `includeRelations: true`, then `list_comments` for the discussion (`get_issue` leaves comments out).
- **List issues**: `list_issues` with `team: "<TEAM_KEY>"`<SCOPE_LIST>, plus `label` and `state` filters. Results are paginated, so follow `cursor` while `hasNextPage` is true.
- **Make an issue a sub-issue of a parent**: `save_issue` with `parentId: "<parent identifier>"`.
- **Blocking**: Linear's native relations. Pass `blockedBy: ["<identifier>", ...]` to `save_issue`. An issue is unblocked when every `blockedBy` issue has status type `completed` or `canceled`.
- **Comment on an issue**: `save_comment` with `issueId` and `body`.
- **Apply / remove labels**: `save_issue` with `addLabels` / `removeLabels`. Use `labels` only to replace the whole set.
- **Close**: comment the explanation, then `save_issue` with a `state` whose type is `completed` (or `canceled` for won't-do). Run `list_issue_statuses` for `<TEAM_KEY>` to find the names.

## When a skill says "publish to the issue tracker"

Create a Linear issue in `<TEAM_KEY>`.

## When a skill says "fetch the relevant ticket"

Read it as in **Read an issue** above.

## Agent work

Used by `issue-to-pr`, `work-queue` and `status-update`.

- **Open**: status type is not `completed` or `canceled`.
- **Find ready work**: **List issues** labelled `ready-for-agent` that are **Open**, sorted by identifier number with the lowest first.
- **Read for the gate**: `get_issue` with `fields: ["title", "description", "status", "statusType", "labels", "assignee", "gitBranchName", "relations", "url"]`, then `list_comments`. Blockers are the `blockedBy` relations.
- **Assignee check**: Linear allows one assignee. The issue is free if `assignee` is empty, and yours if it is you (`whoami`).
- **Branch**: the issue's `gitBranchName`, such as `andrewcusick/<id>-short-title`, where `<id>` is the identifier in lowercase. A branch belongs to the issue when `<id>-` starts its name or follows a `/`. Find one with `git ls-remote --heads origin | grep -E '(^|/)<id>-'`.
- **Linked PRs**: `gh pr list --state all --limit 200 --json number,url,state,isDraft,headRefName --jq '.[] | select(.headRefName | test("(^|/)<id>-"))'`.
- **PR link line**: put `Fixes <identifier>` (such as `Fixes <TEAM_KEY>-12`) in the PR body. With Linear's GitHub integration this links the PR to the issue and closes the issue on merge.
- **Claim**: `save_issue` with `assignee: "me"`, then read the issue back. If the assignee is someone else, stop: another person got there first. If its status type is still `unstarted` or `backlog`, set the team's first `started` status (from `list_issue_statuses`). Leave it alone if the GitHub integration has already moved it.
- **Park**: **Comment on an issue** with the reason, then `removeLabels: ["ready-for-agent"]` and `addLabels: ["needs-info"]`. Keep the assignee and status, so the board shows who stopped and where.

## Wayfinding operations

Used by `/wayfinder`. The **map** is a parent issue with **child** issues as tickets.

- **Map**: an issue labelled `wayfinder:map`, holding the Notes / Decisions-so-far / Fog body.
- **Child ticket**: a sub-issue of the map (see **Make an issue a sub-issue of a parent**), labelled `wayfinder:<type>` (`research`/`prototype`/`grilling`/`task`). Once claimed, the ticket is assigned to the driving dev.
- **Blocking**: see **Blocking** under Conventions.
- **Frontier query**: `list_issues` with `parentId: "<map>"`, kept to **Open** issues with no assignee and no open `blockedBy`, in map order. The first wins.
- **Claim**: `save_issue` with `assignee: "me"`, the session's first write.
- **Resolve**: comment the answer, close the issue, then append a context pointer (gist + link) to the map's Decisions-so-far.
