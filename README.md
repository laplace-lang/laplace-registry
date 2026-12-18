# laplace-registry

The package index of [laplace](https://github.com/laplace-lang/laplace). A
list of names: each `packages/<name>.toml` points at a package's own git
repository and records every published version (tag, commit, checksum). No
source code lives here. Rules: [POLICY.md](POLICY.md). The index's
metadata is MIT-licensed ([LICENSE](LICENSE)), so it can be mirrored freely;
each package keeps its own license, recorded in its entry.

## Using packages

```console
$ laplace search spline
$ laplace info splines
$ laplace add splines
```

## Registering a name

Open the **Register a package** issue (`laplace publish` prints a link with
the form already filled in). A maintainer reviews the package and its tests,
then comments `/approve`; a bot opens the pull request adding the name. The
name starts with no versions.

## Publishing a version

From the package's repository, after `laplace release`:

```console
$ laplace publish
```

It checks everything CI will check, runs the tests, and opens a pull request
here. A pull request from an owner that passes is merged automatically.

## Yanking

```console
$ laplace yank stats@1.2.0          # withdraw from new resolutions
$ laplace yank --undo stats@1.2.0   # restore
```

Nothing is deleted: projects that lock a yanked version keep it.

## Transferring a name

Owners add or remove owners with a pull request editing `owners`; a
maintainer approves it. For an abandoned name, open the **Transfer or report
a name** issue (see POLICY.md).

## For maintainers

- `MAINTAINERS` lists who may `/approve`; `CODEOWNERS` must agree with it.
- `reserved-names.txt` and `spdx-ids.txt` are maintained by hand.
- Every pull request runs `laplace registry check` (`.github/workflows/check.yml`),
  pinned to a compiler release. A new pin goes in `check.yml`, `approve.yml`
  and `warm-cache.yml` together. Exit 0 merges, 3 labels `needs-maintainer`,
  1 fails.
- Set up before opening the index:
  - the labels `registration`, `transfer`, `report` and `needs-maintainer`;
  - a `REGISTRY_BOT_TOKEN` secret, so the pull requests `approve.yml`
    opens trigger `check.yml` (GitHub never runs workflows for pull
    requests opened with the default token). A GitHub App token, or a
    fine-grained personal access token whose resource owner is the
    organization, limited to this repository, with **Read and write** on
    Contents (the push), Issues (the comments) and Pull requests. Missing
    Contents shows up as `Permission to ... denied to <you>` (403) on the
    push, and `approve.yml` says so on the issue;
  - an **Actions policy that allows `pull_request_target`** (Settings ->
    Actions -> Policies -> New policy: enforcement active, targeting the
    workflow `.github/workflows/check.yml`, allowed events including
    `pull_request_target`). GitHub blocks that event on public
    repositories by default, and without the policy every pull request
    shows `check` as a *startup failure* that never ran. Close and reopen a
    pull request to re-run `check` once the policy exists. `check.yml` is
    written to be safe under that event: the job that reads the pull
    request runs nothing from it and has a read-only token;
  - one run of the `warm-cache` workflow (Actions -> warm-cache -> Run
    workflow). It builds CmdStan and laplace-sample and saves them in the
    Actions cache; `check.yml` only restores them, since its read-only
    token cannot save. It re-runs on its own every few days and whenever
    a workflow changes on `main`;
  - branch protection on `main` that lets the `check` workflow merge (no
    required human review for package files; CODEOWNERS still guards the
    policy files).
