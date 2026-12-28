# plan-build-review

A Claude Code plugin that runs programming tasks through three separate subagents:

1. **planner** plans the task without changing anything
2. **builder** implements the plan and tests it
3. **reviewer** independently checks the result

## Install

Run these two commands in a terminal, then start a new Claude Code session:

```
claude plugin marketplace add mmnps/plan-build-review
claude plugin install plan-build-review@plan-build-review
```

If `claude` is not installed in the terminal (for example, only the desktop app is), paste the link to this repository into a Claude Code session and ask Claude to install it. Claude can run the same commands with the program at the path in the `CLAUDE_CODE_EXECPATH` environment variable.

## Use

Claude starts the skill by itself for larger or risky changes. To start it explicitly:

```
/plan-build-review:plan-build-review Build a monthly overview
```

Trivial changes (text, color, renaming) run without agents. To skip the agents for any task, say "directly, without agents".

## Update

```
claude plugin marketplace update plan-build-review
claude plugin update plan-build-review@plan-build-review
```

## Uninstall

```
claude plugin uninstall plan-build-review@plan-build-review
```

## Publish a new version

Increase `version` in `.claude-plugin/plugin.json` with every change. Otherwise existing installations do not get the update.
