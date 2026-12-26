# AGENTS.md

Guidance for AI agents and automated contributors working in this repository.

## Project overview

This repository is a dev container template dedicated to building the Linux
kernel, for GitHub Codespaces and local VS Code Dev Containers. It defines a
reproducible Ubuntu 26.04 environment with the full kernel build toolchain
(gcc/clang/LLVM, rustc/rust-src/bindgen, bc, bison, flex, libssl-dev,
libelf-dev, libdw-dev, libncurses-dev, pahole, cpio, kmod, zstd, lz4,
dpkg-dev, ccache) plus GitHub CLI. The repository contains no application
source code and no kernel tree — all meaningful files are configuration. Users
clone a kernel tree into the workspace themselves.

## Repository layout

```
.devcontainer/
  Dockerfile               Base image pin + kernel build toolchain, ccache on PATH
  devcontainer.json        Features, VS Code extensions, ccache volume, lifecycle commands
  devcontainer-lock.json   Pinned devcontainer feature versions and digests
.github/
  dependabot.yml           Daily Dependabot updates for GitHub Actions, Docker images, devcontainer features
  workflows/
    ci.yml                 Single CI pipeline: build → test → scan (see CI section below)
.gitignore                 Excludes OS files, editor dirs, Claude session state (.claude/, CLAUDE.md)
AGENTS.md                  This file
LICENSE                    MIT
README.md                  Human-facing documentation
```

## Conventions

### Commit messages

Follow Conventional Commits as used throughout the repo history:

- `feat(devcontainer):` — devcontainer features, base image, extensions
- `feat(kernel):` — kernel toolchain package changes
- `ci:` / `ci(deps):` — workflow changes, dependency bumps
- `docker:` — Dockerfile or base image changes
- `docs:` — README, AGENTS.md, comments

### JSON

`devcontainer.json` is **strict JSON** (no comments, no trailing commas).
Validate with `python3 -m json.tool .devcontainer/devcontainer.json` before
committing.

### GitHub Actions

All `uses:` entries **must** be pinned to a full 40-character commit SHA with a
`# vX.Y.Z` or `# vX` trailing comment, e.g.:

```yaml
uses: actions/checkout@9c091bb21b7c1c1d1991bb908d89e4e9dddfe3e0 # v7.0.0
```

Never use a floating tag (`@main`, `@v4`, `@latest`). Dependabot keeps SHAs
current via daily PRs.

### Dockerfile

- One `FROM` line; pin the base image to a versioned MCR tag **and** digest so
  Dependabot can refresh it (e.g. `ubuntu26.04@sha256:...`). MCR dropped the
  hyphen for 26.04+ (`ubuntu26.04`, not `ubuntu-26.04`); the hyphenated
  `ubuntu-24.04` tag is stale, while `ubuntu24.04` tracks current releases.
- `hadolint` runs in CI; respect its rules or add a targeted
  `# hadolint ignore=DLXXXX` with a justification comment.
- The package list is the kernel build toolchain and nothing else. Do not add
  general-purpose tooling (Node, Python frameworks, cloud CLIs). Anything added
  must be justified by a documented kernel build requirement
  (`Documentation/process/changes.rst`) or a concrete `make` target.
- Kernel Rust support uses Ubuntu's packaged toolchain (`rustc`, `rust-src`,
  `bindgen`, `libclang-dev`); `cargo`/`rustup` are not needed to build. Keep
  the `RUST_LIB_SRC` symlink in the Dockerfile working — the kernel expects
  `${RUST_LIB_SRC}/core/src/lib.rs`; verify with `make LLVM=1 rustavailable`.
- `linux-libc-dev` must NOT be purged here (unlike the previous generic
  template) — build-essential depends on it and kernel userspace headers are
  needed.

## CI pipeline (`ci.yml`)

Three jobs share a single Docker build via artifact (`test` and `scan` run in
parallel after `build`):

| Job | `needs` | What it does |
|-----|---------|-------------|
| `build` | — | hadolint → gitleaks `git` (SARIF) → `docker build` → `docker save` → upload artifact |
| `test` | `build` | Full devcontainer build via `devcontainers/ci`; smoke-tests every toolchain binary (C, LLVM, Rust), verifies kernel headers and Rust core sources, shallow-clones mainline, compiles a `tinyconfig` `vmlinux` with GCC and with `LLVM=1`, and runs `make LLVM=1 rustavailable` |
| `scan` | `build` | `docker load` → Trivy image scan (gates on CRITICAL) → SBOM (uploaded as an artifact by the workflow) → Trivy fs scan (gates on CRITICAL) |

Triggers: `push`/`pull_request` on `main`, daily `schedule` (02:00 UTC),
`workflow_dispatch`.

**SARIF uploads** are skipped for fork PRs (read-only token) via:

```yaml
if: >
  always() &&
  (github.event_name != 'pull_request' ||
   github.event.pull_request.head.repo.full_name == github.repository)
```

## Local validation commands

Run these before committing, in order:

```bash
# 1. JSON validity
python3 -m json.tool .devcontainer/devcontainer.json > /dev/null

# 2. Dockerfile lint
docker run --rm -i hadolint/hadolint < .devcontainer/Dockerfile

# 3. Base image build (mirrors ci.yml build job)
docker build --pull -t dev-template:local .devcontainer/

# 4. Full devcontainer build + smoke test (mirrors ci.yml test job)
#    Requires network egress to ghcr.io and git.kernel.org
npx -y @devcontainers/cli up --workspace-folder . --remove-existing-container
npx @devcontainers/cli exec --workspace-folder . -- bash -c '
  set -eu
  for cmd in gcc clang ld.lld make bc bison flex openssl pahole \
             cpio depmod rsync zstd xz lz4 ccache pkg-config python3 \
             gh git curl jq docker rustc rustdoc bindgen \
             llvm-ar llvm-nm llvm-objcopy llvm-objdump llvm-readelf \
             llvm-strip llvm-link; do
    command -v "$cmd" || { echo "MISSING: $cmd"; exit 1; }
  done
  test -f "${RUST_LIB_SRC:-}/core/src/lib.rs"
  echo "All checks passed"
'

# CI additionally compiles a mainline tinyconfig vmlinux with GCC and with
# LLVM=1, and runs `make LLVM=1 rustavailable`.
```

## Guardrails

- **Keep the CI smoke test in sync.** If you add a new tool via a feature,
  `updateContentCommand`, or Dockerfile package, add it to the `for cmd in ...`
  loop in `ci.yml` (`test` job, `runCmd` block). If you change Rust packages,
  keep `make LLVM=1 rustavailable` passing.
- **No secrets in tracked files.** `.claude/` and `CLAUDE.md` are gitignored;
  do not commit authentication tokens, API keys, or credential files.
- **Do not remove SHA pins.** Floating action refs will fail code review.
- **Do not push directly to `main`.** All changes go through a PR from a
  feature branch.
- **Volume mount target.** The ccache volume is mounted at
  `/home/vscode/.cache/ccache` (matching `remoteUser: vscode`). If the remote
  user ever changes, the mount target and the `postCreateCommand` `chown` must
  be updated to match.
- **No kernel tree in the repo.** Do not commit a kernel source tree, `.config`
  files, or build artifacts. Users bring their own tree.
