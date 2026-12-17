# Agent Instructions

Before starting any task in this repository:

1. Run `make agents/sync`. It writes the shared Plus3 IT instructions for this repository's tardigrade-ci version to `.agents/plus3it/AGENTS.md`.
2. Read `.agents/plus3it/AGENTS.md` and follow it together with this file. If the sync fails, tell the user, and don't guess the conventions.

These rules always apply, even without the shared instructions:

- Don't push, open pull requests, publish releases, or apply infrastructure changes unless the user asks. List those steps for a person in your final report.
- Don't edit files under `.agents/plus3it/`; they are generated and overwritten by the sync.

@.agents/plus3it/AGENTS.md


## Repository-specific

### Purpose

This repository holds shared Windows helper code: a PowerShell module (`P3Utils`) and two small scripts. The README has only a title, so the files are the only description of what it does.

The module defines the global functions `Invoke-RetryCommand`, `Test-RetryNetConnection`, `Edit-AclIdentityReference`, `Get-File`, and `New-RepeatingTask`. The repository contains no tests and no code that calls the module or the scripts.

### Checks you can run

- `make lint`, the tardigrade-ci lint targets.

### Files

- `psmodules/P3Utils/P3Utils.psm1` — the module code
- `psmodules/P3Utils/P3Utils.psd1` — the module manifest
- `scripts/logit.cmd` — Windows batch wrapper that runs the command in its arguments and prints start and end times and the exit code
- `scripts/unzip-archive.ps1` — extracts the zip file given by `-Source` into the directory given by `-Destination`
- `Dockerfile` — only pins the tardigrade-ci version (`FROM plus3it/tardigrade-ci:<version>`); it builds nothing else

### Testing

There are no tests. Run `make lint`; it runs the same lint targets as CI.

### CI/CD

- `.github/workflows/lint.yml` runs on every pull request. It calls the reusable `lint.yml` in `plus3it/actions-workflows`, which runs `make docker/run target=lint` and actionlint.
- `.github/workflows/release.yml` creates a GitHub release. See Releases.

### Releases

`.bumpversion.cfg` sets `commit = True` and `tag = False`, and lists no extra version files. `make bumpversion/<part>` therefore creates a commit and no tag. Its commit message is `Bumps version to {new_version}`.

`.github/workflows/release.yml` runs on `workflow_dispatch` and on a push to `main` or `master` that changes `.bumpversion.cfg`. It calls the reusable `release.yml` in `plus3it/actions-workflows` with `mockstacktest-enable: false`, using the `GH_RELEASES_TOKEN` secret.

`CHANGELOG.md` has one entry, `### 0.0.0`, with `**Commit Delta**`, `**Released**`, and `**Summary**` fields. Match that layout for a new entry.
