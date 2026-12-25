# readme-autoupdate: project FAQ

## Overview

readme-autoupdate is a pair of scheduled GitHub Actions workflows that keep a
developer's documentation in step with their code. The first workflow, README
auto-update, runs weekly, lists the repositories the account owns (skipping
forks, archived and empty repositories), has Claude Code compare each README
with the code, and opens a pull request wherever the README is wrong,
incomplete or missing. The second workflow, Portfolio auto-update, runs after
the first and updates a single-page HTML portfolio in a separate repository so
that it matches those READMEs, also by pull request. Nothing is pushed to a
default branch or merged automatically.

The project is written for one GitHub user account: it covers repositories
that account owns, not organization repositories.

The main stack is GitHub Actions YAML with Bash step scripts, git, jq and the
GitHub CLI; Python 3 scripts using only the standard library for planning and
validating portfolio edits; and Claude Code run non-interactively. To keep
token use low, a repository unchanged since its last review is skipped before
any job starts, Claude is not started when only the README or dependency lock
files changed, and code changes are reviewed as a diff rather than in full.

## Status

readme-autoupdate has no release tags, no GitHub releases, no version number,
no package manifest and no CHANGELOG in the repository, so there is no
downloadable release. There is also no deployed web application: the project
consists of two GitHub Actions workflows that run on GitHub-hosted runners.
The repository contains no license file.

According to the project's CLAUDE.md, both workflows run from the `main`
branch of this repository. The workflow files schedule the README workflow for
Mondays at 05:17 UTC and the portfolio workflow for Mondays at 06:47 UTC; both
can also be started manually from the Actions tab.

To run readme-autoupdate, a user puts the workflows on the default branch of a
repository they own, adds a `REPOS_TOKEN` personal access token secret and
either an `ANTHROPIC_API_KEY` or a `CLAUDE_CODE_OAUTH_TOKEN` secret, and then
starts a first manual run with `lookback_days` set to `0`. The `dry_run` input
shows the proposed changes in the run summary without pushing anything or
opening pull requests.

## External services and integrations

readme-autoupdate contacts the following external services, all from GitHub
Actions runners:

- GitHub REST API, through the GitHub CLI: lists the owner's repositories,
  checks for open pull requests, and opens or updates pull requests. Required.
- GitHub git hosting: clones repositories, pushes the `readme-autoupdate` and
  `portfolio-autoupdate` branches, and stores the hidden ref
  `refs/readme-autoupdate/reviewed` in each reviewed repository. Required.
- GitHub Actions, including the `actions/checkout` action: runs both
  workflows. Required.
- npm registry: the `@anthropic-ai/claude-code` package is installed at run
  time. Required.
- Anthropic Claude, through Claude Code: reviews code and edits the README or
  portfolio page. Required. Authenticated with either an Anthropic API key or
  a Claude subscription token; one of the two is needed. The default model is
  `claude-sonnet-5-5`, configurable with the `CLAUDE_MODEL` variable.

Authentication to GitHub uses a personal access token (`REPOS_TOKEN`), either
fine-grained or classic. There is no OAuth sign-in flow for end users.

readme-autoupdate does not connect to any MCP servers and does not expose one:
Claude runs with `--strict-mcp-config`, no MCP configuration, and only file
reading, searching and editing tools, with no shell or network tools. Apart
from installing Claude Code from npm, the workflow scripts contact only
GitHub.

## How AI was used in development

readme-autoupdate was built with AI assistance at every stage, under my
direction. I started with research, using AI to explore possible approaches and
tools. Based on that research I chose the build path and designed a roadmap and
phased build plan together with AI. I chose to have every change arrive as a
pull request so that I can review it, instead of letting the AI write whatever
it wants. Development started only after I approved the plan. Claude Code then
generated the code phase by phase, with each phase broken into many small parts
so every change stayed small and reviewable. Throughout development I directed
the work and tested each change manually. I configured Claude Code to always
explain the reasoning behind every change, and I read its full explanation for
each one. I never paste API keys, tokens or other secrets into any AI tool, and
the code I work on with AI contains no credentials.

## Known limitations

readme-autoupdate has the following limitations, as stated in its README and
workflow files:

- Only repositories owned by the user account are covered, not organization
  repositories the user created.
- If the repository holding the workflows is public, GitHub pauses scheduled
  workflows after 60 days without repository activity, and they must be
  re-enabled from the Actions tab.
- On the weekly schedule, only repositories pushed to in the last 8 days are
  considered; covering every repository requires a manual run with
  `lookback_days` set to `0`.
- Each reviewed repository is a separate Claude Code run, billed to the API
  key or counted against the Claude subscription.
- A code diff longer than 60,000 characters is not given to Claude; Claude
  receives only the list of changed files and opens files as needed.
- At most 256 repositories are processed in one run, because of GitHub's
  matrix limit (stated in a warning message in the README workflow).
- One portfolio run may spend at most the amount set in
  `PORTFOLIO_MAX_BUDGET_USD` (default 3 USD) on Claude.

The code contains no TODO or FIXME comments.
