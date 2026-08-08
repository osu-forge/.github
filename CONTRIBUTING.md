# Contributing to osu! Forge

Organization-wide defaults. **Repositories with code define their own
`CONTRIBUTING.md`, and it takes precedence** — start there, since it carries the
project-specific policy that actually gets enforced by CI.

## Two policies that apply everywhere

### Dependency licenses

Everything in this organization ships under **Apache-2.0**.

| Verdict | Licenses |
|---|---|
| **Allowed** | MIT, Apache-2.0, BSD-2/3-Clause, ISC, MPL-2.0, Unlicense, Zlib |
| **Rejected** | GPL-*, LGPL-*, AGPL-* — any version, any variant |
| **Rejected** | No license file. Absent a license, default copyright reserves **all** rights — "unlicensed" is the most restrictive state, not the least. This catches people out regularly. |

This is a CI gate, not a preference. A permissively licensed tool is one anyone can
fork, embed, or build on without a licence surprise, and that is worth protecting.

### Provenance

Where a project describes another program's internals — memory offsets, file
formats, protocol shapes — those descriptions are treated as **facts about a
binary**, kept in data tables separate from logic, and commented as assertions about
the binary rather than as citations of another project's source.

Never copy source code, comments, struct definitions, naming schemes, or **output
schemas** from another tool. A schema is expression; there is no factual-necessity
argument for reproducing one.

> **If you use an AI assistant:** models trained on existing tooling in this space
> reproduce that tooling's field names and schemas by default, because that is the
> most probable completion. This is the most realistic way a licensing violation
> reaches a repository. Design naming and schemas deliberately, and say so in your
> PR.

## Reporting numbers

Our tools make claims users act on. Anything that produces such a number must carry
its sample size and a confidence interval, and must be suppressed rather than hedged
when the sample is too small.

Equally: when a detector *structurally cannot* detect something, it must say so. A
check that finds nothing because it is incapable of finding anything reports
"detector sensitivity ≈ 0", never "nothing found." The second is a clean bill of
health that was not earned.

## Pull requests

- One logical change per PR
- Tests against known ground truth, not just smoke tests on real data
- Update the repository's `CHANGELOG.md`
- Never commit personal osu! data — `.osr`, `.osu`, `.db`, or `osu!.<user>.cfg`

## Code of Conduct

Participation is governed by our [Code of Conduct](CODE_OF_CONDUCT.md).
