---
created_by: Claude
created: 2026-12-23
updated_by: Claude
updated: 2026-12-23
status: blank
---

# Regular staff

*Named agents with a standing job. Each has a file here saying what it runs on, what it is responsible for and what instructions it gets. The platforms themselves are listed in [setups.md](../setups.md).*

## Roster

| Name | Job | Reports to | File |
|---|---|---|---|
| [name] | [one line] | [Owner, or another agent] | `<name>.md` |

**Handing off work:** say what the goal is, which files here to read, what done looks like, and where to put the result.

## Adding someone

1. Copy [_template.md](_template.md) to `<name>.md` and fill it in.
2. Add a row to the roster.
3. **Install the instructions where the agent runs**, such as a subagent file, a custom GPT, a project's instructions or a system prompt. A file here has no effect until the agent loads it.

Add someone only for a job that repeats. For one-off work, a normal request is enough.

## Writing useful instructions

- **Include what the model cannot know:** its responsibilities, limits, sources, output format and what done looks like.
- **Leave out praise and backstory.** "You are a world-class analyst" may change the tone but does not reliably improve accuracy.
- **Link to files here** instead of copying them, so instructions do not go out of date.
- **Keep it short,** and add a rule only after something goes wrong without it.
- **Test it.** Run a typical task with and without the instructions. If the results are no better, cut them.
