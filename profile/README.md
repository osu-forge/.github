<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/osu-forge/.github/main/profile/assets/logo-dark.svg">
  <img alt="osu! Forge — Open-Source Enhancements for osu!" src="https://raw.githubusercontent.com/osu-forge/.github/main/profile/assets/logo-light.svg" width="380">
</picture>

**Open-source tooling for osu! — analysis, tuning, and extensions.**

</div>

---

## What we build

osu! tells you your average hit error on the results screen. It does not tell you
whether that error is an **offset** problem or a **consistency** problem — and those
have completely different fixes. It does not mention that two of your keybinds
collide, or that your frame limiter setting has been silently inert for months.

osu! Forge builds tools that accumulate evidence across your own replays, config,
and hardware, and turn it into recommendations you can act on — with the sample size
and confidence interval attached to every one of them.

## Repositories

| Repository | What it is |
|---|---|
| **[osu-forge](https://github.com/osu-forge/osu-forge)** | The platform. Replay and offset analysis, keyboard and aim analysis, config linting, difficulty/pp calculation, a read-only memory engine, and a three-tier extension model. |

More to come. Extensions are welcome — see the extension docs in the main repo.

## How we work

**We recommend; we never modify.** Our tools do not write `osu!.cfg`, do not touch
`osu!.db`, and do not edit your replays. Changes are printed as a diff and you apply
them yourself in-game. The capability to write simply does not exist in the codebase.

**We read; we never inject.** Where a tool reads osu!'s memory, it opens the process
with `PROCESS_VM_READ | PROCESS_QUERY_INFORMATION` and nothing else — no
`PROCESS_VM_WRITE`, no `SeDebugPrivilege`, no elevation. Input synthesis and hooking
APIs are absent from our repositories, and CI greps for them on every commit.

**We report numbers honestly.** Every statistic carries its sample size and a
confidence interval. Results below a minimum sample size are visibly marked
unreliable and excluded from recommendations. When there isn't enough data, our
tools say exactly that instead of hedging — and when a detector *structurally
cannot* detect something, it says that too, rather than reporting a clean bill of
health it did not earn.

**We are permissively licensed.** Everything is Apache-2.0. Copyleft dependencies
are rejected by CI, so anyone can fork, embed, or build on our work without a
licence surprise.

## Is this allowed?

Nothing in osu!'s [rules](https://osu.ppy.sh/wiki/en/Rules) or
[terms](https://osu.ppy.sh/wiki/en/Legal/Terms) prohibits reading game data for
display. The rules prohibit third-party utilities that confer a **gameplay
advantage** — the test is advantage, not access. Our tools tell you what already
happened; they do not play for you.

That said: there is **no whitelist of approved tools and no approval process.** This
is tolerated-but-unsanctioned territory, like every other tool in this space. We keep
the read-only guarantees above precisely so the line stays unambiguous.

## Contributing

Issues, pull requests, and extensions are all welcome. Start with the
[main repository](https://github.com/osu-forge/osu-forge) and its `CONTRIBUTING.md`.

<div align="center">
<sub>

osu! is a trademark of ppy Pty Ltd. osu! Forge is an independent community project,
not affiliated with, endorsed by, or supported by ppy Pty Ltd.

</sub>
</div>
