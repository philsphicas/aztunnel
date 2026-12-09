# Releases

## Weekly maintenance releases

**Approve the weekly workflow when you want to publish.** Every Tuesday at
16:17 UTC, **Prepare Maintenance Release** selects the current `main` commit,
requires its newest push-to-main CI run to have succeeded, and proposes the next
patch version. In the workflow run, review the version and source comparison,
then click **Review deployments** and approve `stable-release`.

Approval creates an immutable version tag on that exact commit. **Stable Release**
then builds and tests it, publishes the binaries and container images, and creates
the GitHub release with generated release notes. Changes merged while approval
is pending are not silently included; cancel and start a new run to include them.
The approved job also runs its tagging script from that exact source revision,
refreshing remote `main` and stable tags before checking ancestry and creating a tag.
Development releases continue independently after successful `main` builds.

Each approved week gets a new version even without source changes. Both stable
and development builds pull fresh container bases, disable the build cache, and
upgrade Azure Linux runtime packages.
This picks up merged dependency updates and available container security fixes
without maintaining a separate package inventory or guessing whether a rebuild
is worthwhile. It does not guarantee that every vulnerability has an upstream fix.

There are no release PRs, release-request JSON files, commit-message classifiers,
or separate approval workflows. The release does not infer semantic versioning:
review the included changes before approving the proposed patch.

## Urgent releases and version changes

Run **Actions > Prepare Maintenance Release > Run workflow** on `main` at any time.
The default is `patch`; choose `minor` or `major` when the changes require it.
The same approval applies. Reject or cancel an incorrect pending proposal and
start a new run with the desired bump.

Only one maintenance run proceeds at a time. A tag awaiting publication blocks
another release. If another stable release advances the baseline while approval
is pending, the old proposal fails rather than publishing an outdated version.

## Go updates

The `go` directive in `go.work` and every `go.mod` names the exact Go release,
with no `toolchain` lines, and nothing else stores a Go version. CI installs it
with setup-go. `make docker*` and the release workflow pass it to the
Dockerfiles as `GO_VERSION`, so every image is built with
`golang:<version>-<variant>` or Microsoft's
`golang:<version>-azurelinux3.0`. A plain `docker build` of `Dockerfile` or
`mockrelay/Dockerfile` uses `golang:1-bookworm`; `Dockerfile.azurelinux3` has
no default, so build it with `make docker-azurelinux3`.

The daily **Update Go** workflow runs `scripts/update-go.sh`, which moves every
`go` directive to the newest Go release once the upstream `golang` images for
it are published, bumps every module that `govulncheck` reports with a fixed
version, and opens the result as an auto-merging pull request on
`automation/update-go`. A Go security release and a matching
`golang.org/x/...` fix therefore land together. The same workflow opens
`automation/update-golangci-lint` for `.golangci-version`; major versions wait
for review.

Microsoft usually publishes its Go image a few days after a Go release. Until
then the non-required `container-azurelinux3` job fails; updates still merge,
but development and maintenance releases pause because they require a green CI
run on `main`. Rerun that run (or push anything) once the image is published.

## Runner compatibility checks

The **Release Smoke** workflow runs on release-workflow and container-build
pull requests, or by manual dispatch. It uses the production packaging action
for all five binary targets and the shared six-image release matrix for
amd64/arm64 builds with QEMU. Binary bundles and OCI image archives are uploaded
as one-day Actions artifacts. It does not push images, create tags, or publish
GitHub releases; registry promotion and publication rollback are not exercised.

For additional runner validation on a branch, manually dispatch **E2E Janitor**
with `dry-run` set to `true` and **Perf (PR, opt-in)**. Do not run release tagging
or updater workflows merely to test runner compatibility: they can modify
repository or registry state.

## Setup

The `stable-release` GitHub environment must require maintainer approval and
allow deployments only from the `main` branch. In this repository it is configured
with `philsphicas` as the required reviewer and administrator bypass disabled.
Self-review is allowed so the maintainer can approve manually dispatched runs.
Keep this protection in place: an environment name in YAML alone does not
require approval. Forks must configure equivalent protection before enabling
the schedule.

