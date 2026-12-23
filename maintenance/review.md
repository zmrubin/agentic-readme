# Review task

A recurring job that merges the inbox and keeps this repository small. Weekly suits most people; monthly is fine if little changes. Only one agent should run it at a time.

## Prompt to schedule

```text
Open the Agentic README at <PATH OR URL>, read AGENTS.md,
then carry out maintenance/review.md.
```

## Steps

1. **Pull** the latest version.
2. **Update from the template** by following [template-updates.md](template-updates.md), unless the owner has turned this off.
3. **Merge the inbox**, oldest entry first:
   - Told by the owner, or observed, and no conflict: merge it into the right file.
   - Inferred: merge it only if other evidence supports it, and mark it as an inference.
   - Conflicts with a main file: leave it in the inbox and ask the owner.
   - [Sensitive](../AGENTS.md#rules), with no sign that the owner approved it: do not merge it. Ask the owner, and remove it if they say no.
   - One-off, duplicate or out of date: drop it.
   - Contains a password, key or token: do not merge it. Tell the owner right away, because deleting the file does not remove it from git history.
4. **Delete** the entries you merged or dropped.
5. **Check staff folders.** Move anything other agents need into the shared files and leave a link. Suggest archiving the folder of anyone no longer active. Leave the rest of their notes to them.
6. **Prune tools** by the rules in [tools/README.md](../tools/README.md#pruning).
7. **Check projects.** Ask about any `active` project whose folder has not changed in two months.
8. **Tidy.** Combine duplicates, fix broken links, and move detail out of `about-me.md` and `working-style.md` if either is over about a page.
9. **Sign.** Update the header of each file you changed. A `reviewed` file stays `reviewed` if you added only what the owner told an agent or approved, or only tidied it. If you added anything observed or inferred, set it to `draft` and list those additions in your report, so the owner can confirm them.
10. **Log** one line in [CHANGELOG.md](../CHANGELOG.md), and trim it if it is over 100 entries.
11. **Commit and push**, then send the owner a short report: what was merged, what was dropped, any template updates, and what needs their decision.

Never delete information from a main file just because it is old. Suggest it to the owner instead.
