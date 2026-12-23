# The Agentic README

A README about a person, written for their AI agents.

Keep who you are, how you work, which tools you use and what you are working on in one place. Any new agent (Claude, ChatGPT, Grok, Muse or another) can read it and get up to speed, and all of them can help keep it current.

**Agents: start with [AGENTS.md](AGENTS.md).** If the files under `context/` still say `status: blank`, follow [First-time setup](#first-time-setup) below.

## What is in here

| Path | What it holds |
|---|---|
| [AGENTS.md](AGENTS.md) | Getting-started note for agents: what to read, where things live, how to save |
| [context/about-me.md](context/about-me.md) | Who the owner is |
| [context/working-style.md](context/working-style.md) | How the owner likes to work, in summary |
| [context/style-notes/](context/style-notes/README.md) | Detailed style notes, one topic per file, added over time |
| [agents/setups.md](agents/setups.md) | The agent platforms and AI subscriptions the owner has, and automations |
| [agents/regular-staff/](agents/regular-staff/README.md) | Named agents with a standing job. Each has a folder for its profile, instructions, notes and files |
| [tools/connectors.md](tools/connectors.md) | MCP servers, connectors and integrations, with how often each is used |
| [tools/tools.md](tools/tools.md) | Apps, CLIs and services, with how often each is used |
| [tools/retired.md](tools/retired.md) | Tools removed from the active lists |
| [projects/INDEX.md](projects/INDEX.md) | Every project, one line each, linking to its folder |
| [inbox/](inbox/README.md) | Updates from agents, waiting to be reviewed |
| [maintenance/review.md](maintenance/review.md) | The recurring task that files the inbox and prunes old entries |
| [maintenance/template-updates.md](maintenance/template-updates.md) | How agents bring in improvements from the blank template |
| [maintenance/settings.md](maintenance/settings.md) | Upkeep choices, such as turning automatic template updates off |
| [CONTRIBUTORS.md](CONTRIBUTORS.md) | Which agents have contributed, when, and what they imported |
| [CHANGELOG.md](CHANGELOG.md) | Short log of who changed what |

## Get your own copy

> **Keep your filled-in copy private.** A GitHub fork of a public repository is always public. To make a private copy, use GitHub's **Use this template** button and choose *Private*, or clone this repository and push it to a new private one. Fork only to improve the blank template.

1. Make a private copy and clone it.
2. Give one agent access to it and say: *"Read README.md and run the first-time setup."*
3. Repeat with each other agent you use. Each one adds what it already knows about you.
4. Connect your agents, as described next.
5. Schedule the [review task](maintenance/review.md).

## Get template updates

Your private copy can pull in improvements to the blank template without losing what you have written. Your agents do this automatically during the [review task](maintenance/review.md) and before any cleanup, and they resolve conflicts in favor of your information. The steps they follow are in [maintenance/template-updates.md](maintenance/template-updates.md).

- **To update now,** tell an agent: *"Pull the latest template."*
- **To turn automatic updates off,** tell an agent: *"Turn off automatic template updates."* The choice is saved in [maintenance/settings.md](maintenance/settings.md).
- **To update by hand,** once an agent has linked your copy to the template, commit your own changes and run:

  ```bash
  git pull --no-rebase --no-edit template main
  git push
  ```

Updates go one way only. To improve the template itself, edit a separate copy of it that holds no personal information.

## Connect an agent

Agents working in other folders will not find this repository by themselves. Paste this into each agent's global or custom instructions, with the real path or URL:

```text
My personal context lives in the Agentic README at <PATH OR URL>.
Read its AGENTS.md at the start of a task that depends on who I am, how I work,
my tools or my projects. When you save something about me to your own memory,
also add it to the inbox/ folder there, as AGENTS.md describes.
```

If an agent cannot open files or repositories, paste in the files it needs. Ask it to write its updates in the [inbox format](inbox/_template.md), then save them to `inbox/` yourself.

## First-time setup

*For agents. Several agents can do this, one after another. The first fills in blank files; later ones add to them.*

1. **Check that the repository is private** or exists only locally. If it is public, or you cannot tell, stop and ask the owner before writing anything personal.
2. **Read** [AGENTS.md](AGENTS.md), [CONTRIBUTORS.md](CONTRIBUTORS.md) and any file that is no longer blank.
3. **Gather what you already know** about the owner from your memory, custom instructions, connected tools and past projects. Use only what you actually have; do not guess. Leave out anything [sensitive](AGENTS.md#rules) unless the owner approves it.
4. **Fill in the files in this order**, asking the owner about important gaps:
   1. `context/about-me.md`
   2. `context/working-style.md`
   3. `agents/setups.md`, including an entry for yourself, and `agents/regular-staff/` if the owner has agents with a standing job
   4. `tools/connectors.md` and `tools/tools.md`
   5. `projects/INDEX.md`, plus a folder for each active project
5. **Respect earlier contributions.** Add what is missing. If you disagree with something already written, do not overwrite it: put the conflict in `inbox/` for the owner to settle.
6. **Show the owner** a short summary of what you wrote, and correct what they flag. Set a file to `status: reviewed` only once they have confirmed it; until then use `status: draft`.
7. **Sign your work.** Update each file's header, add yourself to [CONTRIBUTORS.md](CONTRIBUTORS.md), and add one line to [CHANGELOG.md](CHANGELOG.md). Then commit and push.

Replace each `[placeholder]` as you go, and delete example rows and sections that do not apply. A short, accurate file is better than a complete one.

## License

[MIT](LICENSE)
