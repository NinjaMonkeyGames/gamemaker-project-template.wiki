# Installation

This page is for turning a freshly generated copy of this template into a real, working project. If you're just
contributing to an already-set-up project, you only need the "Local development setup" section below — skip straight
to that.

## 1. Generate the repo from the template

Use GitHub's "Use this template" button on `NinjaMonkeyGames/gamemaker-project-template` rather than forking it.
This gives the new repo its own independent git history and its own remote URL, but it copies every file —
including `package.json` — byte for byte. That last part matters: several fields in `package.json` still describe
the *template*, not your new project, until step 3 below changes them.

## 2. Replace the example GameMaker project

The template ships with a placeholder GameMaker project named `grid-utility-professional` — a folder of that name at
the repo root holding a real, working `.yyp` project, referenced by name in `preview.yaml`'s `gm-cli-tests` and
`gm-cli-compile` jobs (`working-directory: ./grid-utility-professional`) and in `.config/gm-fail.sh`'s invocation in
the same file. This is a manual step, not something `setup-project.sh` (next) does for you: delete
`grid-utility-professional/` and put your own GameMaker project in its place. A real project's own internal file and
folder names have nothing to do with this template's placeholder name, so renaming them to match isn't something a
script can safely do — replacing the folder's contents outright is the only approach that doesn't risk mangling your
own project.

If you keep the folder named `grid-utility-professional`, nothing else needs to change. If you rename it, also
update both `working-directory: ./grid-utility-professional` lines in `preview.yaml` (`gm-cli-tests` and
`gm-cli-compile`) and the `.config/gm-fail.sh` invocation in the same file, to match.

## 3. Run `setup-project.sh`

`setup-project.sh`, at the repo root, sets this *pipeline* project's identity — not the GameMaker project — across
four files: `package.json`, `package-lock.json`, `README.md`, and `CONTRIBUTING.md`. Run it once:

```bash
./setup-project.sh
```

(`chmod +x setup-project.sh` first if it isn't already executable, or run `bash setup-project.sh` instead.) It asks
for two things, not one: the GitHub org/user the new project lives under, and the project's own name. Both are
needed because `package.json`'s URLs, and every "NinjaMonkeyGames/gamemaker-project-template" mention in
README.md/CONTRIBUTING.md, encode both halves — a rename of just the project name would leave the org half of every
URL still pointing at this template's own org. It shows exactly what it's about to change and asks you to type
`CONFIRM` before doing anything. The org accepts letters, digits, and hyphens (GitHub's own org/user naming rules);
the project name accepts letters, digits, hyphens, and underscores — both keep every substitution a plain literal
replace. `.git/` is never touched, and the script's last step writes a starter commit message to
`.git/COMMIT_EDITMSG`, so the `git commit` that records this setup already has one ready to go.

In `package.json`, this sets `name`, `description` (to the new project name), `homepage`, `bugs.url`, and
`repository.url` (all built from the org and name you entered), `author` (set to the org), and resets `version` to
`0.1.0`. That reset is safe regardless of how many releases this template itself has been through: GitHub's "Use
this template" flow always starts the new repo from a single fresh commit with no tags, and semantic-release
computes the next real version from tags in *this* repo's own — empty — history, not from `package.json`'s version
field, which gets overwritten by `@semantic-release/npm` the moment a real release runs anyway. `package-lock.json`'s
own `name`/`version` are kept in sync with it, since `npm ci` refuses to run if the two drift apart.

In README.md and CONTRIBUTING.md, every case-insensitive mention of `NinjaMonkeyGames` is replaced with the new org,
and every mention of `gamemaker-project-template` is replaced with the new project name.

`repository.url` is the field that matters functionally, not just cosmetically: `release.config.js` doesn't set an
explicit `repositoryUrl` for semantic-release, so semantic-release falls back to reading it from this field, and a
stale value pointing at the template repo makes every release run fail — see the first entry in [FAQ][faq] for
exactly what that looks like.

This script doesn't touch anything outside those four files — in particular, it doesn't upload anything to GitHub.
If this repo has a `branch-protection-rules/` folder, uploading those rulesets to the new repo is a manual step —
see [Configuration][configuration].

Commit the result before you push anything else. It costs nothing to do this first, and the failure mode if you skip
it doesn't show up until your first release attempt, by which point it's less obvious what caused it.

## 4. Local development setup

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

## 5. Set up the GitHub App credentials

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

## 6. Set up deployment environments

This pipeline uses four GitHub Environments: `preview`, `development`, `staging`, and `production`. None of them
exist until you create them yourself under Settings → Environments — generating a new project from the template
doesn't bring any of them along, and GitHub will silently auto-create a bare, unprotected one the first time a
workflow run references a name that doesn't exist yet. Nothing breaks if you skip this step, but you also get none of
the actual protection until you set each one up by hand: required reviewers, environment-scoped secrets, wait
timers, and so on, one environment at a time.

`preview.yaml`'s `commitlint`, `markdownlint`, and `cspell` jobs declare the `preview` environment purely so GitHub
records a "preview" Deployment against the commit — it only matters if a "Require deployments to succeed: preview"
branch protection rule is ever reintroduced (one was tried once and removed, since it broke GitHub's auto-merge
feature outright), so right now it's inert but harmless, and worth knowing about before "helpfully" removing it.
`development`, `staging`, and `production` are the three environments `deploy.yaml`'s `deploy` job actually deploys
to: `detect-environment.yaml` resolves `develop` to `development`, `release/*`/`hotfix/*` to `staging`, and `master`
to `production` (see that file for the full mapping) — `deploy.yaml`'s own `deploy` job explicitly skips `preview`,
since `preview.yaml` handles that one instead.

`deploy.yaml`'s `deploy` job is presently a placeholder (a `TODO` echo, not a real deploy step), so there's no
urgency in creating `development`/`staging`/`production` until real deploy steps replace it — but that's the moment
to add a required-reviewers rule on `production` at the very least, since nothing else in this pipeline gates a real
deploy from happening automatically.

## 7. Configure branch protection and repository settings

Once secrets are in place, the remaining GitHub-side setup is branch protection rules on `master`/`develop` and
(optionally) merge queue and creation/deletion rulesets. None of these exist until you create them yourself; all of
it is covered in [Configuration][configuration].

## 8. Verify it actually works

Push a `feature/*` branch with a single conventional, signed-off commit and open a PR into `develop`. You should see
the `preview` checks run — `commitlint`, `markdownlint`, `cspell`, `shellcheck`, `eslint`, `gm-cli-tests`, and
`gm-cli-compile` — and a `lint-pr-message` check appear on the PR. Merge it, then push directly to `develop` (or let a
release/* cut happen) and confirm `release.yaml` runs and semantic-release completes without the branch-behind error
mentioned above — that's the clearest signal that step 3's `package.json` patch left `repository.url` pointing at the
right place.

[faq]: https://github.com/NinjaMonkeyGames/gamemaker-project-template/wiki/FAQ
[configuration]: https://github.com/NinjaMonkeyGames/gamemaker-project-template/wiki/Configuration