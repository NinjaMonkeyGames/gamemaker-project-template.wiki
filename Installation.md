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

`setup-project.sh`, at the repo root, renames this *pipeline* project's own identity — not the GameMaker project — in
three files: `README.md`, `package.json`, and `package-lock.json`. Run it once:

​```bash
./setup-project.sh
​```

(`chmod +x setup-project.sh` first if it isn't already executable, or run `bash setup-project.sh` instead.) It reads
the current placeholder name straight out of `package.json`'s own `name` field, prompts for the new name, shows
exactly what it's about to change, and asks you to type `CONFIRM` before doing anything. Only letters, digits,
hyphens, and underscores are accepted for the new name, so the substitution can stay a plain literal replace rather
than needing to handle arbitrary regex-special characters. `.git/` is never touched, and the script's last step
writes a starter commit message to `.git/COMMIT_EDITMSG`, so the `git commit` that records this rename already has
one ready to go.

Each of the three files is updated independently and skipped, not failed, if it's missing or doesn't mention the
current name. In `package.json`, this updates `name`, `description`, `homepage`, `bugs.url`, and `repository.url`
together, since all five currently hold the same placeholder string. `repository.url` is the field that matters
functionally, not just cosmetically: `release.config.js` doesn't set an explicit `repositoryUrl` for
semantic-release, so semantic-release falls back to reading it from this field, and a stale value pointing at the
template repo makes every release run fail — see the first entry in [FAQ][faq] for exactly what that looks like.
This assumes the project stays under the same GitHub org/user the template was generated under; if it doesn't, fix
`repository.url` (and `homepage`/`bugs.url`, if it matters to you) by hand afterwards. `author` is left untouched
either way — update it yourself if it should differ from the template's.

Commit the result before you push anything else. It costs nothing to do this first, and the failure mode if you skip
it doesn't show up until your first release attempt, by which point it's less obvious what caused it.