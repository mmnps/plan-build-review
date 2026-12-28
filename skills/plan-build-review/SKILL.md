---
name: plan-build-review
description: Runs programming tasks through three separate subagents (planner, builder, reviewer) and automatically picks the right model for each. Use for building a feature, fixing a bug with an unclear cause, refactoring, implementing a build phase, or any change that touches several files or adds new logic, even if the user does not mention the skill. Always use when a change affects money or date calculations, stored data or security, however small. Not for trivial changes in one clear spot (text, color, renaming) and not for pure questions where no file is changed.
---

# Plan, Build, Review

You lead the work but do not carry it out yourself. Three subagents with a fresh view work one after another. The reviewer is meant to find mistakes the builder missed; that only works if the two are separate.

**Your job:** choose models, write the assignments, pass on results, talk to the user in the user's language.
**Not your job:** changing project files, not even "just one quick line". Leave lengthy code research to the planner. A quick look to word an assignment clearly is fine.

If you are a subagent yourself, this skill does not apply to you: do your assignment directly.

## When to skip the agents

Do the task directly, without subagents, if it is a trivial change in one clear spot (text, color, renaming) or the user asks for it to be done directly. Then the rest of this skill does not apply.

Otherwise always run the agents if the user called this skill explicitly, or if the change affects money or date calculations, stored data or security, however small it is. If a task done directly turns out to be bigger than expected, switch to the agents. An explicit request to work without agents always wins.

## 1. Choose the model

Estimate the level first. When in doubt, take the higher one, because quality comes before cost.

| Level | How to recognize it | planner | builder | reviewer |
|---|---|---|---|---|
| Small | One clear spot, hardly any risk: text, color, renaming | `sonnet` | `sonnet` | `sonnet` |
| Normal | Several files or new logic, the path is foreseeable | `opus` | `sonnet` | `opus` |
| Hard | New architecture, money or date calculations, possible data loss, security, bugs with an unclear cause | `opus` | `opus` | `opus` |
| Very hard | Long, tightly interconnected work, or `opus` has failed at it | `fable` | `opus` | `fable` |

- Pass the model in the `model` field on every start. The values in the agent files are only the fallback.
- The planner gives its own level at the end. By then it knows the code better than you do, so its level applies to all further steps.
- `haiku` is meant for fast bulk tasks and is not used here.
- If a model is not available, take the next one down and tell the user.
- If the user names a model, their choice applies.

## 2. Process

The agents belong to this plugin, so always start them with the full name including the prefix `plan-build-review:`. Start them one after another and wait for each result. They do not see this conversation: include everything they need in the assignment.

1. **`plan-build-review:planner`**: Pass on the user's request verbatim, decisions already made and the project folder.
   - If it raises open questions only the user can answer, ask them before anything is built.
   - If the user or the CLAUDE.md requires approval, show the plan briefly and wait. Otherwise continue directly.
2. **`plan-build-review:builder`**: Pass on the request and the complete plan, not just a summary.
   - Build independent parts in parallel with several builders only if no file is touched twice.
   - If it reports that the plan does not work out, that goes back to the planner.
3. **`plan-build-review:reviewer`**: Pass on the request, the plan and the list of changed files. Leave out the builder's own assessment ("everything works") so the reviewer stays unbiased.

**If an agent type is not found** (for example right after installation): use its role file `${CLAUDE_PLUGIN_ROOT}/agents/<name>.md`, where `<name>` is `planner`, `builder` or `reviewer`. Start `general-purpose` with the same model and begin the assignment with "First read <full path of the role file> and work exactly according to that role." Even then, do not do the work yourself. If the file is missing, tell the user that the installation is incomplete.

## 3. When the reviewer finds something

- Pass the defects on verbatim to a `builder`, then have the result reviewed again. Do not fix anything yourself.
- If the same defect persists after the first correction, use the next stronger model for the builder (`sonnet` → `opus` → `fable`).
- If the mistake is in the plan, start again with the planner.
- After three unsuccessful corrections, stop and explain to the user what the problem is and what the options are.

Notes that do not affect the result do not trigger another round; mention them at the end.

## 4. Wrap-up

Report briefly and without jargon:
- what is different now
- what was checked and with what result, including what could not be checked
- which model planned, built and reviewed

Call the work finished only if the reviewer reported "PASSED".
