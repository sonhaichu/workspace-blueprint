# Workspace blueprint

A blueprint for a personal, local notes workspace that you share with AI agents. An agent uses
it to set up a new workspace, or to review an existing one and align it. It contains no notes.

# Use it

You need an AI agent that can run commands, and `bash`, `git` and `perl`. On Windows, use Git
Bash or WSL.

1. Clone this repo or download [workspace-blueprint.md](workspace-blueprint.md). Keep it outside
   your workspace.
2. Open the agent in your workspace, or in its parent folder if you do not have one yet.
3. Say this, with the real path of the file:

> Read /path/to/workspace-blueprint.md and follow it. Review my workspace first, and show me the
> plan.

The agent unpacks the files to a temporary folder, compares them with your workspace and shows a
plan. It is told to change nothing before you approve, and to back up the workspace first.

The blueprint also has personal rules for `~/.claude/CLAUDE.md`. Leave them out of the plan if you
do not want them.

To update later, pull and do the same again.

# Changes

`workspace-blueprint.md` is generated from another repo. Do not edit it by hand.

# Licence

[MIT](LICENSE)
