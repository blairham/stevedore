# AGENTS.md

Guidance for AI coding agents (Claude Code, Cursor, Copilot, Codex, OpenCode, …)
working in this repository. This is the **cross-tool single source of truth** —
`CLAUDE.md` imports it, so keep durable project context here, not there.

`README.md` is the front door — the pitch, install, quick start, and an index.
The user-facing reference lives in `docs/` (configuration, CLI, versioning,
supply chain, monorepos, CI, comparison, stability). This file covers what
neither does: the internal layout and the conventions you'd otherwise
reconstruct by reading a dozen files.

`examples/` is documentation people copy rather than read, so it is checked like
code — the `examples` CI job resolves every example config with the real binary.
Changing config behavior means updating the examples in the same PR.

`docs/announcement.md` is the launch playbook — the positioning, the honest
state of every claim, and what we will not claim. Keep its "Honest state" table
current when adoption or platform support changes; it is the thing that stops a
post from overclaiming.

## Project Overview

stevedore is a CLI that releases Docker/OCI images the way GoReleaser releases
binaries: from one declarative `.stevedore.yaml` it builds multi-arch images,
tags them from git or a registry, pushes to one or more repos, **gates on a
vulnerability scan and a smoke test**, signs with cosign, generates an SBOM,
emits SLSA provenance, writes a changelog, and cuts a GitHub release.

Design principle: **orchestrate, don't reimplement.** stevedore shells out to
`docker buildx`, `cosign`, `syft`, `grype`/`trivy`, `crane`, `aws`, and `gh`
rather than embedding them — which keeps the binary tiny and lets users pin tool
versions. Everything is verified up front by a preflight check (`stevedore
doctor`).

## Quick Reference

Prefer `make` — run `make help` to list targets.

```sh
make build     # go build ./...
make test      # go test -race ./...
make vet       # go vet ./...
make check     # vet + race tests + build (lint is the commit hook's job)
make fmt       # go tool gofumpt -w .
make tidy      # go mod tidy  (after changing deps)
```

External tools are only needed to actually *run* a release locally (not to build
or test stevedore itself): `docker`+`buildx`, `git`, `cosign`, `syft`,
`grype`/`trivy`, `crane`, `aws`, `gh`. `stevedore doctor` reports which are
missing for a given config.

## Project Structure

Standard Go layout: `main.go` → `cmd/` (cobra CLI) → `internal/` (the logic).

| Package | Purpose |
|---------|---------|
| `cmd` | cobra commands: release, merge, publish, plan, build, check, verify, promote, doctor, init, schema |
| `internal/config` | `.stevedore.yaml` schema, load, defaults, validation |
| `internal/pipeline` | orchestrates the whole release; the integration layer |
| `internal/builder` | `docker buildx` build/push (multi-arch, provenance, cache) |
| `internal/run` | external-command runner (dry-run + verbose aware) |
| `internal/gitinfo` | git-derived version/tag/commit/branch |
| `internal/tmpl` | Go-template rendering of tags/labels/build-args |
| `internal/versioner` | version strategies: git/registry/ecr/static/env/command |
| `internal/scanner` | grype/trivy vulnerability scan gate |
| `internal/tester` | post-build smoke-test gate (`docker run`) |
| `internal/signer` | cosign sign + SBOM attestation |
| `internal/sbom` | syft SBOM generation |
| `internal/sbomdiff` | dependency diff between two SBOMs |
| `internal/verifier` | verify a pushed image's signature/attestation/provenance |
| `internal/promote` | `stevedore promote` — copy a released digest to other tags/repos (oras + crane), verified |
| `internal/conventional` | Conventional Commits parsing + bump selection (shared by changelog and `bump: auto`) |
| `internal/semver` | the one semver parser/orderer/bumper |
| `internal/changelog` | conventional-commit changelog |
| `internal/changed` | git-diff change detection + glob matching |
| `internal/fingerprint` | content-hash change detection (`--only-changed`) |
| `internal/projgraph` | .NET `.csproj` dependency-graph resolver |
| `internal/publish` | GitHub release (`gh`) + Slack/Discord announce + notify webhook |
| `internal/summary` | JSON + GitHub-step-summary release report |
| `internal/preflight` | verify required external tools are installed |
| `internal/scaffold` | `stevedore init` — scan Dockerfiles |
| `internal/importer` | import from a goreleaser, docker-bake, or per-service manifest config |
| `internal/jsonschema` | JSON Schema of the config, from the Go structs |

## Code Conventions

- **Every external command goes through `internal/run`** so dry-run and verbose
  are honored uniformly. Don't call `exec.Command` directly in pipeline logic.
- **Pure logic is unit-tested; shell-out paths are thin.** Parsers, matchers,
  version bumps, and renderers have table tests; the `docker`/`cosign`/etc.
  invocations are kept small.
- **Config is validated strictly** — unknown YAML fields are rejected
  (`KnownFields(true)`), so typos fail fast.
