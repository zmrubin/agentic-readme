# Tools and connectors

- [connectors.md](connectors.md): MCP servers, connectors and other integrations
- [tools.md](tools.md): apps, CLIs and services
- [retired.md](retired.md): what has been removed, and why

## Usage columns

| Column | Values |
|---|---|
| Frequency | `daily`, `weekly`, `monthly`, `rare`, `unused`, `unknown` |
| Last used | Month, as `YYYY-MM`, or `unknown` |
| Status | `active`, `watch` (may be retired), `keep` (rarely used, but the owner wants it) |

When you use something and its **Last used** month is out of date, update that cell. This needs no changelog line.

## Pruning

The [review task](../maintenance/review.md) does this:

1. Anything `active` and not used for three months becomes `watch`.
2. Anything still unused at the next review is suggested to the owner for retirement.
3. If the owner agrees, its row moves to [retired.md](retired.md). If not, its status becomes `keep`.

Retiring something here only changes the list. Uninstalling or disconnecting it is a separate step for the owner to approve.
