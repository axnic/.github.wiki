# axnic/.github - central CI

This repository hosts the **reusable GitHub Actions workflows** shared by the repositories of the
axnic organisation, and this wiki, which documents them. The wiki is generated from the `docs/`
directory of the repository by [wiki.publish](wiki.publish): do not edit it in the GitHub UI.

## How it fits together

| Where                        | What                                                                                                                                                                                                      |
| ---------------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `axnic/.github` (this repo)  | The reusable workflows (`on: workflow_call` only, no business trigger), the E2E caller template, the release scripts and prompt, and this documentation.                                                  |
| `axnic/.github-private`      | Terraform (HCP Terraform workspace `Github`). Its `workflows` module **generates the caller workflow** of each repository, per group, and checks that the mise tasks the groups require exist.             |
| Each application repository  | Its own `ci:*` mise tasks (see [Mise-Tasks](Mise-Tasks)) and its `.rtunk/` configuration. It holds no hand-written workflow for what a group already covers.                                          |

A caller is a short workflow file written to the repository's default branch by Terraform. It
declares the triggers, grants the permissions, and calls one central workflow:

```yaml
jobs:
  qa:
    # Intentionally not pinned: follows the latest axnic/.github (owner-controlled repo).
    uses: axnic/.github/.github/workflows/core.qa.yaml@main
    secrets: inherit
    permissions:
      contents: read
```

Callers must not be edited by hand: the next Terraform apply overwrites them. To change what a
repository runs, change its Terraform configuration ([Adding-A-Repo](Adding-A-Repo)). The same
repository also contains hand-written callers for its own CI (see [Conventions](Conventions)).

## Pages

General:

*   [Conventions](Conventions): file naming, house style, why callers follow `@main`, security rules,
    commit conventions.
*   [Mise-Tasks](Mise-Tasks): the mise tasks a repository must define, and which workflow needs which.
*   [Releases](Releases): the two-stage release, recovery, verification of the artifacts.
*   [Adding-A-Repo](Adding-A-Repo): enabling groups for a repository in Terraform, and the manual prerequisites.

Workflows, by group:

| Group      | Workflows                                                                                                                              |
| ---------- | -------------------------------------------------------------------------------------------------------------------------------------- |
| `core`     | [core.qa](core.qa), [core.review](core.review), [core.scan](core.scan), [core.deps](core.deps)                             |
| `issues`   | [issues.stale](issues.stale) (opt-in)                                                                                               |
| `go`       | [go.test](go.test), [go.publish](go.publish)                                                                                     |
| `release`  | [release.prepare](release.prepare)                                                                                                  |
| `pulumi`   | [pulumi.publish](pulumi.publish), [pulumi.codegen](pulumi.codegen) (the `pulumi` group includes `go`)                            |
| `security` | [security.audit](security.audit)                                                                                                    |
| `oss`      | [oss.scorecard](oss.scorecard), [oss.welcome](oss.welcome) (opt-in, public repositories)                                         |
| `e2e`      | [e2e.run](e2e.run), [e2e.sync](e2e.sync)                                                                                         |
| `wiki`     | [wiki.publish](wiki.publish)                                                                                                        |

Each page documents what the workflow file declares today (inputs, secrets, permissions): the
banner at the top of every workflow file is the reference if a page ever lags behind.
