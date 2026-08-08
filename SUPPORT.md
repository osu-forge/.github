# Support

## Where to go

| You want to | Go here |
|---|---|
| Ask a question, propose a feature, discuss an extension | [Discussions](https://github.com/osu-forge/osu-forge/discussions) |
| Report something broken | [Issues](https://github.com/osu-forge/osu-forge/issues) |
| Report a security problem | [Private advisory](https://github.com/osu-forge/osu-forge/security/advisories/new) — not a public issue |

## Before you file

**Antivirus flagged a release.** Expected — any tool that reads another process's
memory trips heuristic detection, and this affects every tool in the category.
First verify the SHA-256 against the release page. If it matches, use the
**antivirus false positive** issue template; it includes the vendor submission
steps, and a cleared detection sticks across future signed releases. If it does
**not** match, do not run the file and report it privately as a security issue.

**Something broke after an osu! update.** Use the **engine broken** template and
include your osu! build number — it is in the bottom-right corner of the main menu,
e.g. `b20260711.1`. That single field is the most useful thing in the report.

**A number looks wrong.** Please say what you believe the correct value is and how
you know — the results screen, another tool, a manual calculation. A statistic that
is confidently wrong is worse than one that is missing, so these get priority.

## What not to attach

Do not attach `.osr` replays or your `osu!.<user>.cfg`. The config contains an
encrypted credential blob, and replays identify you. If a specific file is needed we
will ask, and tell you what to strip first.

## Response times

These are volunteer-maintained projects. There is no SLA. Issues with a clear
reproduction and the requested version information get looked at first, simply
because they can be.
