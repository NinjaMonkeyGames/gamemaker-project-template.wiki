# Configuration

This page covers everything the pipeline depends on that lives on GitHub's side rather than in a checked-in file, plus
a map of what each checked-in config file controls. For the branching model and CI checks themselves, see
`CONTRIBUTING.md` at the repo root.

## Repository secrets

| Secret | Used by | Purpose |
| --- | --- | --- |
| `APP_ID` | `release.yaml`, `sync-master-to-develop.yaml` | GitHub App ID for the `nmg-bot` installation token. |
| `APP_PRIVATE_KEY` | `release.yaml`, `sync-master-to-develop.yaml` | Private key for the same App. |

The App installed with these credentials needs contents, issues, and pull-requests write permissions, and
`nmg-bot[bot]` (its bot identity) must be listed as a bypass actor wherever `master`/`develop` require pull requests —
otherwise its own pushes (version-bump commits, sync PRs) get rejected by the same rule meant to stop humans from
pushing directly.

## Environments

The `preview` environment is declared on `preview.yaml`'s `commitlint`, `markdownlint`, and `cspell` jobs. Its only
purpose is to make GitHub record an actual "preview" Deployment against the commit, which matters only if a "Require
deployments to succeed: preview" branch protection rule is ever reintroduced. That rule was tried once and removed —
it broke GitHub's auto-merge feature outright — so right now the environment declaration is inert but harmless, and
worth knowing about before "helpfully" removing it.

## Branch protection

`master` and `develop` should both require pull requests, with `nmg-bot[bot]` as a bypass actor (see above). Required
status checks should include the `preview / *` jobs relevant to that branch and any workflow-specific checks
(`lint-pr-message`, `check-source-branch`) documented in `CONTRIBUTING.md`'s CI table.

### Merge queue (develop)

If merge queue is enabled on `develop`, be aware that GitHub creates and deletes its own temporary
`gh-readonly-queue/**` branches while processing the queue. Any ruleset that restricts branch creation or deletion by
name pattern must explicitly exclude `gh-readonly-queue/**`, or GitHub silently fails to create/delete its own queue
branches — which shows up simply as the merge queue option disappearing from the UI, with no error pointing at the
actual cause. If merge queue was working before and has since "vanished," check the creation/deletion ruleset's
pattern first.

`preview.yaml` and `branch-protection.yaml` both already handle the `merge_group` event correctly (see their own
header comments), so turning merge queue on/off doesn't require any workflow changes — it's purely a branch protection
setting.

### Restricting branch names

If you want to block ad-hoc branch names (e.g. `my/drunken/branch`) without breaking the documented workflow, scope a
ruleset's "Restrict creations" / "Restrict deletions" as an *allowlist-exclusion*: target `**`, then exclude `master`,
`develop`, `feature/**`, `release/**`, `hotfix/**`, and `gh-readonly-queue/**`. A blanket restriction with no
exclusions will break the branches the workflow itself needs to create.

This does **not** prevent two `release/*` branches from coexisting (both conform to the `release/**` pattern) — see
the `EPRERELEASEBRANCHES` entry in [FAQ][faq] for why that matters and what actually prevents it.

## Config files reference

`.config/commitlint.config.mjs` holds the base commit-message rules — type/scope enum, subject/body shape, the
required `Signed-off-by` trailer — used directly against individual commits by `preview.yaml`'s per-branch lint
steps. Its custom `signed-off-by-regex` rule is implemented by `.config/signed-off-by-regex.js`, a small commitlint
plugin, rather than a built-in rule.

`.config/commitlint.pr-message.config.mjs` is the same rules with only the two signed-off-by rules turned off. Used
by `pr-title-lint.yaml` against a `feature/*` → `develop` PR's assembled title+body, since GitHub carries the real
signature forward to the squash commit automatically — see [FAQ][faq].

