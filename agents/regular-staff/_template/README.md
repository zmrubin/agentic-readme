---
created_by: <agent>
created: <YYYY-MM-DD>
updated_by: <agent>
updated: <YYYY-MM-DD>
status: draft
name: <name>
duty: <active, paused or retired>
platform: <Claude Code, ChatGPT, Grok or other>
model: <model name, or platform default>
runs_on: <this computer, a server, or the provider's cloud>
billed_to: <provider and plan from agents/setups.md, or API account name, never a key>
schedule: <on request, or when it runs>
reports_to: <owner, or another agent>
---

# [Name]

**Job:** [one sentence]

**Job context:** [notes](notes.md) · [files](files/README.md)

**Why this model:** [reason, so it can be reconsidered when newer models arrive]

## Responsibilities

- [what it owns]

## Limits

- **Decides alone:** [decisions]
- **Passes up:** [decisions, and to whom]
- **Never does:** [actions]

## Instructions

*The text to load where this agent runs. Edit it here first, then update the installed copy.*

**Installed at:** [path or setting]

```text
Your job: <responsibility>.
Before starting, read AGENTS.md in the Agentic README at <PATH OR URL>, then
your own folder there: agents/regular-staff/<name>/.
Save what only your job needs in that folder. Save what other agents would need
to inbox/.
Produce: <output, format and where to put it>.
Done means: <checks>.
Stop and ask when: <situations>.
```
