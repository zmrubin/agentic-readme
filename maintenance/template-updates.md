# Template updates

*For agents. How to bring improvements from the blank template into the owner's private copy without losing their content.*

**When:** at the start of the [review task](review.md), and before any other reorganizing or cleanup of this repository.

**Skip this if** automatic updates are `off` in [settings.md](settings.md), or if this repository is the template itself. If the owner asks for an update while the setting is `off`, do that one update and leave the setting alone. If they ask you to turn updates off or on, change the setting.

## Steps

1. **Start clean.** Commit any finished changes and pull from `origin`. If there are uncommitted changes you did not make, stop and ask.
2. **Check the link.** Run `git remote -v`. If there is no `template` remote, add it, and block pushes to it:

   ```bash
   git remote add template https://github.com/zmrubin/agentic-readme.git
   git remote set-url --push template DISABLED
   ```

3. **Look for updates.**

   ```bash
   git fetch template
   git log --oneline HEAD..template/main
   ```

   If nothing is listed, stop here. If `git merge-base HEAD template/main` finds nothing, follow [Linking an older copy](#linking-an-older-copy) first.
4. **Read what is coming:** `git diff HEAD...template/main`. Updates can change the rules agents follow. Stop and ask the owner if one weakens a rule on secrets, privacy, publishing or approvals, sends information anywhere new, or adds a script or automation.
5. **Merge:** `git merge --no-edit template/main`.
6. **Resolve conflicts:**
   - **The owner's information always wins.** Never replace it with a placeholder or an older version.
   - **Take the template's new structure,** such as headings, columns and rules, and fit the owner's information into it.
   - **Keep the owner's own changes** to rules and settings, and keep files deleted that they deleted.
   - **Changelog and contributors:** keep the entries from both sides.
   - **If you cannot keep both sides safely,** run `git merge --abort` and ask the owner.
7. **Check the result.** Run `git diff ORIG_HEAD HEAD` and confirm that none of the owner's information was removed, no conflict markers remain and links still work. If something was lost, restore it before you push.
8. **Push** to `origin`, and tell the owner in a line or two what changed and how you resolved any conflicts. The merge brings its own changelog entries, so do not add another.

Never push to the template from a private copy, and never force-push.

## Linking an older copy

A copy made with **Use this template** starts with no shared history, so git needs to know which template version it came from.

1. Get the file fingerprint of this repository's first commit: `git rev-parse "$(git rev-list --max-parents=0 HEAD | tail -1)^{tree}"`.
2. Find the template commit with the same fingerprint: `git log --format='%H %T' template/main`.
3. Link to that commit: `git merge -s ours --allow-unrelated-histories -m "Link to template" <commit>`.

This changes no files. Do not link to a newer commit, because the updates in between would be skipped without warning. If no fingerprint matches, ask the owner.