`.config/commitlint.signed-off-only.config.mjs` is the inverse of the file above: it keeps only the two signed-off-by
rules and turns everything else off. Used by `pr-title-lint.yaml`'s "Lint signed-off-by (full commit range, excluding
merges)" step to check every individual commit in a `feature/*` PR's range, not just the PR's assembled title+body —
see [FAQ][faq] for why the tip-only check elsewhere isn't enough on its own.

`.config/release.config.js` is semantic-release's own config: the branch → channel/prerelease mapping (`master`
stable, `develop` beta, `release/*` rc) and the plugin pipeline.

`.config/stable-only-assets.plugin.js` restricts `CHANGELOG.md`/`package.json` version bumps to the stable (`master`)
channel only, so `develop`'s prereleases don't fight `master` for the same two files.

`.config/verified-git-commit.plugin.cjs` creates the release's version-bump commit via the GitHub Git Data API
instead of a plain `git push`, so it shows up as Verified.

`.config/.markdownlint-cli2.jsonc` holds the Markdown lint rules (line length, table formatting) enforced by
`preview.yaml`'s markdownlint job.

`.config/cspell.json` holds cspell's dictionary and rules — custom words, `ignorePaths`, and `"dictionaries":
["!k8s"]` (see [FAQ][faq] for why that last one is there). A separate `cspell.json` at the repo root
(`{ "import": ["./.config/cspell.json"] }`) exists only so tools that auto-discover a config at the workspace root —
the VS Code extension, or a bare `npx cspell .` with no `--config` flag — actually find it; `preview.yaml`'s own
cspell job doesn't depend on it, since it always passes `--config .config/cspell.json` explicitly.

`.config/eslint.config.js` holds the JS/TS and JSON/JSONC lint rules for `preview.yaml`'s eslint job. This file is
shared across more than just this repo, so its first four sections are kept as authored elsewhere; a repo-local
"section 5" adds what this specific repo's plain JavaScript needs on top of that — Node globals, and two
TypeScript-only rules turned off for `.js`/`.cjs`/`.mjs` files — without touching the shared sections.
`jsonc/no-comments` is deliberately scoped to `**/*.json` only, not `**/*.jsonc` — see [FAQ][faq].

`.config/gm-fail.sh` is used by the `gm-cli-tests` job to decide pass/fail from `gm-cli run`'s own output: that
command's exit code isn't a reliable pass/fail signal on its own, so this script scans the captured log for a literal
`[FAIL]` marker instead.

## GameMaker CLI (gm-cli) jobs

`gm-cli-tests` and `gm-cli-compile` both run inside the `monkeyknuckles/gm-cli` container image (`--privileged` is
required by the image itself, not something either job adds by choice). `gm-cli-tests` runs the project's actual test
suite (`gm-cli run`) under Xvfb, since gm-cli needs a display even in headless CI; `gm-cli-compile` is a cheap
compile-only sanity check gated on `gm-cli-tests` passing first, using `gm-cli compile` — which has no `--output`
flag at all, since it only validates that the project builds.

Building real per-platform distributables is a different command (`gm-cli package`, which takes `--target`/
`--output`) and deliberately isn't part of this preview gate — that belongs in `deploy.yaml`'s `deploy` job instead,
since it only needs to run for staging/production releases, not on every feature-branch push. `gm-cli-compile`
currently only checks `--target linux`, matching the platform actually being developed on; add more targets there (or
switch it to a `strategy: matrix`) once there's a real reason to compile-check more than one.

## Branch → release channel mapping

| Branch | Channel | Example version |
| --- | --- | --- |
| `master` | stable | `1.4.0` |
| `develop` | beta prerelease | `1.4.0-beta.1` |
| `release/*` | rc prerelease | `1.4.0-rc.1` |

`hotfix/*` deliberately has no semantic-release run of its own — it's not listed in `release.config.js`'s `branches`
array or in `release.yaml`'s trigger. If that ever changes, both files need updating together.

[faq]: https://github.com/NinjaMonkeyGames/gamemaker-project-template/wiki/FAQ