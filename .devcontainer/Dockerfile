FROM mcr.microsoft.com/devcontainers/base:ubuntu26.04@sha256:e15941f70f26542ef9b0ef4bb64f88b8ecdfe8c3372e730ab6e405792805e742

# Toolchain for building the mainline Linux kernel:
#   - build-essential/bc/bison/flex/libssl-dev/libelf-dev: documented
#     Documentation/process/changes.rst minimum requirements
#   - libncurses-dev: menuconfig
#   - dwarves (pahole): CONFIG_DEBUG_INFO_BTF
#   - libdw-dev: CONFIG_GENDWARFKSYMS (required with CONFIG_MODVERSIONS + Rust)
#   - cpio/kmod/rsync/zstd/xz-utils/gzip/bzip2/lz4: initramfs, modules_install,
#     compressed image targets
#   - dpkg-dev/fakeroot: `make bindeb-pkg`
#   - clang/lld/llvm: `make LLVM=1` builds
#   - rustc/rust-src/bindgen/libclang-dev: `CONFIG_RUST` builds (kernel requires
#     rustc >= 1.85 and bindgen >= 0.71.1; Ubuntu 26.04 ships 1.93 / 0.72.1).
#     cargo is not needed by Kbuild, so it is intentionally not installed.
#   - ccache: fast incremental rebuilds
#   - python3: scripts/ tooling (get_maintainer, kernel-doc helpers)
# hadolint ignore=DL3008
RUN set -eux; \
    export DEBIAN_FRONTEND=noninteractive; \
    apt-get update; \
    apt-get -y dist-upgrade; \
    apt-get -y install --no-install-recommends \
        bc \
        bindgen \
        bison \
        build-essential \
        bzip2 \
        ccache \
        clang \
        cpio \
        dpkg-dev \
        dwarves \
        fakeroot \
        flex \
        gzip \
        kmod \
        libclang-dev \
        libdw-dev \
        libelf-dev \
        libncurses-dev \
        libssl-dev \
        lld \
        llvm \
        lz4 \
        openssl \
        patch \
        pkg-config \
        python3 \
        rsync \
        rust-src \
        rustc \
        sudo \
        xz-utils \
        zstd; \
    apt-get -y autoremove --purge; \
    apt-get clean; \
    rm -rf /var/lib/apt/lists/*; \
    # Remove Pebble, an unused ACME/TLS test server baked into the base
    # image. It is not owned by apt, has no systemd unit, and is never run,
    # yet its outdated Go runtime (golang.org/x/net, x/sys, stdlib) is the
    # sole source of all fixable HIGH CVEs in the image.
    rm -rf /usr/bin/pebble /var/lib/pebble

# Ubuntu installs rust-src under a versioned /usr/src/rustc-<version> path while
# the kernel build expects RUST_LIB_SRC (Documentation/rust/quick-start.rst).
# Point a stable symlink at it so the ENV survives rust-src security updates.
RUN set -eux; \
    rust_lib_src="$(find /usr/src -mindepth 2 -maxdepth 2 -type d \
        -path '/usr/src/rustc-*/library' -print -quit)"; \
    test -f "${rust_lib_src}/core/src/lib.rs"; \
    ln -sfn "${rust_lib_src}" /usr/src/rust-library

# ccache in front of the compilers, cache persisted via the devcontainer.json
# volume mount so incremental rebuilds survive container recreation.
ENV PATH="/usr/lib/ccache:${PATH}" \
    CCACHE_DIR="/home/vscode/.cache/ccache" \
    CCACHE_MAXSIZE="10G" \
    RUST_LIB_SRC="/usr/src/rust-library"
