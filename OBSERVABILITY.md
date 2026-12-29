# libkrunfw 5.6.1 with eBPF observability

This branch is [libkrunfw](https://github.com/libkrun/libkrunfw) 5.6.1 (Linux 6.12.118), as bundled by
[microsandbox](https://github.com/superradcompany/microsandbox) 0.8.x (`msb`), with the guest kernel built for
eBPF tracing inside the microVM:

| Option | Why |
|---|---|
| `CONFIG_DEBUG_INFO_BTF` (DWARF5) | kernel BTF for CO-RE eBPF programs |
| `CONFIG_KPROBES` | kernel probes; user-space probes (uprobes, e.g. on TLS libraries) come with the ftrace options |
| `CONFIG_FTRACE`, `CONFIG_FTRACE_SYSCALLS` | tracefs and syscall tracepoints |
| `CONFIG_BPF_JIT` | JIT-compiled eBPF |
| `CONFIG_BPF_UNPRIV_DEFAULT_OFF` | unprivileged BPF stays disabled |

Everything else is unchanged, including the library ABI (5) and its file name, `libkrunfw.so.5.6.1`.

## Use it with msb

msb loads libkrunfw by its exact versioned file name, so the file must be `libkrunfw.so.5.6.1` and match the
libkrunfw your msb bundles (msb 0.8.5 to 0.8.7 bundle 5.6.1).

Per sandbox, without touching the installed one:

```sh
curl -LO https://github.com/bytehooks/libkrunfw/releases/download/v5.6.1-observe.1/libkrunfw.so.5.6.1
sha256sum -c libkrunfw.so.5.6.1.sha256
MSB_LIBKRUNFW_PATH=$PWD/libkrunfw.so.5.6.1 msb run alpine:3.20 -- sh -c 'mount -t tracefs none /sys/kernel/tracing && ls /sys/kernel/btf/vmlinux'
```

Or replace the bundled one (keep a backup): `~/.microsandbox/lib/libkrunfw.so.5.6.1`, or the
`microsandbox/_bundled/lib/` directory of the Python package.

## Build it

```sh
sudo apt install build-essential flex bison bc libelf-dev libssl-dev python3-pyelftools dwarves xz-utils cpio
make -j"$(nproc)"
grep '^CONFIG_DEBUG_INFO_BTF=y' linux-*/.config   # must be set
```

- `dwarves` (`pahole`) is required. Without it `make olddefconfig` silently drops `CONFIG_DEBUG_INFO_BTF`, and
  the build succeeds with a kernel that eBPF can't load programs into ("kernel BTF is missing").
- The kernel `.config` is generated only when the kernel sources are first extracted. After changing the config
  fragment, delete the extracted `linux-6.12.118/` directory (keep `tarballs/`) and build again.

## License

Same as libkrunfw: the library is LGPL-2.1, the bundled Linux kernel is GPL-2.0. The kernel source is the
Linux 6.12.118 release plus the patches in `patches/` and the config `config-libkrunfw_x86_64` on this branch.
