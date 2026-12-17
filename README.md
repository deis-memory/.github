# deis-memory/.github

Shared GitHub Actions workflows for repositories in the deis-memory organization.

## Reusable workflows

- `.github/workflows/repo-issue-project.yml`: adds an issue to an organization project board.

Call it from a repository like this (the templates `etl-template` and `reviewer-template` already include this file):

```yaml
jobs:
  call-add-to-project:
    uses: deis-memory/.github/.github/workflows/repo-issue-project.yml@main
    secrets: inherit
    with:
      projectnum: "1"
```

## Setup

- Organization secret `DEIS_PROJECT_TOKEN`: a fine-grained personal access token with organization Projects read and write access, shared with all repositories.
- This repository's Actions access setting must allow repositories in the organization to use its workflows.
