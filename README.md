# renovate-config

Shared [Renovate](https://docs.renovatebot.com/) config for my repos, hosted as a
[preset](https://docs.renovatebot.com/config-presets/).

## Usage

```json
{
  "$schema": "https://docs.renovatebot.com/renovate-schema.json",
  "extends": ["github>hugoh/renovate-config"]
}
```

Repos with their own additional rules (version pins, extra managers, etc.) list
`github>hugoh/renovate-config` first in their `extends` array and add their own
`packageRules` afterward.

## How it all fits together

Every repo extends one of three hubs, and all three sit on
[`presets/base`][base]:

```mermaid
flowchart TD
  hkc["hugoh/hk-config//presets/hk-pins<br/>(how to read the hk pins)"] --> base
  base["presets/base<br/>timezone · soak · monthly window · vuln alerts"]
  base --> default["default.json<br/>github>hugoh/renovate-config"]
  base --> go["go-tools: go-renovaterc.json"]
  default --> plain["most repos"]
  default --> spoon["spoon-tools: default.json<br/>lua ceiling · hs-mock pin"]
  spoon --> spoons["*.spoon, hs-mock"]
  go --> gotools["go-tools (own .renovaterc.json)"]
  go --> gorepos["Go repos (Copier-generated .renovaterc.json)"]
```

- **`github>hugoh/renovate-config`** ([`default.json`][default],
  [repos that use it][default-users]): every repo that isn't a spoon or a Go
  project, plus `spoon-tools` itself. Releasing repos add
  `presets/action-repo` (`gh-workflows`) or `presets/action-file` (`cog-bump`,
  `digest-action`, `rerun-transient-failures`, `checkly-config`); `spoon-tools`
  types only the bumps in its published `spoon-release.yml` as `fix`.
- **`github>hugoh/spoon-tools`** ([`default.json`][spoon],
  [repos that use it][spoon-users]): the Hammerspoon spoons and `hs-mock`. It is
  `default.json` plus a `lua` ceiling and a regex manager for the
  `HS_MOCK_VERSION` pin in `mise.toml`.
- **`github>hugoh/go-tools:go-renovaterc`** ([`go-renovaterc.json`][go],
  [repos that use it][go-users]): the Go repos. It does **not**
  extend `default.json`: it has its own groups (`GitHub Actions`,
  `Go dependencies`) and runs everything on the weekly window except majors.
  The Go repos' `.renovaterc.json` is itself a Copier output that adds
  [`presets/binary`][go-binary] or [`presets/library`][go-library] and
  [`presets/copier-owned-files`][go-copier].

### Who moves which pin

| Pin | Moved by |
|---|---|
| Ordinary dependencies, actions, `mise.toml` tools | Renovate, per the hub's groups |
| `jdx/hk` and `hugoh/hk-config` in `*.pkl` / `mise.toml` | Renovate, through [hk-config's custom managers][hk-config] (the built-in `mise` manager is off for `hk`) |
| A Go repo's `mise.toml`, `hk.pkl`, `ci.yml` / `semantic-pr.yml` workflow pins | Copier only: `copier-owned-files` and `go-renovaterc` switch Renovate off for them, and the go-tools template update PR brings the new pins |
| The same pins in go-tools' `template/` | Renovate in go-tools (`template dev tools`, typed `fix` so a release fans them out) |
| A Go repo's toolchain (`.config/mise/conf.d/go.toml`) | Renovate (seeded once by Copier, then never re-rendered) |
| Spoon versions in chezmoi's `hammerspoon.yaml` | [chezmoi's own regex manager][chezmoi] |

### When things land

| Window | What |
|---|---|
| Any time | Vulnerability fixes (6-hour soak), Go patch toolchain bumps in binary repos (1 day) |
| Wednesday before 5am | `renovate CLI`, `first-party updates` |
| Weekly (Thu 5pm–Sat 5am) | `dependency updates`, `hk`; in the Go hub, everything but majors, including the go-tools template update |
| First and third Friday before 5am | Private repos (`presets/private`): everything but majors, in one PR, instead of the two windows above |
| First Wednesday 5pm–Thursday 5pm of the month | Majors (tooling ones automerge once CI is green: GitHub Actions, mise, Copier, pre-commit, the hk pins), lock file maintenance; go-tools' `dev tools` / `template dev tools` |
| Repo-specific | chezmoi takes my spoons at any time, with no soak; go-tools keeps `golangci-lint` weekly |

Soaks: 7 days for third parties (`presets/base`), 1 day for `hugoh/**`
and `@hugoha/**` on npm (`presets/first-party-soak`), and 7 days for hk-config so it can't mature before
the hk it needs.

### How Renovate resolves a group

Checked against Renovate 44's `workers/repository/updates/generate.js`. These
rules explain most of the rule-order constraints below:

- **Schedule**: the branch takes the config of the update whose `depName` sorts
  first, so a group whose members have different schedules runs on an
  arbitrary one. Every group here has a single schedule; a consumer override
  that only matches some members of a group (a daily `hugoh/**` rule, a
  catch-all `groupName`) breaks that.
- **Soak**: each update matures on its own. A group branch drops the members
  still inside their `minimumReleaseAge` and picks them up on a later run, which
  is why hk and hk-config share the 7-day soak.
- **Commit type**: the highest-priority type among the members wins (`fix` over
  `chore`), so one `fix` member makes the whole group cut a release.
- **Automerge**: only when every member allows it.

[base]: presets/base.json
[default]: default.json
[default-users]: https://github.com/search?q=org%3Ahugoh+%22github%3Ehugoh%2Frenovate-config%22+path%3A%2F%28%5E%7C%5C%2F%29%5C.%3Frenovate%28rc%29%3F%5C.json%24%2F&type=code
[spoon]: https://github.com/hugoh/spoon-tools/blob/main/default.json
[spoon-users]: https://github.com/search?q=org%3Ahugoh+%22github%3Ehugoh%2Fspoon-tools%22&type=code
[go]: https://github.com/hugoh/go-tools/blob/main/go-renovaterc.json
[go-users]: https://github.com/search?q=org%3Ahugoh+%22github%3Ehugoh%2Fgo-tools%3Ago-renovaterc%22&type=code
[go-binary]: https://github.com/hugoh/go-tools/blob/main/presets/binary.json
[go-library]: https://github.com/hugoh/go-tools/blob/main/presets/library.json
[go-copier]: https://github.com/hugoh/go-tools/blob/main/presets/copier-owned-files.json
[hk-config]: https://github.com/hugoh/hk-config/blob/main/presets/hk-pins.json
[chezmoi]: https://github.com/hugoh/config/blob/chezmoi/.renovaterc.json

## What the base config does

`default.json` is the fleet policy. In the order Renovate applies it:

1. **Extends** Renovate's `config:best-practices` and the presets under
   `presets/`, chiefly `presets/base` (shared with go-tools' `go-renovaterc`):
   the timezone, the first-week monthly window, vulnerability alerts,
   automerge and `hugoh/hk-config//presets/hk-pins` (how to *read* the hk pins,
   see below).
2. **Soak and schedule**: a 7-day `minimumReleaseAge` for third parties and 1
   day for `hugoh/**` and `@hugoha/**` (both from `presets/base`), and the monthly window
   (`presets/monthly`) for everything not overridden below (major
   updates).
3. **Groups**: every minor, patch, pin and digest update in one PR
   (`dependency updates`), on the weekly window. Majors are never grouped.
   Minors and patches used to be two groups because they ran on different
   schedules; with one window the split had no reason left. The cost: a red
   update turns the whole weekly PR red, patches and digests included, until
   it is fixed.
4. **First-party**: minor, patch, pin and digest updates of `hugoh/**`
   and `@hugoha/**` (npm) get
   their own group (`first-party updates`, Wednesday before 5am: a release of
   `gh-workflows` every couple of days matures during the week after a 1-day soak,
   and a wide window opened one PR per release per repo) so a consumer can give
   them a different schedule. That holds for the repos that own the reusable
   workflows too: to spread a release of one sooner, tick its update in the
   dependency dashboard. The exception is the `hugoh/hk-config` pin (`hk`,
   with `jdx/hk`, see "The hk pins").
5. **`hk`** and **`renovate CLI`**: below the generic groups so they win over
   them: `jdx/hk` and `hugoh/hk-config` in one PR, and the renovate CLI on
   `presets/weekly-debounced` (see below).

A consuming repo's own `packageRules` come after all of this, so they can
override any of it.

### `presets/action-repo` and `presets/action-file`

Repos that release from conventional commits need dependency bumps typed
`fix` (not `chore`) so `cog bump --auto` cuts a release. Extend one of:

- `github>hugoh/renovate-config//presets/action-repo` — **every**
  github-actions bump is `fix`. For repos whose CI content *is* the
  released artifact (reusable-workflow repos: `gh-workflows`).
- `github>hugoh/renovate-config//presets/action-file` — only a bump to
  the published `action.yml` is `fix`. For composite-action repos
  (`cog-bump`, `digest-action`, `rerun-transient-failures`,
  `checkly-config`).

### Who automerges (`presets/automerge`)

Much of what Renovate bumps here is tooling that never ships: GitHub Actions,
mise tools (linters, `pinact`, `node` for the build, ...), Copier updates, the
hk pins and the biome `$schema`. CI is the judge for those, so they automerge
at **every** update type, majors included. Everything else (Go modules,
crates, npm and PyPI dependencies, CDN links) keeps what `:automergeMinor`
(`presets/base`) already merges: minors, patches, pins and lock file
maintenance; its **majors** wait for me. Digests (`:automergeDigest`)
and everything else that sets `automerge` itself are
unchanged.

Tooling majors take the monthly window (Wednesday before the weekly window),
which ends where the weekly window opens: a merged major invalidates the minors
and patches of the old line, so the weekly group is built on the new baseline.
The schedule is inlined in the rules (the monthly preset also holds
`lockFileMaintenance`, which a package rule cannot); the check script keeps the
copies in sync. With automerge there is no pile to triage, and repos drift
less. The soak stays at 7 days (longer buys little: compromises and bad
releases surface within days, and CI is the real gate). The renovate CLI keeps
its own window; biome is on the monthly window too. The Go hub's catch-all
major rule skips these managers so they keep that window. Majors of shipped
code share it, but I merge them by hand, so merge them before Thursday 5pm for
the weekly group to benefit.

The preset sets no groups, so it can sit in `presets/base` (before the hubs'
own rules) without being overridden.

A group only automerges when every member does. Majors are the only updates
that differ between tooling and shipped code, and they are ungrouped, so no
group mixes the two kinds; the `package-rules` step fails if one starts to.

Things to know:

- The hk pins and the biome `$schema` are read by custom managers, so the
  preset matches them by package name. Without that, a biome major would
  merge itself in `mise.toml` and wait for me in `biome.json`.
- `hk` and `hk-config` majors are not grouped (the `hk` rule is minor and
  patch only). If an hk-config major needs a newer hk, its PR fails CI until
  the hk major has merged, then Renovate rebases it and it merges.
- A repo whose tools are the product, not what builds it (chezmoi's global
  mise files), should turn tooling majors off for those files in its own
  rules.
- Branch protection needs a required check (an aggregate "ci" job), or
  platform automerge merges before CI has run.

### `presets/weekly`

A `schedule` for Thursday 5pm to Saturday 5am: updates land at the start of
the window, which closes by Saturday morning, leaving Friday to fix anything
that breaks. The base config
uses it for the weekly `dependency updates` group. Extend it at the
top level or inside a `packageRules` entry:

```json
"extends": ["github>hugoh/renovate-config//presets/weekly"]
```

### `presets/private`

For private repos, which pay for each CI run and cannot require up-to-date
branches on the Free plan. Renovate rebases only on conflict, instead of
whenever the base branch moves, so a PR can merge without being retested against
the newest base.

Minor, patch, pin and digest updates of everything, `hk`, `renovate CLI` and
`hugoh/**` included, share one `dependency updates` PR, before 5am on the first
and third Friday of the month. The cost: one red update holds back all the
others until it is fixed. Majors, lock file maintenance, vulnerability fixes and
the soaks stay as the hub sets them.

A repo rule can still set its own `groupName`, and keeps this schedule. One that
sets a schedule needs its own `groupName` too, or the group gets mixed
schedules.

Extend it after the hub, whose groups it replaces:

```json
"extends": [
  "github>hugoh/renovate-config",
  "github>hugoh/renovate-config//presets/private"
]
```

### The Go cluster

`go-tools/go-renovaterc.json` intentionally does **not** extend this
preset wholesale: it keeps its own groups for the Go cluster. It does extend
`presets/base`, so the shared policy is identical across both clusters. `spoon-tools/default.json`
extends this preset directly and layers a `lua` version ceiling on top.

### `presets/monthly`

Replaces `schedule:monthly` and `:maintainLockFilesMonthly`: updates and lock
file maintenance run from Wednesday 5pm to Thursday 5pm in the first week of the
month, instead of 00:00–03:59 on the 1st. Lock file maintenance also sets
`minimumReleaseAge` to `null`: it has no release timestamp, so with a soak its
PR would stay pending and never merge. The window ends where the weekly one
opens, so majors and lock files land before the weekly group (which
is then built on the new baseline) and the two loads don't compete for
`prHourlyLimit`. Wednesday counts on days 1–7 and Thursday on days 2–8, so each
month has exactly one window. The base config uses it, so every hub's major
updates and lock file maintenance share it; go-tools' `go-renovaterc` uses it
for its own majors and monthly dev tool groups.

### `presets/weekly-debounced`

Wednesday before 5am: one short window a week, for the renovate CLI, which ships
daily, and for `first-party updates` (`gh-workflows` ships every couple of
days); either would otherwise open one PR per release inside the 36-hour
weekly window. It sits on Wednesday so it overlaps neither the weekly window
nor the monthly one.

### The always-on fragments

Small presets the config always extends:

- `node-lts` makes the mise manager treat `node` versions with Node's
  versioning, so only LTS-style bumps are proposed.
- `jsdelivr-npm` is a regex manager for `cdn.jsdelivr.net/npm/<pkg>@<ver>/`
  links in `.html`/`.j2`/`.njk` files (the built-in html manager only reads
  cdnjs). It can't refresh SRI hashes, so those links must not carry
  `integrity`.
- `vulnerability-alerts` labels security PRs, automerges them at any time and
  only waits 6 hours.

`npm-renovate-debounce` puts the mise-managed `npm:renovate` pin in its own
`renovate CLI` group on `presets/weekly-debounced`. It is for go-tools, which
doesn't extend `default.json`; `default.json` has the same rule inline, below
the generic groups (see "Rule order matters").

### `presets/base`

Policy every hub shares, so it is defined once: the timezone the schedule
presets are evaluated in (`America/Chicago`), the 7-day third-party
`minimumReleaseAge` and the 1-day one for `hugoh/**` and `@hugoha/**`
(`presets/first-party-soak`), `presets/monthly`,
`presets/vulnerability-alerts` plus OSV alerts, `presets/automerge`,
Renovate's `:automergeLinters`, `:automergeMinor` (keep it: it is what merges
`pin` and lock file maintenance updates, not just minor and patch) and
`:automergeDigest`, and `hugoh/hk-config//presets/hk-pins` (how to read the hk
pins). `default.json` and
go-tools' `go-renovaterc.json` extend it and add their own ecosystem rules and
groups on top.

### `presets/first-party-soak`

A 1-day `minimumReleaseAge` for my own packages (actions, reusable workflows,
spoons, go-tools). `presets/base` already applies it to `hugoh/**`
and `@hugoha/**`. A preset
cannot carry `match*` options, so it is extended from a `packageRule` that
matches the first-party packages:

```json
{
  "matchPackageNames": ["hugoh/**", "@hugoha/**"],
  "extends": ["github>hugoh/renovate-config//presets/first-party-soak"]
}
```

go-tools releases several times a day, so the 7-day third-party soak kept
restarting and its copier updates never matured; this is the fix.

### Rule order matters

Renovate applies `packageRules` top to bottom and the last matching rule wins
for each field. A hub's own rules come after everything pulled in through
`extends`, and the generic `dependency updates` group would override the
`groupName` of any group rule above them. That is why a dependency-specific
group must come after them.

The `hk` group is one of these (it needs its own `groupName`, which has to sit
below the generic groups). Linters themselves have no rule: a pinned linter is
tooling like the rest and joins the generic weekly groups, so there is no tool
list to keep in sync with hk-config.

The npm soak rule in `default.json` (it undoes `config:best-practices`' 3 days)
leaves out `@hugoha/**` for the same reason: it comes after `presets/base` and
would replace the 1-day soak set there.

`npm:renovate` has the same problem: a rule pulled in through `extends` (such
as `npm-renovate-debounce`'s) would come before the generic groups, which would
replace its group and schedule, so `default.json` has its own `renovate CLI`
rule below them.

Biome has a rule in `default.json` only for its lookup: the mise manager's own
`github-tags` lookup finds no biome updates (the tags are named
`@biomejs/biome@<version>`), so the pin looks up on npm like the `$schema` URL
in `biome.json` does. Otherwise biome is tooling like the rest, with no group
or schedule of its own: both members join `dependency updates` and land in the
same weekly PR, and automerge. Majors are ungrouped, so a biome major can
arrive as two PRs; biome only warns when the `$schema` version differs from
the CLI's, and the other one follows within the same run. If that ever starts
failing CI, group the two majors again.
`scripts/check-package-rules.mjs` (the `package-rules` step in `hk.pkl`)
enforces the rest: it resolves the presets from this checkout, runs the rules
through Renovate's own matcher and fails if the generic groups, soaks or
schedules change.

### The hk pins

`hugoh/hk-config//presets/hk-pins` (through `presets/base`) teaches Renovate how
to read the `jdx/hk` and `hugoh/hk-config` pins: custom managers for `.pkl`
and `mise.toml`, and disabling the built-in `mise` manager for `hk`. They are
moved in one go: `jdx/hk` and `hugoh/hk-config` both join the `hk` group
on the weekly window (set on the rule itself, so hk-config doesn't inherit the
debounced window of `first-party updates`), with the 7-day soak
(hk-config's own 1-day soak would let it mature before the hk it needs), since
a release of either can fail CI and hk-config needs a minimum hk
(`min_hk_version`; see hk-config's README).
Not in the hk-config repo itself, where hk is part of the project rather than
a tool it lints with: there
`jdx/hk` stays in the generic groups.
