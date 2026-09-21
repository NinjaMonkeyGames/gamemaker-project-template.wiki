# Installation

This page is for turning a freshly generated copy of this template into a real, working project. If you're just
contributing to an already-set-up project, you only need the "Local development setup" section below — skip straight
to that.

## 1. Generate the repo from the template

Use GitHub's "Use this template" button on `NinjaMonkeyGames/gamemaker-project-template` rather than forking it.
This gives the new repo its own independent git history and its own remote URL, but it copies every file —
including `package.json` — byte for byte. That last part matters: several fields in `package.json` still describe
the *template*, not your new project, until step 2 below changes them.

## 2. Run `setup-project.sh`

The template ships with a placeholder GameMaker project named `grid-utility-professional` — a folder of that name at
the repo root holding the `.yyp` project file, referenced by name in `preview.yaml`'s `gm-cli-tests` and
`gm-cli-compile` jobs (`working-directory: ./grid-utility-professional`), and mentioned in a handful of other files.
`setup-project.sh`, also at the repo root, does this rename for you in one pass — every file's contents, and every
file/directory name that contains the placeholder — then deletes itself once it's done, since it's only needed once:

```bash
./setup-project.sh
```

(`chmod +x setup-project.sh` first if it isn't already executable, or run `bash setup-project.sh` instead.) It
prompts for the new name, shows exactly what it's about to change, and asks you to type `CONFIRM` before doing
anything. Only letters, digits, hyphens, and underscores are accepted for the new name — the same shape as the
placeholder itself — so the substitution can stay a plain literal replace rather than needing to handle arbitrary
regex-special characters. `.git/` is never touched, and the script's last step writes a starter commit message to
`.git/COMMIT_EDITMSG`, so the `git commit` that records this rename already has one ready to go.

The same run also patches `package.json`'s own project-identity fields — `name`, `description`, `homepage`,
`bugs.url`, and `repository.url` — to match, reading whatever `package.json`'s current `name` field actually holds
rather than assuming it's still `sandbox-test`. `repository.url` is the field that matters functionally, not just
cosmetically: `release.config.js` doesn't set an explicit `repositoryUrl` for semantic-release, so semantic-release
falls back to reading it from this field, and a stale value pointing at the template repo makes every release run
fail — see the first entry in [FAQ][faq] for exactly what that looks like. This assumes the project stays under
the same GitHub org/user the template was generated under; if it doesn't, fix `repository.url` (and `homepage`/
`bugs.url`, if it matters to you) by hand afterwards. `author` is left untouched either way — update it yourself if it
should differ from the template's.

Commit the result before you push anything else. It costs nothing to do this first, and the failure mode if you skip
it doesn't show up until your first release attempt, by which point it's less obvious what caused it.

## 3. Local development setup

Requirements:

- Node.js 24 (matches the version pinned in every workflow's `actions/setup-node` step — `preview.yaml`,
  `release.yaml`, `pr-title-lint.yaml`).
- GameMaker, if you're working on the game project itself rather than just the pipeline.

Then, from the repo root:

```bash
npm ci
```

`npm ci` (not `npm install`) installs exactly what's pinned in `package-lock.json`, so your local
`commitlint`/`markdownlint-cli2`/`cspell`/`eslint`/`shellcheck`/`semantic-release` versions match what CI runs. Using
`npm install` instead can silently drift your local linting behavior away from what a workflow run actually enforces.

### Editor setup (optional but recommended)

`.vscode/settings.json` and `.vscode/extensions.json` are both checked into the repo and already wire up this
project's linters — commitlint, cspell, markdownlint, and eslint — inside VS Code, all pointed at their real configs
under `.config/`. Accept the "install recommended extensions" prompt the first time you open the repo and no further
setup is needed.

If an extension reports an error that doesn't match what running the same tool from a terminal shows — or flags
something the CI job doesn't, or the reverse — check [FAQ][faq] first. Several entries there are specifically about
editor-vs-CLI or editor-vs-CI discrepancies in these integrations, not actual bugs in the underlying config.

## 4. Set up the GitHub App credentials

The pipeline authenticates its own commits and pushes (release version bumps, the changelog commit, the master →
develop sync PR) as a GitHub App bot — `nmg-bot[bot]` in this repo — rather than as the default `GITHUB_TOKEN` or a
personal account. Two repository secrets are required for this:

- `APP_ID`
- `APP_PRIVATE_KEY`

These come from a GitHub App you (or your org) register, installed on this repository with at least contents
(read/write), issues (write), and pull-requests (write) permissions. `release.yaml` mints a short-lived installation
token from these at the start of every run via `actions/create-github-app-token@v3`.

This isn't optional scaffolding — without it, `release.yaml` can't push the version-bump commit, and the bot identity
also needs to be listed as a bypass actor on `master`/`develop`'s "require pull request" branch protection rule, or
its pushes get rejected outright. See [Configuration][configuration] for the branch protection side of this.

## 5. Configure branch protection and repository settings

Once secrets are in place, the remaining setup is all on GitHub's side — branch protection rules, the `preview`
deployment environment, and (optionally) merge queue and creation/deletion rulesets. All of that is covered in
[Configuration][configuration].

## 6. Verify it actually works

Push a `feature/*` branch with a single conventional, signed-off commit and open a PR into `develop`. You should see
the `preview` checks run — `commitlint`, `markdownlint`, `cspell`, `shellcheck`, `eslint`, `gm-cli-tests`, and
`gm-cli-compile` — and a `lint-pr-message` check appear on the PR. Merge it, then push directly to `develop` (or let a
release/* cut happen) and confirm `release.yaml` runs and semantic-release completes without the branch-behind error
mentioned above — that's the clearest signal that step 2's `package.json` patch left `repository.url` pointing at the
right place.

[faq]: https://github.com/NinjaMonkeyGames/gamemaker-project-template/wiki/FAQ
[configuration]: https://github.com/NinjaMonkeyGames/gamemaker-project-template/wiki/Configuration