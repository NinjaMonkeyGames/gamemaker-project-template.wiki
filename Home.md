# gamemaker-project-template wiki

This wiki covers day-to-day operation of this repository's CI/CD setup: a Gitflow-style branching model wired up to
GitHub Actions and semantic-release. Only two of the CI jobs, `gm-cli-tests` and `gm-cli-compile`, actually touch
GameMaker — they build and test the GameMaker project the template ships with.

This repo (`NinjaMonkeyGames/gamemaker-project-template`) is itself a GitHub **template repository**: it's meant to
be used to create new projects, not worked on directly. If you just generated a new project from this template,
start with [Installation][installation] — there's a step there that's easy to skip and that causes one of the more
confusing failures in [FAQ][faq].

## Where things live

[`CONTRIBUTING.md`](https://github.com/NinjaMonkeyGames/gamemaker-project-template/blob/master/CONTRIBUTING.md) at
the repo root documents the branching model itself: which branches exist, and how `feature/*`, `release/*`, and
`hotfix/*` flow into `develop` and `master`. It also covers what each CI check does, the full commit-message
conventions, and includes a diagram of the branch flow. This wiki doesn't repeat any of that — it covers the parts
that live outside the repo's own files: one-time setup, GitHub-side configuration, and troubleshooting.

## Pages

[Installation][installation] walks through turning a freshly generated copy of this template into a working project —
swapping in your own GameMaker project, setting this pipeline project's own identity, Node setup, and the GitHub App
credentials the pipeline needs to run at all.

[Configuration][configuration] covers everything set up on GitHub's side rather than in a checked-in file: repository
secrets, the `preview` environment, branch protection rules and rulesets, and merge queue — plus a quick-reference map
of which config file in `.config/` controls what.

[FAQ][faq] is a running log of real failures this pipeline has hit in production, each with the actual error text,
the root cause once it was tracked down, and the fix. Check here first if a workflow run is failing in a way that
looks unfamiliar — several of these look like GitHub or semantic-release bugs at first glance and are actually
one-line configuration issues.

[installation]: https://github.com/NinjaMonkeyGames/gamemaker-project-template/wiki/Installation
[configuration]: https://github.com/NinjaMonkeyGames/gamemaker-project-template/wiki/Configuration
[faq]: https://github.com/NinjaMonkeyGames/gamemaker-project-template/wiki/FAQ