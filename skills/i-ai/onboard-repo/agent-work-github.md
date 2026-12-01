## Agent work

Used by `issue-to-pr`, `work-queue` and `status-update`. Issues are referred to as `#12`.

- **Open**: the issue's `state` is `OPEN`.
- **Find ready work**: `gh issue list --state open --label ready-for-agent --limit 200 --json number,title --jq 'sort_by(.number)'`.
- **Read for the gate**: `gh issue view <n> --json state,title,body,labels,assignees,blockedBy,comments,url`. Blockers are the `blockedBy` nodes plus any "Blocked by #m" line in the body.
- **Assignee check**: the issue is free if `assignees` is empty, and yours if you (`gh api user --jq .login`) are the only assignee. Sessions share one GitHub account, so an issue assigned to you that you are not resuming may belong to another session: stop and ask.
- **Branch**: `issue-<n>-<slug>`, with a short slug from the title. A branch belongs to the issue when its name starts with `issue-<n>-`. Find one with `git ls-remote --heads origin 'issue-<n>-*'`.
- **Linked PRs**: `gh pr list --state all --limit 200 --json number,url,state,isDraft,headRefName --jq '.[] | select(.headRefName | startswith("issue-<n>-"))'`.
- **PR link line**: put `Closes #<n>` in the PR body.
- **Claim**: `gh issue edit <n> --add-assignee @me`, then re-read the assignees. If someone else is also assigned, unassign yourself and stop.
- **Park**: `gh issue comment <n> --body "<reason>"`, then `gh issue edit <n> --remove-label ready-for-agent --add-label needs-info`. Keep the assignment, so the issue shows who stopped and why.
