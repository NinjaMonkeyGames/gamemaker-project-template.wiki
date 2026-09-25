# FAQ / Troubleshooting

Real problems you can run into cloning, setting up, and using a project generated from this template, with root cause
and fix. If a workflow is failing in a way not listed here, check that workflow's own header comment first — most of
the fixes below are also documented inline, closer to the code they explain.

## "The local branch master is behind the remote one, therefore a new version won't be published."

**Cause:** `release.config.js` doesn't set an explicit `repositoryUrl` for semantic-release, so semantic-release falls
back to reading the repository URL out of `package.json`'s `repository.url` field. If this project was generated from
the `gamemaker-project-template` template and that field was never updated, it still points at the *template's*
repository, not this one. On every release run, semantic-release checks the local branch against the remote it thinks
it's tracking (from that URL) — since that's a completely different repository with a completely different commit
history, the two never match, and semantic-release refuses to publish, reporting the branch as "behind" no matter how
up to date it actually is.

**Fix:** [Installation][installation-setup] has you set `repository.url` (along with `name`, `description`,
`homepage`, and `bugs.url`) by hand as part of one-time setup — this is the step most likely to get skipped when
generating a new project from the template, since nothing fails until the first release attempt. If that step was
never done, or the project has since moved to a different GitHub org/user than the one it was generated under, open
`package.json` and check `repository.url` — it should describe your actual project, not
`gamemaker-project-template`. Update it to `git+https://github.com/<your-org>/<your-repo>.git` and push.

## Duplicate `Signed-off-by` lines in the squash-merge commit box

**Symptom:** opening a `feature/*` → `develop` PR, the signature line is missing from the auto-filled description (you
have to add it manually to pass `lint-pr-message` at PR-open time) — but by the time you get to the squash-merge
confirmation screen, the description shown there has *two* `Signed-off-by` lines.

**Cause:** GitHub auto-fills a single-commit branch's PR description from that commit, but strips recognized trailers
(`Signed-off-by`, `Co-authored-by`) out of the auto-fill. It then re-attaches the real trailer from the source commit
to the final squash commit automatically, regardless of what the PR description says. If the PR description was edited
to add the signature back in (to satisfy `lint-pr-message`), GitHub ends up carrying forward both the manually-added
one and its own automatically re-attached one, producing a duplicate.

**Fix:** `pr-title-lint.yaml`'s `lint-pr-message` job lints against `.config/commitlint.pr-message.config.mjs` — a
variant of the base commitlint config with only the `signed-off-by` and `signed-off-by-regex` rules turned off. Every
other rule (type, scope, subject, body, footers) still applies to the PR title/body, since that's what becomes the
squash commit's header and body. Don't retype `Signed-off-by` into the PR description — the source commit already has
it, it's already linted commit-by-commit on every push (`preview.yaml`'s "Lint last commit (feature/*)" step), and
GitHub carries it forward on its own.

## A commit missing `Signed-off-by` reaches `develop`'s history even though every push showed commitlint passing

**Symptom:** a `feature/*` branch has several commits. `preview / commitlint`'s "Lint last commit (feature/*)" step
passes on every single push, yet a commit buried earlier in the branch turns out to be missing a valid signature —
and it still ends up in `develop`'s history once the PR is squash-merged.

**Cause:** "Lint last commit (feature/*)" only ever checks the single newest commit at push time (`--last`). If the
bad commit is later buried under a good one in the same or a later push, it never gets re-checked — and GitHub's
squash-merge trailer carry-forward (see the entry above) reads every commit being squashed, not just the tip, so its
signature reaches history regardless of whether that specific commit was ever linted.

**Fix:** `pr-title-lint.yaml`'s "Lint signed-off-by (full commit range, excluding merges)" step closes this gap
specifically: it walks every non-merge commit since the branch forked from `develop`
(`git rev-list --no-merges --reverse`) and lints each one individually against
`.config/commitlint.signed-off-only.config.mjs` — the inverse of `commitlint.pr-message.config.mjs`, turning off every
rule except the two signed-off-by ones, since that's the one trailer GitHub carries forward per-commit rather than
reading only from the PR title/body. Merge commits are deliberately excluded (`--no-merges`), for the same reason the
tip-only check above skips them — nothing requires a merge commit's own message to carry a signature.

## `EPRERELEASEBRANCHES` failing every single release run, on every branch

**Symptom:** every `release.yaml` run fails with `EPRERELEASEBRANCHES`, not just runs on a `release/*` branch.

**Cause:** `release.config.js`'s `branches` array matches `release/*` as a glob against *every* branch in the repo, on
every run, regardless of which branch triggered it. If two `release/*` branches exist at once (typically an old one
left over after merging into `master` instead of being deleted), both resolve to the same fixed `rc` prerelease
identifier — and semantic-release requires a unique identifier per prerelease branch so it knows which branch a
version like `1.0.0-rc.1` belongs to. Branch validation runs unconditionally on every trigger, so this one stray
branch breaks every future run repo-wide until it's fixed, not just runs on that branch.

