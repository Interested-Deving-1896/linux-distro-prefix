# linux-distro-prefix

[![Built with Ona](https://ona.com/build-with-ona.svg)](https://app.ona.com/#https://github.com/Interested-Deving-1896/linux-distro-prefix) [![KDE Eco](https://img.shields.io/badge/KDE%20Eco-certified-brightgreen?logo=kde&logoColor=white&style=flat-square)](https://eco.kde.org/) [![Blue Angel](https://img.shields.io/badge/Blue%20Angel-DE--UZ%20215-0055a4?style=flat-square)](https://www.blauer-engel.de/en/certification/criteria)

<!-- AI:start:what-it-does -->
A distribution-agnostic Prefix construction engine. Each supported target distribution must construct and produce its own Prefix through a distro-native adapter for bootstrap, package management, repositories, ABI, filesystem layout, and lifecycle. Gentoo Prefix/Portage is an optional adapter, not the common implementation.
<!-- AI:end:what-it-does -->

## Architecture

<!-- AI:start:architecture -->
See [docs/architecture.md](docs/architecture.md) and [docs/adapter-matrix.md](docs/adapter-matrix.md).

**Current implementation warning:** the existing build.sh is still a legacy Gentoo Prefix builder. Its --distro value selects a Stage3 base, but the script always runs Gentoo's bootstrap-prefix.sh and Portage. It does not yet construct native Prefix environments for Debian, Ubuntu, Devuan, Arch, Fedora, Alpine, Void, or openSUSE. Do not treat the advertised distro list as implemented Prefix support.
<!-- AI:end:architecture -->

## Install

<!-- Add installation instructions here. This section is yours — the AI will not modify it. -->

```bash
git clone https://github.com/Interested-Deving-1896/linux-distro-prefix.git
cd linux-distro-prefix
```

## Usage

<!-- Add usage examples here. This section is yours — the AI will not modify it. -->

## Configuration

<!-- Document configuration options here. This section is yours — the AI will not modify it. -->

## CI

<!-- AI:start:ci -->
_CI documentation pending._
<!-- AI:end:ci -->

## Mirror chain

<!-- AI:start:mirror-chain -->
This repo is maintained in [`Interested-Deving-1896/linux-distro-prefix`](https://github.com/Interested-Deving-1896/linux-distro-prefix) and mirrored through:

```
Interested-Deving-1896/linux-distro-prefix  ──►  OpenOS-Project-OSP/linux-distro-prefix  ──►  OpenOS-Project-Ecosystem-OOC/linux-distro-prefix
```

Changes flow downstream automatically via the hourly mirror chain in
[`fork-sync-all`](https://github.com/Interested-Deving-1896/fork-sync-all).
Direct commits to OSP or OOC are detected and opened as PRs back to `Interested-Deving-1896`.
<!-- AI:end:mirror-chain -->

## Contributors

<!-- AI:start:contributors -->
| Contributor | Commits |
|---|---|
| [@Interested-Deving-1896](https://github.com/Interested-Deving-1896) | 177 |
| [@github-actions[bot]](https://github.com/apps/github-actions) | 1 |
<!-- AI:end:contributors -->

## Origins

<!-- AI:start:origins -->
_Original project — no upstream influences recorded._
<!-- AI:end:origins -->

## Resources

<!-- AI:start:resources -->
_No additional resource files found._
<!-- AI:end:resources -->

## Accessibility

<!-- AI:start:accessibility -->
This repo uses automated accessibility auditing via `check-accessibility.yml`.

Checks include: CODEOWNERS ownership coverage, README screen-reader compatibility,
WCAG 2.1 AA HTML compliance, audio overview (espeak-ng), and Braille output (liblouis).

Run the [Check Accessibility](https://github.com/Interested-Deving-1896/linux-distro-prefix/actions/workflows/check-accessibility.yml)
workflow to generate the first report and accessibility artifacts.
See the [W3C Web Content Accessibility Guidelines](https://www.w3.org/WAI/standards-guidelines/wcag/)
for the underlying accessibility reference.
<!-- AI:end:accessibility -->

## License

<!-- AI:start:license -->
[MIT](https://github.com/Interested-Deving-1896/linux-distro-prefix/blob/main/LICENSE) © 2026 [Interested-Deving-1896](https://github.com/Interested-Deving-1896)
<!-- AI:end:license -->
