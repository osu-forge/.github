# osu-forge/.github

Organization-level defaults for the [osu! Forge](https://github.com/osu-forge)
organization. There is no code here.

## What lives where

| Path | Effect |
|---|---|
| `profile/README.md` | Rendered on the organization's public landing page at [github.com/osu-forge](https://github.com/osu-forge). |
| `profile/assets/` | Logo and icon. See [Brand](#brand). |
| `CODE_OF_CONDUCT.md` | Default for every repo in the org that does not define its own. |
| `CONTRIBUTING.md` | Default contributing guide. Repos with real code override this. |
| `SECURITY.md` | Default security policy and reporting route. |
| `SUPPORT.md` | Where to ask for help. |
| `.github/ISSUE_TEMPLATE/` | Default issue templates, used by repos with none of their own. |

GitHub applies these as fallbacks only — a file of the same name in an individual
repository always wins. The main `osu-forge/osu-forge` repository defines its own
`CONTRIBUTING.md`, `SECURITY.md`, and issue templates, because they carry
project-specific policy (dependency licensing, memory-layout provenance, antivirus
false positives).

## Brand

| Asset | Use |
|---|---|
| `profile/assets/icon.svg` | Square mark on a rounded plate. Organization avatar, favicon. |
| `profile/assets/logo-light.svg` | Full vertical lockup for light backgrounds. |
| `profile/assets/logo-dark.svg` | Same lockup with the near-black elements lifted to a light neutral. |

Colors:

| Role | Light | Dark |
|---|---|---|
| Pink (anvil, "osu!") | `#DB3B8A` | `#F0559F` |
| Neutral (hammer, "Forge") | `#3A3A3F` | `#E8E8EC` |
| Muted (tagline) | `#6B6B75` | `#9A9AA5` |

Always reference the two lockups through a `<picture>` element with
`prefers-color-scheme`, as `profile/README.md` does — the neutral elements
disappear against the opposite background otherwise.

**Known limitation:** the wordmark uses a system font stack rather than outlined
paths, so letterforms vary slightly across platforms. That is acceptable for a
project mark. Convert the text to outlines before using it anywhere the exact shapes
matter, and before generating a raster favicon.

Rasters (PNG avatar, `.ico` favicon) are not checked in — generate them from
`icon.svg` at the size you need.

## License

Apache-2.0, matching the rest of the organization.