**Fix:** delete the stray `release/*` branch. Enabling "Automatically delete head branches" in repo Settings → General
prevents a merged release/hotfix branch from lingering and silently reintroducing this. This is an operational fix,
not a config change — the current setup has always assumed exactly one `release/*` branch exists at a time, and
nothing currently enforces that automatically.

## Merge queue option disappeared from `develop`'s PRs

**Symptom:** the "Add to merge queue" button that used to appear on PRs into `develop` is no longer showing up, with
no error explaining why.

**Cause (most likely):** if a branch protection rule or ruleset was added to restrict branch creation or deletion by
name pattern, and it wasn't scoped to exclude `gh-readonly-queue/**`, GitHub silently fails to create the temporary
queue branches it needs to process the merge queue. There's no explicit error for this — it just looks like the
feature stopped working.

**Fix:** check any ruleset restricting branch creation/deletion and confirm it excludes `gh-readonly-queue/**`.
Separately, confirm "Require merge queue" itself is still checked in `develop`'s branch protection settings — it's a
setting that's easy to assume is still on. See [Configuration][configuration-merge-queue].

## cspell flags a word in the editor that CI doesn't (or the reverse), despite the same `en-GB` config either way

**Symptom:** the "Code Spell Checker" VS Code extension correctly flags a genuine misspelling, matching what
`preview / cspell` reports for the same file. But it does **not** flag the American spelling `behavior` inside
`.github/workflows/*.yml` files, even though `.config/cspell.json` sets `"language": "en-GB"` and a CLI run against
that same config does flag it there.

**Cause:** cspell bundles a default `k8s` (Kubernetes) dictionary that it auto-enables for anything it treats as the
`yaml` language, and that dictionary happens to contain the American spelling as a recognized word — silently
overriding `en-GB` for any `.yaml`/`.yml` file, in the CLI or the editor. But GitHub's own "GitHub Actions" VS Code
extension reassigns every file under `.github/workflows/` to a separate `github-actions-workflow` language id (see that
extension's own `package.json`), so the "Code Spell Checker" extension no longer treats those files as `yaml` at all
— cspell's yaml-specific `k8s` dictionary rule stops applying there, while a CLI run (which has no notion of that
reassignment) still applies it. Same config, two different results, because the *editor's* notion of the file's
language differs from the CLI's.

**Fix:** `.config/cspell.json` sets `"dictionaries": ["!k8s"]`, disabling that dictionary outright rather than
depending on which tool's idea of the file's language happens to be in effect.

## The "Code Spell Checker" extension never flags anything inside `.vscode/`

**Symptom:** a real typo in `.vscode/settings.json` or `.vscode/extensions.json` is never flagged by the editor, even
though the same file is correctly flagged by `preview / cspell` (or a local `--config .config/cspell.json` run).

**Cause:** the "Code Spell Checker" extension has its own hardcoded default `ignorePaths` that includes `.vscode` —
not a bug, and not something this repo's `cspell.json` controls either way, just the extension's own baseline
behaviour.

**Fix:** none needed or possible from this repo's config. Run the CLI (or wait for CI) if `.vscode/`'s own JSON files
need to be spell-checked while editing.

## A `.json` file rejects comments but the near-identical `.jsonc` one doesn't

**Symptom:** adding a `/* comment */` to a `.json` file gets flagged by ESLint with `Unexpected comment`, but the same
comment in a `.jsonc` file is accepted without complaint.

**Cause:** this is deliberate, not a bug. `.config/eslint.config.js` scopes the `jsonc/no-comments` rule to
`**/*.json` only, using `eslint-plugin-jsonc`'s own preset split — its `recommended-with-json` config turns the rule
on, `recommended-with-jsonc` doesn't. The `.jsonc` extension exists specifically to allow comments; plain `.json`
doesn't.

**Fix/workaround:** if a file needs to hold comments but must keep the literal `.json` extension for some other
tool's auto-discovery — the root `cspell.json` shim (cspell's own auto-discovery only recognizes that exact
filename) and `.vscode/settings.json` (VS Code requires that exact name) are both examples — it needs its own
`/* eslint-disable jsonc/no-comments */` at the top of the file. `.config/.markdownlint-cli2.jsonc` doesn't need this,
since it can just stay a `.jsonc` file.

[installation-setup]: https://github.com/NinjaMonkeyGames/gamemaker-project-template/wiki/Installation#3-set-this-projects-identity
[configuration-merge-queue]: https://github.com/NinjaMonkeyGames/gamemaker-project-template/wiki/Configuration#merge-queue-develop