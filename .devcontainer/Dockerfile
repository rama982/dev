FROM mcr.microsoft.com/devcontainers/base:3.0.5-ubuntu26.04

# Toolchain for building the mainline Linux kernel:
#   - build-essential/bc/bison/flex/libssl-dev/libelf-dev: documented
#     Documentation/process/changes.rst minimum requirements
#   - libncurses-dev: menuconfig
#   - dwarves (pahole): CONFIG_DEBUG_INFO_BTF
#   - cpio/kmod/rsync/zstd/xz-utils/gzip/bzip2: initramfs, modules_install,
#     compressed image targets
#   - dpkg-dev/fakeroot: `make bindeb-pkg`
#   - clang/lld/llvm: `make LLVM=1` builds
#   - ccache: fast incremental rebuilds
#   - python3: scripts/ tooling (get_maintainer, kernel-doc helpers)
# hadolint ignore=DL3008
RUN set -eux; \
    export DEBIAN_FRONTEND=noninteractive; \
    apt-get update; \
    apt-get -y dist-upgrade; \
    apt-get -y install --no-install-recommends \
        bc \
        bison \
        bzip2 \
        ccache \
        clang \
        cpio \
        dpkg-dev \
        dwarves \
        fakeroot \
        flex \
        build-essential \
        gzip \
        kmod \
        libelf-dev \
        libncurses-dev \
        libssl-dev \
        lld \
        llvm \
        openssl \
        patch \
        pkg-config \
        python3 \
        rsync \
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

# ccache in front of the compilers, cache persisted via the devcontainer.json
# volume mount so incremental rebuilds survive container recreation.
ENV PATH="/usr/lib/ccache:${PATH}" \
    CCACHE_DIR="/home/vscode/.cache/ccache" \
    CCACHE_MAXSIZE="10G"
