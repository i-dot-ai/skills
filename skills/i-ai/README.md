# i-ai

Skills added by the i-ai fork for running tracker tickets end to end. Not part of upstream. They read the per-repo config that `/onboard-repo` writes to `docs/agents/`, and work with a Linear or GitHub Issues tracker.

## User-invoked

- **[onboard-repo](./onboard-repo/SKILL.md)**: Set a repo up for these skills (Linear or GitHub tracker, triage labels, an optional Slack updates channel, a run recipe for web apps) and open one PR.
- **[work-queue](./work-queue/SKILL.md)**: Work through a repo's ready-for-agent issues one after another via issue-to-pr, optionally merging each ready PR, then post a status update.

## Model-invoked

- **[acceptance-check](./acceptance-check/SKILL.md)**: Check a change in the running app the way a user would reach it, against the ticket's frozen acceptance criteria, with a fresh verifier and screenshot evidence. Reports only.
- **[issue-to-pr](./issue-to-pr/SKILL.md)**: Take one ready-for-agent issue to a reviewed, CI-green pull request, asking the user only for decisions no agent can settle (`autonomous` parks them on the issue as `needs-info` instead, and a re-run resumes).
- **[status-update](./status-update/SKILL.md)**: Report the agent queue's state, or a work-queue run, in chat or to a Slack channel.
