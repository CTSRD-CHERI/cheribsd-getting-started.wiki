# Instructions on how to build CHERI ABI GUI stack.

# Kernel part

Morello is ACPI-based platform, but ACPI tables don't currently have any description for graphics devices, so we are temporarily using FDT hardcoding a compatible DTS (device-tree source file) into kernel.

Apply this patch before building your CheriBSD kernel: https://people.freebsd.org/~br/morello_dts.patch

Note CheriBSD supports full-hd only. Your monitor must support Full-HD. 4K is also fine, in that case the monitor will be initialized for half resolution.

# Userspace part

In cheribsd we have two local base directories: /usr/local and /usr/local64 for purecap and hybrid applications respectively.
While the GUI stack is ported to purecap, the tools needed to build it are not fully ported.
So building pure-capability GUI stack requires hybrid tools. Provide these environment variables for package system so it knows where to take tools for building. Add these to /etc/make.conf:

```
AUTOCONF_CMD=/usr/local64/bin/autoconf
AUTOMAKE_CMD=/usr/local64/bin/automake
AUTORECONF_CMD=/usr/local64/bin/autoreconf
CMAKE_CMD=/usr/local64/bin/cmake
MESON_CMD=/usr/local64/bin/meson
NINJA_CMD=/usr/local64/bin/ninja
WITHOUT_GNOME=yes
CMAKE_PROGRAM_PATH=/usr/local64/bin
DEFAULT_VERSIONS+=python=3.8
DEFAULT_VERSIONS+=python3=3.8
OPTIONS_UNSET=DOCS NLS
```

Clone [cheribsd-ports](https://github.com/CTSRD-CHERI/cheribsd-ports) twice: to /usr/cheribsd-ports and /usr/ports. First will be used to build C64 stack, second might be needed for A64 packages. Alternatively, you can install pre-built A64 packages (or most of it) from CheriBSD package repositories.

To build C64 package, no additional environment variables are needed.
To build A64 package, set these environment variables before running make:
```
env LDFLAGS="-fuse-ld=lld" \
    M4=/usr/local64/bin/gm4 \
    LLVM_READELF=/usr/local64/bin/llvm-readelf \
    AS=/usr/local64/bin/clang \
    ARCH=aarch64 MACHINE_ARCH=aarch64 \
    LOCALBASE=/usr/local64 \
    CC=/usr/local64/bin/clang \
    CXX=/usr/local64/bin/clang++ \
    CPP=/usr/local64/bin/clang-cpp13 \
    WASM_CC=/usr/local64/bin/clang13 \
    WASM_CXX=/usr/local64/bin/clang++13 \
    make install
```

Install C64 tools:
```
sudo pkg64c install sudo perl5 pkgconf docbook gperf pkg gmake
```

Install A64 tools needed to build C64 GUI stack:
```
    sudo pkg64 install python3 cmake llvm llvm-base m4 gdb-cheri gmake \
               rust wasi-compiler-rt13 meson automake ninja git libxslt \
               py38-mako libtool gettext-tools xdg-user-dirs desktop-file-utils
```

Build and install C64 GUI stack:
```
cd /usr/cheribsd-ports/x11/cheri-desktop 
sudo make install BATCH=YES
```