The tag job uses the existing `GH_AUTOMATION_TOKEN` repository secret. It needs
repository access with Contents and Workflows read/write (tags can contain workflow
changes), plus Actions read to verify CI. The same credential is also used by
Dependabot and Go updater automation, which need Pull requests read/write.
Do not substitute `GITHUB_TOKEN` for tag creation or Dependabot auto-merges:
those writes would not trigger the downstream workflows.
Ensure the credential is available to Dependabot-triggered workflows; where
Dependabot secrets are used, configure `GH_AUTOMATION_TOKEN` there too.

Public repositories also need an active Actions event policy explicitly allowing
`pull_request_target` for `.github/workflows/dependabot-auto-merge.yml`. Scope the
policy to that exact workflow path and restrict its allowed actors to
`dependabot[bot]` (Bot ID `49699333`); leave other workflows under the default
protections. The workflow only reads metadata, approves eligible updates, and
enables auto-merge. It must not check out or execute pull request code.
See [GitHub's default event policy](https://docs.github.com/en/actions/reference/security/securely-using-pull_request_target#default-policy-for-pull_request_target).

## Recovery and publication safety

If preparation reports missing, pending, or failed CI, wait for successful
push-to-main CI on the source and rerun preparation. Successful PR checks alone
are not sufficient. For a historical Dependabot merge made with `GITHUB_TOKEN`,
merge the automation fix normally, wait for CI on the new `main` tip, then start
preparation again; rerunning preparation cannot create the missing CI run.

If tagging fails transiently, such as an API or fetch error, rerun the failed job.
If it reports a changed published baseline, another pending stable tag, or a source
that is no longer an ancestor of `main`, the proposal is stale: rerunning fails the
same way, so start a new preparation run instead.
If the version tag already exists, follow or rerun **Stable Release** instead.
Tags are never moved, and published stable versions are never overwritten.
Publication retries reuse existing container candidates and exact-version image
digests; they do not rebuild an already-published version with different contents.
Container refreshes always receive a new version.

Direct `vMAJOR.MINOR.PATCH` tag pushes remain an intentional maintainer escape
hatch and bypass the weekly environment approval. The stable workflow still
validates main ancestry, builds, and tests the tagged commit. Version components
must have no leading zeros and must be safe integers (at most `9007199254740991`).
Cancel a pending maintenance run before pushing a release tag manually: direct
pushes do not participate in the maintenance workflow's concurrency lock.

When migrating from the old process, cancel any pending old maintenance runs and
close obsolete `automation/maintenance-release` PRs rather than merging them.
The old request file no longer controls publication.

## Certificate trust and security refreshes

For an urgent container refresh without source changes, run **Actions >
Development Release > Run workflow** on `main`. It requires the newest
push-to-main CI run for that exact source to have succeeded, rebuilds without
cached layers, and retains the normal freshness and publication safeguards.
It does not create a stable release. Use **Prepare Maintenance Release** for
the separately approved stable patch release.

Every container build runs the offline `internal/trustcheck` suite with its
runtime CA bundle and executable, on each target architecture. Only the checked
executable enters the final image; the test executable and fixtures do not.
Release bundles run the same Go verification tests and check that the packaged
executable uses that toolchain, including cross-compiled binaries.

The eMudhra regression fixtures cover fourteen published TLS chains, including
Sectigo cross-signs and the two non-CT chains. Tests deliberately trust the
affected roots to verify Go's compromised-key blocklist, independently of OS
updates. A separate bundle inspection rejects the affected root and TLS
intermediate keys so patched Go cannot hide an unsafe bundle from non-Go
programs. Positive controls require a valid synthetic TLS chain and continued
trust in ISRG Root X1. Fixtures are public certificates only, checked offline
at a fixed time so expiry cannot produce a false pass.

If a container fails this gate, update its distribution's CA packages or wait
for a refreshed builder image; do not disable certificate verification. Stable
candidate retries reuse existing digests rather than rebuilding an immutable
version, so an already-built unsafe candidate must not be promoted.

After publication, replace installed binaries and recreate containers with the
new versions or digests. Rebuilding does not update running containers. Update
host trust stores and external authentication tools such as Azure CLI separately;
aztunnel's Go verifier does not protect those processes.
