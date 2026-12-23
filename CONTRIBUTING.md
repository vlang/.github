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

For compiler changes in `vlang/v`, rebuild the compiler with `v self` and verify the affected test suites pass.

## Pull requests

- Keep commits focused on a single change.
- Write clear commit messages and explain why the change is needed in the PR description.
- Link related issues or RFCs when applicable.

## Community

Ask questions and coordinate work in `#dev` and `#help` on [Discord](https://discord.gg/vlang) or in [GitHub Discussions](https://github.com/vlang/v/discussions).
