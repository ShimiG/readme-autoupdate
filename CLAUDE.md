# Project context for Claude

Two weekly GitHub Actions workflows, both run from `main` (the only branch):

- `.github/workflows/readme-autoupdate.yml` keeps the README of every repository
  the owner owns in sync with its code, by pull request.
- `.github/workflows/portfolio-autoupdate.yml` keeps the owner's portfolio page
  in sync with those READMEs, by pull request.

`README.md` is the reference for what they do, their inputs, variables and
secrets. Keep it accurate when a workflow changes.

## State that lives outside this repository

- Repository secrets: `REPOS_TOKEN` (personal access token for the owner's
  repositories) and `ANTHROPIC_API_KEY`. `CLAUDE_CODE_OAUTH_TOKEN` is the
  alternative to the API key and was not set as of November 2026.
- In each reviewed repository: the hidden ref `refs/readme-autoupdate/reviewed`
  (last reviewed commit) and, while a proposal is open, the branch
  `readme-autoupdate`.
- In the portfolio repository: the state file and update branch described in
  the README's portfolio section.

## Decisions the owner made

- Changes always arrive as pull requests; nothing is pushed to a default branch
  or merged automatically.
- Token use matters more than thoroughness here. Both workflows default to
  `claude-sonnet-5-5`, and the README workflow runs at low effort. Do not raise
  either without being asked.
- Claude runs locked down in both workflows (file reading plus edits to one
  file, no shell or network tools). Keep it that way.

## Why the README workflow is shaped the way it is

A review's cost is almost entirely the files Claude reads. So a repository at
its last reviewed commit is dropped before any job starts, a README-only or
lock-file-only change does not start Claude, and a code change is reviewed as
a diff. A full review is only for a first review, a still-open proposal, or the
`force` input. Preserve these paths when editing the workflow.

## Testing a change

- Lint with `actionlint`.
- The step scripts are plain bash inside the YAML: extract one with
  `yq -r '.jobs.update.steps[N].run'` and run it against local bare
  repositories, with `gh` replaced by a stub on `PATH` and
  `url.file://<dir>/.insteadOf=https://github.com/` set through
  `GIT_CONFIG_COUNT`/`GIT_CONFIG_KEY_0`/`GIT_CONFIG_VALUE_0`.
- Verify on GitHub with a manual run limited to this repository
  (`repos: readme-autoupdate`); a second run right after should skip it before
  any job starts.
- A Claude Code cloud session cannot push `refs/readme-autoupdate/*` itself;
  only the workflow, using `REPOS_TOKEN`, can.
