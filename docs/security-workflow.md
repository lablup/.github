# Security checks workflow

Reusable workflow `.github/workflows/security.yml`: secret scan, workflow lint and dependency vulnerability checks.

## Usage

```yaml
# .github/workflows/security.yml in the calling repository
name: Security

on:
  pull_request:

permissions:
  contents: read

jobs:
  security:
    uses: lablup/.github/.github/workflows/security.yml@<commit SHA>
    permissions:
      contents: read
    # with:
    #   deps: false
    # secrets:
    #   go-private-token: ${{ secrets.GO_PRIVATE_TOKEN }}
```

Pin the workflow to a commit SHA of `lablup/.github`.

### Required status check

Require only one check: `<calling job id> / result` (`security / result` in the example above). The `result` job fails when `changes` or any other job failed or was cancelled. Do not require the individual jobs: a skipped job counts as passed, and a job that did not run because `changes` failed would be skipped silently.

Do not put a `paths:` filter on the caller's `pull_request` trigger. When the workflow does not start, the required check stays at "Expected" and blocks the PR. The `changes` job already skips what a PR does not touch.

### Adoption

Before making the check required, run it once on a branch and handle the existing findings:

- `workflow-lint`: add `zizmor.yml` (or `.github/zizmor.yml`) with an ignore list for known findings, or fix them. The config is read from the base branch of a PR, so merge it first.
- `go-vuln`: govulncheck reports vulnerabilities that already exist, not only new ones. A PR that changes `go.mod` or `go.sum` fails until they are fixed. Use `go-vuln: false` or `exclude-paths` until then.
- `secrets`: a base-branch `.gitleaks.toml` or `.gitleaksignore` handles known false positives (see below).

## Events

| Event | Range | Notes |
|---|---|---|
| `pull_request` | PR base to head | |
| `merge_group` | `merge_group.base_sha` to `head_sha` | |
| `push` | `before` to `after` | A new branch, or a `before` that is not in the clone, compares against `origin/<default branch>` |
| `workflow_dispatch`, `schedule` | none | Every enabled job runs on the whole tree. `secrets` scans the full history. `deps` fails on any vulnerability in the lockfiles |
| `pull_request_target` and other pull request events (`pull_request_review`, ...) | | Rejected. They would run with the base repository's secrets next to PR content |

If base and head are the same commit (for example a force push to the default branch), the run falls back to the full checks like `workflow_dispatch`.

## Jobs

A `changes` job runs first. It diffs base and head and decides which jobs run. `secrets` runs on every event.

| Job | Runs when | Fails when |
|---|---|---|
| `secrets` | always | gitleaks finds a secret in the range. Output is redacted |
| `workflow-lint` | `.github/**` changed | zizmor reports a finding of medium severity or higher |
| `deps` | a lockfile changed | head has a vulnerability (lockfile, package, ID) that base does not (osv-scanner) |
| `go-vuln` | `go.mod` or `go.sum` changed | govulncheck reports a vulnerability, run in each directory with a `go.mod` |
| `rust-advisory` | `Cargo.lock` changed | cargo-audit reports a vulnerability |
| `js-audit` | npm, pnpm or yarn (classic) lockfile changed | audit reports a high or critical advisory. Yarn Berry and Bun lockfiles are skipped with a warning (`deps` covers them) |
| `result` | always | `changes` did not succeed, or any job failed or was cancelled |

Auto-detected lockfiles for `deps`: `package-lock.json`, `npm-shrinkwrap.json`, `yarn.lock`, `pnpm-lock.yaml`, `bun.lock`, `go.mod`, `Cargo.lock`, `poetry.lock`, `uv.lock`, `Pipfile.lock`, `pdm.lock`, `Gemfile.lock`, `composer.lock`, `requirements.txt`.

## Inputs

| Input | Type | Default | Description |
|---|---|---|---|
| `secrets` | boolean | `true` | Run the `secrets` job |
| `workflow-lint` | boolean | `true` | Run the `workflow-lint` job |
| `deps` | boolean | `true` | Run the `deps` job |
| `go-vuln` | boolean | `true` | Run the `go-vuln` job |
| `rust-advisory` | boolean | `false` | Run the `rust-advisory` job |
| `js-audit` | boolean | `false` | Run the `js-audit` job |
| `lockfiles` | string | empty | Newline or comma separated lockfile paths for `deps`. Empty means auto-detect |
| `exclude-paths` | string | empty | Newline or comma separated path prefixes skipped by every job (secret scan allowlist, lockfile and `go.mod` filters) |
| `go-private` | string | `github.com/lablup/*` | `GOPRIVATE` and `GONOSUMDB` pattern, applied when `go-private-token` is set |
| `runs-on` | string | `ubuntu-latest` | Runner label. Ubuntu x64 only: the `changes` job fails on other architectures. The jobs expect `git`, `curl`, `jq` (checked) and Node.js (for `js-audit`). Changed paths must be valid UTF-8 |

| Secret | Required | Description |
|---|---|---|
| `go-private-token` | no | Token that can read private Go modules. Without it `go-vuln` cannot download private modules; set `go-vuln: false` for those repositories |

## Repositories with their own dependency check

Turn the job off:

```yaml
    with:
      deps: false
```

## False positives

Ignore rules are read from the base of a pull request, so a PR cannot silence its own findings. A change to these files takes effect after it is merged. Protect them with CODEOWNERS.

- Secrets: `.gitleaks.toml` and `.gitleaksignore` at the repository root. Use `exclude-paths` for whole directories. A `gitleaks:allow` comment on the line of a secret still hides it, so review such comments.
- Workflow lint: `zizmor.yml` or `.github/zizmor.yml`. An inline `# zizmor: ignore[<rule>]` comment inside a PR's workflow still applies, so review such comments. See <https://docs.zizmor.sh/configuration/>.
- Dependencies: `osv-scanner.toml` (`[[IgnoredVulns]]`), taken from base. govulncheck has no ignore file; use `exclude-paths` for a module.
- Rust: `.cargo/audit.toml`, taken from base.

## Tool versions

Every `uses:` action is pinned to a commit SHA. Every downloaded CLI is pinned to a version and a sha256: gitleaks, zizmor, osv-scanner, cargo-audit, pnpm and yarn. govulncheck is the exception: it has no release binaries, so it is installed with `go install` at a pinned version and verified by the Go checksum database. To update a tool, change the version and sha256 together in `security.yml`.

`js-audit` copies each lockfile and its `package.json` (without the `pnpm` section) into a fresh directory and audits there, so `.npmrc`, `.yarnrc`, `pnpm-workspace.yaml` and `.pnpmfile.cjs` of the PR are not read. It also ignores user npm config and Yarn's `yarnPath`, and pins the registry on the command line. pnpm workspaces are audited from the lockfile and root `package.json` only.

Private Go modules: the `go-private-token` secret reaches git only through the environment of the govulncheck step (`GIT_CONFIG_*`), not a config file.
