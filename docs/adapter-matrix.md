# Prefix adapter capability matrix

This matrix distinguishes the current legacy implementation from the desired
distro-native target adapters. A distro name accepted by the legacy script is
not proof of native Prefix support.

| Target | Current status | Required implementation |
|---|---|---|
| Debian | Not implemented | Debian-native bootstrap/package database adapter |
| Ubuntu | Not implemented | Ubuntu-native bootstrap/package database adapter |
| Devuan | Not implemented | Devuan-native adapter retaining its init/service semantics |
| Arch | Not implemented | Arch-native pacman/bootstrap adapter |
| Fedora | Not implemented | Fedora-native dnf/rpm adapter |
| Alpine | Not implemented | Alpine-native apk adapter |
| Void | Not implemented | Void-native xbps adapter |
| openSUSE | Not implemented | openSUSE-native zypper/rpm adapter |
| Gentoo | Legacy Gentoo Prefix path exists; not yet qualified as a generic adapter | Isolate Gentoo bootstrap/Portage behavior behind an optional adapter |

A target may be changed to implemented only after its adapter:
1. declares an immutable recipe and package repository snapshot;
2. passes offline contract and fixture tests;
3. builds in a disposable isolated worker;
4. emits a target-correct manifest and verified artifact digest;
5. passes target-specific install/runtime/package-database validation.

Unsupported or unimplemented targets must fail closed. Do not silently
substitute the Gentoo implementation.