- **Templates use `missingkey=error`** — referencing an undefined field is an
  error, never a silent empty string.
- Keep the binary dependency-light; think twice before adding a module.
- **Formatter is gofumpt**, pinned in `go.mod`'s `tool` block and run as
  `go tool gofumpt`. At commit time formatting is applied by the
  `golangci-lint-fmt` hook, which runs every formatter in `.golangci.yml`
  (gofumpt AND goimports) — a superset of what `make fmt` does.

## Architecture — the release pipeline

`internal/pipeline` runs the stages in this order, so a bad image is never signed
or tagged:

```
build + push by digest (+ provenance) → scan (gate) → smoke test (gate) → sign
      → SBOM + attest → tag → changelog (+ dependency diff) → GitHub release
      → announce → summary
```

The build is pushed untagged (`push-by-digest`, to every repository at once)
and every stage up to signing works on `repo@digest`; `applyTags` then points
each repository's tags at that digest with `imagetools create
--prefer-index=false` (a carbon copy — without the flag buildx wraps a
single-platform manifest in a new index and the tag would name a different,
unsigned digest). `--no-push` builds validate-only and skips everything after.

The version feeding the tags is resolved first (`internal/versioner`); under the
`registry`/`ecr` strategies each image is versioned independently from its own
repo. Change detection (`--only-changed` / `--changed-since`) can skip images
whose scoped paths didn't change, using per-image globs or the `.csproj` graph;
an image with neither is scoped to its build context minus its dockerignore
(`internal/changed/scope.go`, Docker's own `moby/patternmatcher`).

Split mode spreads the build across native-arch CI runners: `release --split
<platform>` legs push untagged by digest (recorded under `dist/digests/`), and
`stevedore merge` assembles one manifest list per repository — pushed by its own
digest, computed from `imagetools create --dry-run` since there is no untagged
switch — then runs the gates, signs, tags, and runs the tail stages.
`plan --split-platforms` emits the per-platform matrix (with runner hints) that
drives the fan-out.

## Releasing stevedore itself

Two tools, one per artifact kind: **stevedore** releases its own container image
(dogfooding, `.stevedore.yaml`), and **GoReleaser** (`.goreleaser.yaml`)
publishes the CLI binary + Homebrew formula + GitHub release. See
`.github/workflows/release.yml`. The formula is a source build plus bottles
of the release binaries (`homebrew_bottles`, from the blairham/goreleaser
release `go-release.yml` installs by default; official GoReleaser rejects that
key). It is pushed to the tap with a token `go-release.yml` mints from the
release app (`release.yml` passes the `RELEASE_APP_CLIENT_ID` variable and the
`RELEASE_APP_PRIVATE_KEY` secret).

The GitHub release's notes are the tag's section of `CHANGELOG.md`, passed to
GoReleaser as `--release-notes` by blairham/.github's shared `go-release.yml`,
which `release.yml` calls; it fails a tag whose section is missing or empty
(tags from before the file existed fall back to GoReleaser's generated list,
chosen by release.yml's `notes` job). The image job and the moving-tags job
stay in `release.yml`: they are stevedore's own. A user-visible change adds a line under `[Unreleased]`, and a
release starts with a PR that moves those lines under `## [X.Y.Z] - <date>`.
Never set `changelog.disable` in `.goreleaser.yaml`: it also skips the stage
that loads `--release-notes`, and the release goes out with empty notes.

The image's `latest` tag and the moving git tags (`v1`, `v1.0`) share one rule:
only a plain semver tag that is the newest moves them. For the image the
workflow enforces it by releasing from a copy of `.stevedore.yaml` without the
`- "latest"` line, so keep that line's spelling.

## Working agreements

- Keep the tree `gofumpt`-clean; push and let CI run the full gate.
- `pre-commit install` once per clone. Hooks: hygiene (trailing whitespace,
  EOF, YAML, large files, private keys), `check-conflict-markers`,
  `go-mod-tidy-repo`, `check-go-version-sync`, `go-vulncheck`, golangci-lint,
  gitleaks (allowlist in `.gitleaks.toml`) and yamllint (`.yamllint.yml`).
- **Linter is golangci-lint v2**, `go tool`-pinned, config in `.golangci.yml`.
  It runs **only** as the pre-commit hook and in CI — there is no `lint` make
  target, and it is never run by hand. `run.concurrency` bounds its footprint.
  The config (with the pre-commit, yamllint, gitleaks, editorconfig,
  dependabot, CODEOWNERS, CodeQL and Scorecard files) is synced from
  blairham/.github's baseline by `make sync`; edit it there, or argue a
  departure into `overrides/stevedore.yml` there (today: govet's
  `fieldalignment` off, and the gitleaks allowlist). A finding is a real
  finding, so fix it rather than adding a disable. A `//nolint` names the
  rule and the reason. Best-effort progress lines go through
  `internal/progress`, which is the one place a write error is ignored.
- Add/extend table tests for pure logic you touch.
- Don't commit, push, tag, or create releases unless explicitly asked.
