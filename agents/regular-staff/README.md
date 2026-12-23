---
created_by: Claude
created: 2026-12-23
updated_by: Claude
updated: 2026-12-23
status: blank
---

# Regular staff

*Named agents with a standing job. Each has its own folder, holding its profile and the context only its job needs. The platforms themselves are listed in [setups.md](../setups.md).*

## Roster

| Name | Job | Reports to | Folder |
|---|---|---|---|
| [name] | [one line] | [Owner, or another agent] | `<name>/` |

**Handing off work:** say what the goal is, which files here to read, what done looks like, and where to put the result.

## What is in each folder

| Path | What it holds |
|---|---|
| `README.md` | Profile: model, platform, responsibilities, limits and instructions |
| `notes.md` | What the agent has learned about its job, and where its work stands |
| `files/` | Reference material and working files for the job |

## Own folder or shared context?

Each agent decides where to save what it learns. The test is: **would an agent doing a different job need this?**

| What it is | Where it goes | Example |
|---|---|---|
| Only matters to this job | Its own folder, edited directly | "The weekly report goes out before the Monday call" |
| Useful to other agents | Shared context, through the [inbox](../../inbox/README.md) | "The owner has moved to a new time zone" |
| Both | Shared context, with a link from its notes | A preference that changes how this job is done |
| Not sure | Its own folder; the [review task](../../maintenance/review.md) moves it if needed | |

If the two disagree, shared context wins on facts about the owner. The agent's own folder wins on how to do its job.

Agents may read each other's folders but edit only their own `notes.md` and `files/`. **Only the owner approves changes to a profile**, so agents cannot widen their own responsibilities or limits. Routine edits to notes and files need no changelog line.

To tell another agent something, add an inbox entry with `belongs_in` set to that agent's folder.

## Adding someone

1. Copy the [_template/](_template/README.md) folder to `<name>/` and fill in its `README.md`. Leave the rest for the agent to fill in as it works.
2. Add a row to the roster.
3. **Install the instructions where the agent runs**, such as a subagent file, a custom GPT, a project's instructions or a system prompt. A file here has no effect until the agent loads it.

Add someone only for a job that repeats. For one-off work, a normal request is enough.

## Writing useful instructions

- **Include what the model cannot know:** its responsibilities, limits, sources, output format and what done looks like.
- **Leave out praise and backstory.** "You are a world-class analyst" may change the tone but does not reliably improve accuracy.
- **Link to files here** instead of copying them, so instructions do not go out of date.
- **Keep it short,** and add a rule only after something goes wrong without it.
- **Test it.** Run a typical task with and without the instructions. If the results are no better, cut them.
