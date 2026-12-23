# Review task

A recurring job that merges the inbox and keeps this repository small. Weekly suits most people; monthly is fine if little changes. Only one agent should run it at a time.

## Prompt to schedule

```text
Open the Agentic README at <PATH OR URL>, read AGENTS.md,
then carry out maintenance/review.md.
```

## Steps

1. **Pull** the latest version.
2. **Merge the inbox**, oldest entry first:
   - Told by the owner, or observed, and no conflict: merge it into the right file.
   - Inferred: merge it only if other evidence supports it, and mark it as an inference.
   - Conflicts with a main file, or could be sensitive: leave it in the inbox and ask the owner.
   - One-off, duplicate or out of date: drop it.
   - Contains a password, key or token: do not merge it. Tell the owner right away, because deleting the file does not remove it from git history.
3. **Delete** the entries you merged or dropped.
4. **Check staff folders.** Move anything other agents need into the shared files and leave a link. Suggest archiving the folder of anyone no longer active. Leave the rest of their notes to them.
5. **Prune tools** by the rules in [tools/README.md](../tools/README.md#pruning).
6. **Check projects.** Ask about any `active` project whose folder has not changed in two months.
7. **Tidy.** Combine duplicates, fix broken links, and move detail out of `about-me.md` and `working-style.md` if either is over about a page.
8. **Sign.** Update the header of each file you changed. Set changed files to `status: draft` unless the owner has confirmed the change.
9. **Log** one line in [CHANGELOG.md](../CHANGELOG.md), and trim it if it is over 100 entries.
10. **Commit**, then send the owner a short report: what was merged, what was dropped, and what needs their decision.

Never delete information from a main file just because it is old. Suggest it to the owner instead.
