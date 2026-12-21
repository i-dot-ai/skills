---
name: status-update
description: Report the state of a repo's agent work queue, or the result of a work-queue run, in chat or to a Slack channel. Use when the user asks for a status update, standup, progress report or "what's the agent queue doing", wants it posted to Slack, or when work-queue hands over a run report.
---

# Status update

Builds one update and sends it to one destination. It reads the tracker and GitHub and changes nothing on either.

## Destination

- **Chat** (the default): reply with the update.
- **Slack**, when the user or caller says `slack` (or a calling skill passes a run report and the repo has an updates channel): post to the channel named in `docs/agents/updates.md` on the default branch (`git show origin/<default>:docs/agents/updates.md`). `slack:#channel` posts to that channel instead. Say "slack" with no channel configured or named, and you report in chat and say why.

A Slack post is sent as the person running the session, through the Slack MCP's send-message tool. Being asked to post (or a configured channel, for a run report) is the authorisation; post without asking again. If the Slack MCP is unavailable, report in chat and say so. When posting to a channel the user did not name in this session, read its topic and purpose first, and report in chat instead if they say updates belong elsewhere.

A run report always goes to chat too, so the person who ran the queue sees it.

## 1. Build the update

Read `docs/agents/issue-tracker.md` and `docs/agents/triage-labels.md` from the default branch. The **bold** operations are defined in the tracker file's `## Agent work` section. If they are missing, stop and tell the user to run `/onboard-repo`.

**From a run report** (passed by `work-queue`): use it as given. Group the issues by outcome: merged, ready for review, parked, not taken, skipped as blocked. Give the reason the run stopped.

**Standalone**: gather the queue's state, narrowed to any project or label the user names:

- **Waiting on a human**: issues labelled `needs-info`. For each, the question from its latest comment, in one line.
- **Ready for review**: issues with a **Linked PR** that is open and not a draft.
- **In progress**: issues with a **Linked PR** that is an open draft.
- **Queued**: what **Find ready work** returns.
- **Merged recently**: `gh pr list --state merged --search "merged:>=<date>" --json number,title,url,headRefName`, kept to PRs on a **Branch** of a tracker issue, for the last 7 days or since the date the user gives.

Done when every issue in scope sits in exactly one group, or the run report is grouped.

## 2. Write it

Lead with the section that needs a human (parked questions, PRs to review), then the rest. One line per issue: its reference linked to the tracker, its title, and the PR link where there is one. Omit empty groups, and say so in one line when everything is empty.

For Slack, write Slack `mrkdwn` (`*bold*`, `<url|text>` links), keep it to one message, and put a one-line headline first, such as "Agent queue for insights-pilot: 2 PRs to review, 1 question waiting". If a Slack messaging skill is available, call the Skill tool with it for formatting.

## 3. Send it

Send it to the destination. After a Slack post, reply in chat with the message link.
