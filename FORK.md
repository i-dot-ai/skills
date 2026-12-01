# i-ai fork

i-ai's fork of [mattpocock/skills](https://github.com/mattpocock/skills). It ships Matt's skills plus our own in [`skills/i-ai/`](./skills/i-ai/README.md), for running Linear or GitHub tickets end to end, as one Claude Code plugin, `i-ai-skills`.

## Install

Uninstall the official plugin first, because the two copies' skills share names:

```bash
claude plugin uninstall mattpocock-skills@claude-plugins-official
```

Then, in Claude Code 2.1.275 or later:

```
/plugin install i-ai-skills --marketplace i-dot-ai/skills
```

On older versions, add the marketplace and install from it:

```
/plugin marketplace add i-dot-ai/skills
/plugin install i-ai-skills@i-ai
```

To install from a local clone, pass its path in place of `i-dot-ai/skills`. To edit the skills and see changes straight away, run `scripts/link-skills.sh` from a clone instead of installing the plugin; it symlinks every finished skill into `~/.claude/skills` and `~/.agents/skills`.

The ticket skills use the Linear plugin (`/plugin install linear@claude-plugins-official`) for Linear repos, and the Slack plugin (`/plugin install slack@claude-plugins-official`) for posting updates.

## Getting started in a repo

1. `/onboard-repo` writes the tracker config to `docs/agents/` and opens a PR. Merge it.
2. Label an issue `ready-for-agent`.
3. `/work-queue` runs it through `issue-to-pr` to a ready PR. `/status-update` reports where things stand, in chat or to Slack.

## Changes to upstream

- `skills/i-ai/`: our skills, listed in `plugin.json` and routed to from the end of `ask-matt`.
- `.claude-plugin/`: the marketplace is `i-ai` and the plugin `i-ai-skills`. The version is upstream's with an `-i-ai.<n>` suffix. Bump `<n>` in `plugin.json` on every merge to `main` that changes a skill; installed copies only update when it changes.
- `grilling` asks through the harness's structured question tool when there is one.
- `scripts/link-skills.sh` skips `in-progress/` and removes links to skills no longer installed.

Edit upstream files only when a change cannot live in `skills/i-ai/`, so upstream merges stay small. Changes that would suit everyone, such as the Linear tracker template, are worth offering upstream as PRs.

## Taking upstream changes

```bash
git remote add upstream https://github.com/mattpocock/skills.git  # once
git fetch upstream
git log --oneline main..upstream/main
git checkout -b sync-upstream && git merge upstream/main
```

Resolve conflicts (usually `plugin.json`'s version and skills list: keep our name, add their skills, and take their version with our suffix reset to `-i-ai.1`), then open a PR.
