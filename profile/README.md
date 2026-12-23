<div align="center">
<p>
  <a href="https://vlang.io"><img src="https://raw.githubusercontent.com/vlang/.github/main/assets/vlang-ecosystem-banner.jpg" width="820" alt="The V Programming Language ecosystem banner"></a>
</p>
<h1>The V Programming Language</h1>
<p>Simple, fast, safe, compiled language for developing maintainable software</p>

[vlang.io](https://vlang.io) · [Docs](https://docs.vlang.io/) · [Modules](https://modules.vlang.io/) · [VPM](https://vpm.vlang.io/) · [Playground](https://play.vlang.io/) · [Speed](https://fast.vlang.io/) · [Blog](https://blog.vlang.io/)

[![Discord](https://img.shields.io/discord/592103645835821068?label=Discord&logo=discord&logoColor=white)](https://discord.gg/vlang)
[![X](https://img.shields.io/badge/follow-%40v__language-1DA1F2?logo=x&style=flat&logoColor=white)](https://x.com/v_language)
[![Sponsor](https://img.shields.io/github/sponsors/medvednikov?style=flat&logo=github&logoColor=white)](https://github.com/sponsors/medvednikov)
[![Patreon](https://img.shields.io/endpoint.svg?url=https%3A%2F%2Fshieldsio-patreon.vercel.app%2Fapi%3Fusername%3Dvlang%26type%3Dpatrons&style=flat)](https://patreon.com/vlang)
[![Modules](https://img.shields.io/badge/modules-reference-027d9c?logo=v&logoColor=white&logoWidth=10)](https://modules.vlang.io)

</div>

## Quickstart and try V

- Compiles itself in under 1 second, reaching ~110k LOC/s with Clang and up to ~500k LOC/s with native and TCC backends.
- Produces C-level native binaries via a human-readable C backend, alongside native, TCC, and JavaScript backends.
- Defaults to safety: no `null`, no global variables, immutable variables and structs by default, and checked integer overflow.
- Includes a standard library with the `veb` web framework, ORM, 2D graphics, cross-platform UI, and automatic C-to-V translation.

```bash
# Build from source (Linux, macOS, Windows, *BSD)
git clone --depth=1 https://github.com/vlang/v && cd v && make

# Or install via Homebrew
brew install vlang
```

Try V directly in your browser at [play.vlang.io](https://play.vlang.io/).

## Core repositories

| Repository | Description |
| --- | --- |
| [`vlang/v`](https://github.com/vlang/v) | V compiler, standard library (`vlib`), and core CLI tools |
| [`vlang/ui`](https://github.com/vlang/ui) | Cross-platform native GUI library written in V |
| [`vlang/vpm`](https://github.com/vlang/vpm) | V package manager and registry tooling |
| [`vlang/vab`](https://github.com/vlang/vab) | V Android Bootstrapper for building and deploying Android apps |
| [`vlang/vls`](https://github.com/vlang/vls) | V Language Server (`vls`) for editor integration |
| [`vlang/vscode-vlang`](https://github.com/vlang/vscode-vlang) | Official V language extension for Visual Studio Code |
| [`vlang/coreutils`](https://github.com/vlang/coreutils) | GNU coreutils equivalents written in V |
| [`vlang/vglyph`](https://github.com/vlang/vglyph) | Text shaping and rendering engine for V |
| [`vlang/awesome-v`](https://github.com/vlang/awesome-v) | Curated list of V frameworks, libraries, tools, and resources |
| [`vlang/v-logo`](https://github.com/vlang/v-logo) | Official V logo artwork and SVG assets |
| [`vlang/v-mascot`](https://github.com/vlang/v-mascot) | Official Veasel mascot vector and raster assets |

## Official ecosystem organizations

```mermaid
flowchart LR
  Core["vlang (Core)"] --> Apps["Apps & UI"]
  Core --> Science["Science & AI"]
  Core --> Systems["Systems & OS"]
  Core --> DevTools["DevTools & Web"]

  Apps --> Vulpi["vulpi-apps"]
  Apps --> Volt["volt-im"]

  Science --> VScience["vlang-science"]

  Systems --> Vinix["vinixorg"]
  Systems --> Vinixware["vinixware"]
  Systems --> Witty["witty-terminal"]

  DevTools --> Vox["vox-browser"]
  DevTools --> Ved["vededitor"]
  DevTools --> Gitly["gitlylabs"]
```

| Organization | Key repositories | Focus |
| --- | --- | --- |
| [`vulpi-apps`](https://github.com/vulpi-apps) | [`vulpi`](https://github.com/vulpi-apps/vulpi), [`js`](https://github.com/vulpi-apps/js), [`dez`](https://github.com/vulpi-apps/dez) | Cross-platform desktop and mobile app framework over OS-native WebViews ([site](https://vulpi-apps.github.io/)) |
| [`vlang-science`](https://github.com/vlang-science) | [`vsl`](https://github.com/vlang-science/vsl), [`vtl`](https://github.com/vlang-science/vtl), [`llama.v`](https://github.com/vlang-science/llama.v), [`vdl`](https://github.com/vlang-science/vdl), [`langchainv`](https://github.com/vlang-science/langchainv), [`vql`](https://github.com/vlang-science/vql), [`vpqc`](https://github.com/vlang-science/vpqc), [`studio`](https://github.com/vlang-science/studio) | Scientific computing, tensors and autograd, GGUF LLM inference, quantum, and post-quantum cryptography ([site](https://vlang-science.github.io/)) |
| [`vinixorg`](https://github.com/vinixorg) | [`vinix`](https://github.com/vinixorg/vinix) | Modern operating system written in V |
| [`vinixware`](https://github.com/vinixware) | [`vile`](https://github.com/vinixware/vile), [`vpac`](https://github.com/vinixware/vpac), [`nspkg`](https://github.com/vinixware/nspkg), [`stutter`](https://github.com/vinixware/stutter) | System tools, Scheme runtime, and package management for Vinix |
| [`vox-browser`](https://github.com/vox-browser) | [`vox`](https://github.com/vox-browser/vox) | Web browser engine written 100% in V and UI2 |
| [`vededitor`](https://github.com/vededitor) | [`ved`](https://github.com/vededitor/ved), [`ved-mini`](https://github.com/vededitor/ved-mini) | Hardware-accelerated native code editors in V |
| [`witty-terminal`](https://github.com/witty-terminal) | [`witty`](https://github.com/witty-terminal/witty) | Fast terminal emulator, a translated fork of Ghostty in V |
| [`gitlylabs`](https://github.com/gitlylabs) | [`gitly`](https://github.com/gitlylabs/gitly) | Light and fast GitHub/GitLab alternative written in V |
| [`volt-im`](https://github.com/volt-im) | [`volt-mobile`](https://github.com/volt-im/volt-mobile), [`voltlib`](https://github.com/volt-im/voltlib) | Messaging platform, V REST client, and Android/iOS mobile apps |

## Get involved

- Try V in the browser at [play.vlang.io](https://play.vlang.io/) or read the [language docs](https://github.com/vlang/v/blob/master/doc/docs.md).
- Publish packages to [vpm.vlang.io](https://vpm.vlang.io/) and list projects in [vlang/awesome-v](https://github.com/vlang/awesome-v).
- Contribute code or docs via [github.com/vlang/v/contribute](https://github.com/vlang/v/contribute), [CONTRIBUTING.md](https://github.com/vlang/v/blob/master/CONTRIBUTING.md), and [Discord](https://discord.gg/vlang).
- Sponsor V development on [GitHub Sponsors](https://github.com/sponsors/medvednikov) or [Patreon](https://patreon.com/vlang).

<div align="center">
  <br>
  <a href="https://github.com/vlang/v-logo"><img src="https://raw.githubusercontent.com/vlang/v-logo/master/dist/v-logo.svg" width="36" alt="V logo"></a>
  &nbsp;&nbsp;
  <a href="https://github.com/vlang/v-mascot"><img src="https://raw.githubusercontent.com/vlang/v-mascot/master/veasel.svg" width="48" alt="Veasel mascot"></a>
  <p>Official brand assets: <a href="https://github.com/vlang/v-logo">vlang/v-logo</a> and <a href="https://github.com/vlang/v-mascot">vlang/v-mascot</a>.</p>
</div>
