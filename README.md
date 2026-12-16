<picture>
  <source media="(prefers-color-scheme: dark)" srcset=".github/assets/polyai-logo-on-dark.png">
  <img alt="PolyAI" src=".github/assets/polyai-logo-on-light.svg" width="540">
</picture>

# ADK Repo Template

[![CI](https://github.com/polyai/adk-repo-template/actions/workflows/ci.yml/badge.svg)](https://github.com/polyai/adk-repo-template/actions/workflows/ci.yml)
[![PolyAI ADK](https://img.shields.io/pypi/v/polyai-adk?label=PolyAI%20ADK)](https://github.com/polyai/adk)
[![Python 3.14](https://img.shields.io/badge/python-3.14-blue)](https://www.python.org/downloads/)
[![License: Apache 2.0](https://img.shields.io/badge/License-Apache_2.0-blue.svg)](LICENSE)
[![Ruff](https://img.shields.io/endpoint?url=https://raw.githubusercontent.com/astral-sh/ruff/main/assets/badge/v2.json)](https://github.com/astral-sh/ruff)
[![Develop with Claude Code](https://img.shields.io/badge/Develop%20with-Claude%20Code-DC9E63?logo=claude)](https://claude.ai/download)

Template repository for ADK-managed agent projects. Each project under `agents/` is a Dialog Studio project, managed with the [PolyAI ADK](https://github.com/polyai/adk). Pull requests push changes to Dialog Studio, and the merge queue, or a `/poly-merge` comment, merges them there. A sync workflow brings changes made in Dialog Studio back into the repo.

New to PolyAI? Sign up at [studio.poly.ai](https://studio.poly.ai) and start free.

**[Use this template](https://github.com/new?template_name=adk-repo-template&template_owner=polyai)** · **[Set up a new repo](SETUP.md)** · **[ADK documentation](https://polyai.github.io/adk/)**

- [How it works](#how-it-works): how changes move between git and Dialog Studio.
- [Getting started](#getting-started): set up your machine to work on projects in an existing repo.
- [Development workflow](#development-workflow): branches, pull requests, and trying changes in Dialog Studio.
- [Adding a project](#adding-a-project): bring a project the repo doesn't have yet.
- [Syncing from Dialog Studio](#syncing-from-dialog-studio): when the sync workflow runs.
- [Keeping up to date](#keeping-up-to-date): the ADK version and the template's workflows.
- [Troubleshooting](#troubleshooting): common failures and their fixes.
- [Setting up a new repo](SETUP.md): one-off setup for repo admins.

## How it works

```mermaid
sequenceDiagram
    box GitHub
        participant PR as Pull request
        participant Main as main
    end
    box Dialog Studio
        participant Branch as PR branch
        participant ASMain as main
    end
    PR->>Branch: CI pushes on every PR push
    Note over PR,ASMain: Merge queue or /poly-merge
    Branch->>ASMain: Deploy merges the branch and publishes
    PR->>Main: The PR is squashed onto main
    Note over Main,ASMain: Later, in Dialog Studio
    ASMain->>Main: Publish or rollback: Sync Projects commits the change
```

A pull request's changes go to a Dialog Studio branch with the same name as the git branch, where you can test them. The merge queue, or a `/poly-merge` comment in repos set up for it, merges that branch into Dialog Studio main, which publishes the project, and squashes the PR onto git `main`. Changes published in Dialog Studio come back to git `main` through the Sync Projects workflow.

```
agents/
  <account>/
    <project>/          # Dialog Studio project
.github/
  workflows/            # CI, deploy, sync, branch cleanup
  scripts/              # Shared shell + Python scripts for CI
```

See [CONTRIBUTING.md](CONTRIBUTING.md) for the full structure and for writing unit tests.

## Getting started

Requires Python 3.14+ and [uv](https://github.com/astral-sh/uv).

```bash
# Create and activate a virtual environment
uv venv --python=3.14 --seed
source .venv/bin/activate

# Install the ADK and dev tools
uv pip install -e ".[dev]"

# Install the git hooks
pre-commit install

# Sign in to Dialog Studio
poly setup
```

`poly setup` asks for your region, signs you in through the browser and saves an API key to `~/.poly/credentials.json`. It also offers shell completion and AI agent skills for your coding agent. When it asks **Set up a project?**, choose **Skip for now**: the projects you work on are already in the repo. To sign in without the other steps, run `poly login --region <region>` instead.

The project you work on is at `agents/<account>/<project>/`. Run `poly` commands from that directory.

The git hooks format each project you commit to with `.github/scripts/format-project.sh`, the same formatting a sync from Dialog Studio applies, then run the ruff and ty checks CI runs, plus a JSON syntax check. If the hook reformats files, the commit stops: to fix this, add the changes and commit. Ensure when you commit you use the virtual environment, as the hooks use its `poly` and `ruff`.

In VS Code, select the `.venv` interpreter: `Cmd+Shift+P` > **"Python: Select Interpreter"** > choose `.venv/bin/python`.

## Development workflow

### Making changes

1. Create a git branch. Then, from the project directory, switch the ADK to the Dialog Studio branch with the same name. This creates it from main if it doesn't exist yet, and keeps your files:

   ```bash
   poly branch switch "$(git branch --show-current)" --create --from main --keep-files
   ```

   The ADK tracks its Dialog Studio branch separately from git, so switching git branches doesn't move it. Run the same command after every `git switch`. `poly branch current` shows the branch the ADK is on.

2. Make your changes and commit them.
3. Open a PR. CI runs lint and tests, then pushes your changes to the Dialog Studio branch.
4. Merge through the merge queue, or comment `/poly-merge` if the repo uses it (see [Merge queue or `/poly-merge`](SETUP.md#merge-queue-or-poly-merge)). Either way, the PR merged into `main` is linted, tested and deployed: its Dialog Studio branch merges into Dialog Studio main, which publishes the project, then the PR is squashed onto `main`.

### Trying changes in Dialog Studio

CI pushes to the Dialog Studio branch on every PR push. To try a change before pushing to GitHub, run these from the project directory, on the Dialog Studio branch that matches your git branch:

```bash
# Push to the Dialog Studio branch
poly push

# Pull from Dialog Studio
poly pull

# Chat with the agent on your Dialog Studio branch, pushing local changes first
poly chat --push

# Call the agent with your microphone and speaker (needs a non-main branch)
poly call --push
```

> [!NOTE]
> `poly push` sends your local project files to the Dialog Studio branch. It is not a git push.

`poly chat` talks to the last pushed state of your Dialog Studio branch, and `--environment` picks another environment instead. `poly call` only reaches a branch's draft build, not main. Its audio dependencies come with the `dev` extras. See the ADK docs for [`poly chat`](https://polyai.github.io/adk/reference/cli/chat/), [`poly call`](https://polyai.github.io/adk/reference/cli/call/), [testing](https://polyai.github.io/adk/development/testing/) and the [full CLI reference](https://polyai.github.io/adk/reference/cli/).

### Lint and test

The git hooks and CI run these for you. To run them yourself, from the repo root:

```bash
# Run tests for a project
pytest agents/<account>/<project>/

# Lint
ruff check agents/<account>/<project>/
ruff format --check agents/<account>/<project>/
```

## Adding a project

Only for a project that isn't in `agents/` yet. From the repo root:

```bash
poly init --base-path agents
```

`poly init` asks you to pick the region, account and project. To skip the questions, pass them with `--region <region> --account_id <account> --project_id <project>`. It pulls the project into `agents/<account>/<project>/`.

Before committing, run the git hooks: they format the project exactly as a sync from Dialog Studio would, so CI and the merge queue's sync check accept it. The hooks only see files git knows about, so stage the project first:

```bash
git add agents/<account>/<project>
pre-commit run --all-files
git add agents/<account>/<project>
```

Then commit it on a branch and open a PR. CI finds projects by their `project.yaml`, so nothing else needs registering. Once it's merged, [set up the sync webhook](SETUP.md#5-dialog-studio-webhooks) for the project.

## Syncing from Dialog Studio

The **Sync Projects** workflow pulls the latest state from Dialog Studio into the repo and pushes it to `main`. It runs:

- when Dialog Studio sends a dispatch after a publish or rollback (see [Dialog Studio webhooks](SETUP.md#5-dialog-studio-webhooks))
- nightly at 03:00 UTC
- when the ADK version in `pyproject.toml` changes
- manually, from the Actions tab

It shares the projects across a runner per 40, up to 16, and commits and pushes each project as soon as it is pulled. The run's **Summary** lists every project's result: failed with the error, committed with the commit, left for the next sync (because the project changed on the branch while it was being pulled), and how many were unchanged.

> [!NOTE]
> A merge can't overwrite changes made in Dialog Studio that haven't been synced yet. Before merging, Deploy or `/poly-merge` checks that Dialog Studio main matches git `main`, and fails the PR with `DS branch main is not in sync with git main` if a sync would change anything. Run Sync Projects for the project, then re-queue the PR or comment `/poly-merge` again. The webhook keeps the repo in sync, so this rarely happens.

## Keeping up to date

### Updating the ADK version

1. Check the [ADK releases](https://github.com/polyai/adk/releases) for changelogs and breaking changes.
2. Update the version in `pyproject.toml`.
3. Run `uv pip install -e ".[dev]"` locally to check it installs.
4. Open a PR. Once it merges, Sync Projects re-syncs every project with the new ADK version.

### Syncing infrastructure from the template

Repos made from this template pick up workflow and hook changes from it with:

```bash
.github/scripts/sync-from-template.sh            # preview
.github/scripts/sync-from-template.sh --apply    # apply and commit
```

This syncs `.github/workflows/`, `.github/scripts/`, `.github/assets/` and `.pre-commit-config.yaml`.

## Troubleshooting

| Symptom | Cause |
| ------- | ----- |
| `poly push` or `poly chat` uses the wrong Dialog Studio branch | The ADK's branch doesn't follow git. Run `poly branch switch "$(git branch --show-current)" --create --from main --keep-files` (see [Making changes](#making-changes)). |
| CI fails ruff or prettier on a newly added project | It was committed straight after `poly init`. Format it with the hooks as in [Adding a project](#adding-a-project). |
| A PR fails in the merge queue or `/poly-merge` with `DS branch main is not in sync with git main` | Dialog Studio has changes the repo doesn't. Run Sync Projects for the project, then re-queue or comment `/poly-merge` again. To merge anyway and overwrite the Dialog Studio changes, add the `skip-as-sync-check` label first. |
| `/poly-merge` does nothing | The repo variable `DEPLOY_MODE` isn't `command`, or the comment isn't exactly `/poly-merge`. |
| A PR waits for `poly/deploy` | It changes a project: comment `/poly-merge`. If the check is missing, the PR was last pushed before `/poly-merge` was set up: push a commit. |
| Publishing starts no run | GitHub rejected the dispatch, usually because the token can't see the repo (its resource owner isn't the organisation, or the repo isn't selected) or the secret is missing, misnamed, or lacks the `Bearer ` prefix or project access. See [Dialog Studio webhooks](SETUP.md#5-dialog-studio-webhooks). |
| Sync Projects fails at the GitHub App token step with `Invalid keyData` | `GH_APP_PRIVATE_KEY` isn't a valid key. Set it from the `.pem` file (see [GitHub App](SETUP.md#2-github-app)). |
| A run fails with `Branch "<name>" is not allowed to deploy to sync-app due to environment protection rules` | Jobs that use the GitHub App only run from `main`. Run Sync Projects manually from `main`, and check the `sync-app` environment allows `main` (see [GitHub App](SETUP.md#2-github-app)). |
| Sync Projects fails at find-projects with `No projects found matching filters` | No project on `main` has the account or project ID it was given. The project isn't on `main` yet, or the ID from the dispatch or the manual run doesn't match its `project.yaml`. The log prints the IDs it looked for. |

## License

Apache License 2.0. See [LICENSE](LICENSE).
