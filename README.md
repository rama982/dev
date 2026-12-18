# Linux Kernel Build Environment

[![CI](https://github.com/idvoretskyi/dev/actions/workflows/ci.yml/badge.svg)](https://github.com/idvoretskyi/dev/actions/workflows/ci.yml)

[![Open in GitHub Codespaces](https://github.com/codespaces/badge.svg)](https://codespaces.new/idvoretskyi/dev)

Dev container template dedicated to building the Linux kernel, for GitHub
Codespaces and local VS Code Dev Containers. Nothing else is installed.

## Features

- Ubuntu 26.04 (Resolute) base image (`ubuntu26.04`), pinned by digest so
  Dependabot can refresh it
- Single-image devcontainer build from `.devcontainer/Dockerfile`
- Kernel build toolchain (`Documentation/process/changes.rst` requirements):
  - `build-essential` (gcc, binutils, make), `bc`, `bison`, `flex`
  - `libssl-dev`, `libelf-dev`, `libncurses-dev` (menuconfig)
  - `dwarves` / `pahole` for `CONFIG_DEBUG_INFO_BTF`
  - `libdw-dev` for `CONFIG_GENDWARFKSYMS` (required with `CONFIG_MODVERSIONS`
    + Rust)
  - `cpio`, `kmod`, `rsync`, `zstd`, `xz-utils`, `gzip`, `bzip2`, `lz4`
  - `dpkg-dev` + `fakeroot` for `make bindeb-pkg`
  - `clang`, `lld`, `llvm` (LLVM 21) for `make LLVM=1`
  - Rust toolchain: `rustc` (1.93), `rust-src`, `bindgen` (0.72.1), and
    `libclang-dev` for `CONFIG_RUST`; `RUST_LIB_SRC` is preconfigured
  - `ccache` (10G, persisted in a named volume)
  - `python3` for `scripts/` tooling
- GitHub CLI (patch/PR workflow)
- Docker Engine and Docker Compose (Docker-in-Docker, Docker CE via
  `moby: false`)
- VS Code extensions: `clangd` and `cpptools` (IntelliSense engine disabled in
  favour of clangd + `compile_commands.json`)
- Editor defaults matching kernel style: tabs, width 8, 80-column ruler

## Quick start

```bash
# Get a tree (shallow clone is enough to build)
git clone --depth 1 \
  https://git.kernel.org/pub/scm/linux/kernel/git/torvalds/linux.git
cd linux

# Seed a config
make defconfig            # sane x86_64 default
# or, to build only what your host currently loads:
#   zcat /proc/config.gz > .config && make localmodconfig

make -j"$(nproc)"          # bzImage + modules
make -j"$(nproc)" bindeb-pkg   # .deb packages instead
```

`LLVM=1` is the best-supported setup for Rust (`CONFIG_RUST`) builds:

```bash
make LLVM=1 rustavailable
make LLVM=1 defconfig
scripts/config --enable RUST
make LLVM=1 olddefconfig
make LLVM=1 -j"$(nproc)"
```

Editor indexing:

```bash
make -j"$(nproc)" compile_commands.json   # clangd picks this up
```

## Trimming a config

`make localmodconfig` reads the loaded module list and disables everything
else — the fastest way to cut build time from ~1 hour to a few minutes.
`make localyesconfig` does the same but builds in rather than as modules
(no initramfs needed). Both need an existing `.config` as a starting point.

## Performance notes

- Minimal feature set: `common-utils`, `github-cli`, and `docker-in-docker`. No
  Node and no language servers beyond clangd.
- `ccache` is first on `PATH` (`/usr/lib/ccache`) and its cache lives in the
  `kernel-ccache-${devcontainerId}` volume, so it survives rebuilds.
- `curl`, `wget`, `jq`, `git` come from the base image and are not reinstalled.
- Kernel builds are CPU- and I/O-bound: prefer a Codespaces machine with 8+
  cores, and keep the tree on the container filesystem rather than a bind
  mount on macOS/Windows hosts.

## Speeding Up Codespaces with Prebuilds

Prebuilds cache the built image and installed features on GitHub's
infrastructure — the largest lever on cold-start time.

1. Repository **Settings → Codespaces**
2. **Set up prebuild configuration**
3. Select `main` and one or more nearby regions
4. Trigger: **On every push** (or "On configuration change")
5. Save

> **Tip**: Prebuilds require GitHub Team/Enterprise, and are free for public
> repositories up to a storage quota.

## Usage

### GitHub Codespaces

1. "Code" → "Create codespace on main"
2. Wait for the build
3. Clone a kernel tree and run `make defconfig && make -j"$(nproc)"`

### VS Code Local Dev Containers

1. Clone this repository
2. Open in VS Code
3. "Reopen in Container"

## Repository Structure

- `.devcontainer/devcontainer.json`: devcontainer definition, features,
  extensions, ccache volume, lifecycle commands
- `.devcontainer/Dockerfile`: kernel build toolchain
- `.devcontainer/devcontainer-lock.json`: pinned devcontainer feature versions
  and digests
- `.github/workflows/ci.yml`: CI pipeline — Dockerfile linting, secret
  scanning, image build (artifact-shared across jobs), devcontainer smoke test
  that compiles `tinyconfig` `vmlinux` with GCC and `LLVM=1` plus validates
  Rust, Trivy scanning (gates on CRITICAL), SBOM generation, scheduled daily
  scans
- `.github/dependabot.yml`: daily updates for GitHub Actions, Docker base
  images, and devcontainer features
- `AGENTS.md`: guidance for AI agents and automated contributors

## Using as a Template

### Method 1: GitHub Template

Click "Use this template".

### Method 2: Copy Configuration

```bash
cp -r .devcontainer /path/to/your/kernel/tree/
```

### Customization

Add QEMU to boot-test the kernel you just built:

```dockerfile
RUN apt-get update && apt-get -y install --no-install-recommends \
        qemu-system-x86 && rm -rf /var/lib/apt/lists/*
```

Cross-compiling (e.g. arm64):

```dockerfile
RUN apt-get update && apt-get -y install --no-install-recommends \
        gcc-aarch64-linux-gnu && rm -rf /var/lib/apt/lists/*
```

```bash
make ARCH=arm64 CROSS_COMPILE=aarch64-linux-gnu- defconfig
```

The packaged `rustc` 1.93 satisfies mainline's native minimum (1.85), but
`powerpc`/`s390` cross builds require 1.95/1.96; install a newer Rust toolchain
via `rustup` for those targets.

If you add tools, add them to the `for cmd in ...` loop in `ci.yml` so the
smoke test stays in sync.

## License

MIT — see [LICENSE](LICENSE).
