# eBPF SDK for Go

> A Go SDK for loading, attaching, detaching, and managing eBPF programs on Linux.

This library provides a focused Go API over the Linux `bpf()` system call. It helps applications load ELF-compiled eBPF programs, manage pinned objects, and work with maps and ring buffers without embedding a full command-line workflow.

## Supported capabilities

- Traffic classifier programs.
- XDP programs.
- Kprobes and kretprobes.
- Tracepoints.
- Ring buffers on kernels 5.10 and newer.
- ELF parsing and program/map discovery.
- Configurable program pin paths.

Map-in-map and perf-buffer support are not currently included.

## Requirements

- Linux with a mounted BPF filesystem at `/sys/fs/bpf`.
- Go toolchain.
- Clang and LLVM for compiling eBPF C sources.
- Sufficient privileges, normally `root` or delegated BPF capabilities.

## Build

```bash
make build-linux
```

Compile an eBPF object with:

```bash
clang -I../../.. -O2 -target bpf -c program.c -o program.o
```

## Minimal usage

```go
client := goebpfelfparser.New(goebpfelfparser.Config{})
loaded, err := client.LoadBpfFile("program.o", "/sys/fs/bpf/my-app")
if err != nil {
    log.Fatal(err)
}
_ = loaded
```

The loader exposes discovered programs and maps through typed results, making it possible to attach application-specific lifecycle and observability around them.

## Design priorities

1. Keep the public API small and explicit.
2. Make kernel object ownership visible to the caller.
3. Keep ELF parsing separate from attachment and lifecycle management.
4. Fail early when eBPF metadata is incomplete or incompatible.

## Development

```bash
go test ./...
go vet ./...
```

Kernel-facing tests may require Linux, a mounted BPF filesystem, and elevated privileges.

## Status

The SDK is intentionally low-level and its interfaces may evolve. Read release notes before upgrading applications that depend on internal object layouts.

## License

See [LICENSE](LICENSE) and [NOTICE](NOTICE).
