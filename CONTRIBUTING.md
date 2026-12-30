# Contributing to V

Thanks for contributing to V and its ecosystem repositories.

## Where to start

- Read the [language documentation](https://docs.vlang.io/) and [standard module reference](https://modules.vlang.io/).
- Check [vlang/v/CONTRIBUTING.md](https://github.com/vlang/v/blob/master/CONTRIBUTING.md) for compiler and `vlib` architecture notes.
- Browse open starter tasks at [github.com/vlang/v/contribute](https://github.com/vlang/v/contribute).

## Formatting and tests

Before opening a pull request, format your V code and run tests:

```bash
v fmt -w .
v test .
```

For compiler changes in `vlang/v`, rebuild the compiler (`v self` or `v -o ./vnew cmd/v`) and verify the affected test suites pass.

## Performance, WASM, and Verification Checklist

For compiler, runtime, WebAssembly, or performance-sensitive PRs:

- **Outside-judge verification**: Validate emitted artifacts with independent tools where applicable (for example, `WebAssembly.validate` and runtime execution in Node/browser for `-b wasm`, or native toolchain/sanitizer checks for C/native codegen) alongside `v test`.
- **Zero-alloc hot paths**: Mark allocation-free hot paths with `@[noalloc]` where supported and verify steady-state loops do not grow the heap or WASM linear memory (`memory.buffer.byteLength`).
- **Benchmark evidence**: Include reproducible before/after numbers (command, workload, and median/p95 latency or throughput) for optimization PRs.
- **WASM validation**: For changes touching `vlib/v/gen/wasm/` or `vlib/v/ssa/`, run `v -gc none test vlib/v/gen/wasm/` and confirm generated modules validate and execute without unexpected host imports or traps.

## Pull requests

- Keep commits focused on a single change.
- Write clear commit messages and explain why the change is needed in the PR description.
- Link related issues or RFCs when applicable.

## Community

Ask questions and coordinate work in `#dev` and `#help` on [Discord](https://discord.gg/vlang) or in [GitHub Discussions](https://github.com/vlang/v/discussions).
