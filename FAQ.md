# FAQ / Troubleshooting

Real failures this pipeline has hit, with root cause and fix. If a workflow is failing in a way not listed here, check
that workflow's own header comment first — most of the fixes below are also documented inline, closer to the code they
explain.

## "The local branch master is behind the remote one, therefore a new version won't be published."

**Cause:** `release.config.js` doesn't set an explicit `repositoryUrl` for semantic-release, so semantic-release falls
back to reading the repository URL out of `package.json`'s `repository.url` field. If this project was generated from
the `gamemaker-project-template` template and that field was never updated, it still points at the *template's*
repository, not this one. On every release run, semantic-release checks the local branch against the remote it thinks
it's tracking (from that URL) — since that's a completely different repository with a completely different commit
history, the two never match, and semantic-release refuses to publish, reporting the branch as "behind" no matter how
up to date it actually is.

**Fix:** `setup-project.sh` (see [[Installation](https://github.com/NinjaMonkeyGames/gamemaker-project-template/wiki/Installation#3-run-setup-projectsh)][installation-setup]) patches `repository.url`
(along with `name`, `description`, `homepage`, and `bugs.url`) automatically as part of its one-time setup run — this
is the step most likely to get skipped when generating a new project from the template, since nothing fails until
the first release attempt. If the script was never run, or the project has since moved to a different GitHub org/user
than the one it was generated under, open `package.json` and check `repository.url` by hand — it should describe your
actual project, not `gamemaker-project-template`. Update it to `git+https://github.com/<your-org>/<your-repo>.git` and
push.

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

## `git tag v<version> already exists` (exit 128) right after cutting a `release/*` branch

**Symptom:** `release.yaml` fails with a git tag conflict immediately after a new `release/*` branch is pushed, even
though the release that "won" the race published correctly.

**Cause:** pushing a brand-new branch fires both a `push` event and a `create` event for GitHub — standard behavior,
not specific to this repo. `release.yaml` used to trigger on both. Its `concurrency.group` was keyed on `github.ref`,
but `github.ref` doesn't resolve the same way for a `create` event as it does for `push` — so the two triggered runs
landed in different concurrency groups, ran fully in parallel, computed the same next version, and both tried to
create the same tag. One succeeds; the other fails loudly on a tag collision.

**Fix:** `release.yaml` no longer triggers on `create` at all — a plain `push` trigger is sufficient now that the
version-bump commit no longer carries `[skip ci]` (which used to require the `create` trigger as a workaround). The
concurrency group is also keyed on `github.ref_name` instead of `github.ref`, matching the pattern
`detect-environment.yaml` already used for the same underlying context-variable gap.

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

## `TypeError: Cannot read properties of undefined (reading 'name')` on a release failure

**Symptom:** a genuine release failure (such as `EPRERELEASEBRANCHES` above) is followed by a second,
unrelated-looking crash from `@semantic-release/github`, which ends up burying the real error message underneath it.

**Cause:** `@semantic-release/github`'s failure-comment step tries to comment on referenced issues explaining that the
release failed, and reads `context.branch.name` while doing so. For failures that happen during semantic-release's
early branch-configuration-validation phase — before `context.branch` has been assigned — that read throws, and the
resulting crash prints *after* the real error, making it look like the actual cause.

**Fix:** `release.config.js` sets `failComment: false` on the `@semantic-release/github` plugin. This is the same
trade already made for `successComment: false` on the success path: a best-effort convenience comment isn't worth
letting it obscure — or, on the success path, potentially fail — an otherwise-clear result.

## `preview / commitlint` failing on a push to `master` or `develop`

**Symptom:** a merge commit landing on `master` (e.g. `release/*` or `hotfix/*` merging in) fails `preview /
commitlint` with "must contain a Signed-off-by line" and similar errors, even though nothing about that merge commit
was ever meant to be a standalone conventional commit.

**Cause:** the "Lint last commit (feature/*)" step's condition used to be `!startsWith(hotfix/) &&
!startsWith(release/)` — a double negative that, despite the step's name, also matched `master` and `develop` pushes,
not just `feature/*`. Those branches only ever receive merge commits, and nothing currently requires a `Signed-off-by`
line on a merge into `master` (`pr-title-lint.yaml` only checks PRs into `develop`), so every such merge failed the
signature rules.

**Fix:** the condition is now an explicit `startsWith(github.ref_name, 'feature/')`, so the step only ever runs on the
one case it was meant to cover.

## Merge queue option disappeared from `develop`'s PRs

**Symptom:** the "Add to merge queue" button that used to appear on PRs into `develop` is no longer showing up, with
no error explaining why.

**Cause (most likely):** if a branch protection rule or ruleset was added to restrict branch creation or deletion by
name pattern, and it wasn't scoped to exclude `gh-readonly-queue/**`, GitHub silently fails to create the temporary
queue branches it needs to process the merge queue. There's no explicit error for this — it just looks like the
feature stopped working.

**Fix:** check any ruleset restricting branch creation/deletion and confirm it excludes `gh-readonly-queue/**`.
Separately, confirm "Require merge queue" itself is still checked in `develop`'s branch protection settings — it's a
setting that's easy to assume is still on. See [[Configuration](https://github.com/NinjaMonkeyGames/gamemaker-project-template/wiki/Configuration#merge-queue-develop)][configuration-merge-queue].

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

## A lint job passes clean without ever having checked anything inside `.config/` or `.github/`

**Symptom:** `preview / cspell`, `preview / markdownlint`, or a hand-written `find`/glob-based step can each report
success while having silently never scanned a single file inside a dot-directory — no error, no warning, just nothing
checked there.

**Cause:** none of these tools — nor a plain bash `**` glob — descend into dot-directories by default when matching a
wildcard target. Confirmed independently for each:

- cspell's `.` and `**` targets both skip `.config/`/`.github/` identically — this isn't a `.` vs `**` distinction,
  it's cspell's baseline glob behaviour either way.
- `markdownlint-cli2` special-cases a bare `.` target down to `*.{md,markdown}` in the current directory only,
  documented in its own `--help` text — non-recursive, dot-directories or not.
- bash's `**` globstar never matches a dot-directory even with `shopt -s globstar` enabled — confirmed directly:
  `**/*.sh` never matched `.config/gm-fail.sh`.

**Fix**, one per tool:

- cspell: pass `--dot` (`preview.yaml`'s cspell job).
- markdownlint-cli2: target `"**/*.md"` explicitly, not a bare `.` — `**` alone is wrong too, since
  markdownlint-cli2 treats anything the glob matches as a markdown candidate regardless of extension.
- shellcheck (a hand-rolled step, not a flag on the tool itself): use `find . -name "*.sh" -not -path
  "./node_modules/*"` instead of a glob (`preview.yaml`'s shellcheck job).

Worth checking for before adding a new "run this tool against every file in the repo" step: don't assume a bare `.`
or `**` target actually covers `.config/`/`.github/` without confirming it against that tool's own documented glob
behaviour first.

## The "Code Spell Checker" extension never flags anything inside `.vscode/`

**Symptom:** a real typo in `.vscode/settings.json` or `.vscode/extensions.json` is never flagged by the editor, even
though the same file is correctly flagged by `preview / cspell` (or a local `--config .config/cspell.json` run).

**Cause:** the "Code Spell Checker" extension has its own hardcoded default `ignorePaths` that includes `.vscode` —
not a bug, and not something this repo's `cspell.json` controls either way, just the extension's own baseline
behaviour.

**Fix:** none needed or possible from this repo's config. Run the CLI (or wait for CI) if `.vscode/`'s own JSON files
need to be spell-checked while editing.

## VS Code's ESLint extension reports "Could not find config file"

**Symptom:** opening any file in the editor, the ESLint extension's output log shows `Error: Could not find config
file`, even though `npx eslint --config .config/eslint.config.js .` works fine from a terminal.

**Cause:** ESLint's flat-config auto-discovery only looks for a default-named `eslint.config.js` in the current
working directory or upward from the file being linted — it never looks inside `.config/` on its own, and the
extension has no other way to know this repo's config lives there.

**Fix:** `.vscode/settings.json` sets `"eslint.options": { "overrideConfigFile": ".config/eslint.config.js" }` —
`overrideConfigFile` is ESLint's own Node.js API option name, passed straight through by the extension, not a
VS Code invention.

## VS Code's ESLint extension still can't find the config for files that live inside `.config/` itself

**Symptom:** after the fix above, most files lint correctly in the editor — but a file that itself lives inside
`.config/` (for example `.config/.markdownlint-cli2.jsonc`) still fails, with an `ENOENT` error naming a visibly
doubled path: `.config/.config/eslint.config.js`.

**Cause:** `overrideConfigFile`'s relative path is resolved against a working directory the extension picks per file
via a separate setting, `eslint.workingDirectories`, which defaults to `[{ "mode": "location" }]` — the file's own
directory. For a file living in `.config/`, that default lands on `.config/` as the working directory, so the
relative `.config/eslint.config.js` path doubles up into `.config/.config/eslint.config.js`. The same doubling happens
on the command line for the same underlying reason, if you `cd .config` and then run `eslint --config
.config/eslint.config.js` from there.

**Fix:** `.vscode/settings.json` also sets `"eslint.workingDirectories": ["."]`, pinning every file to the workspace
root regardless of where it lives, removing the ambiguity outright.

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

[installation-setup]: https://github.com/NinjaMonkeyGames/gamemaker-project-template/wiki/Installation#3-run-setup-projectsh
[configuration-merge-queue]: https://github.com/NinjaMonkeyGames/gamemaker-project-template/wiki/Configuration#merge-queue-develop