# Distro-agnostic Prefix architecture

## Mission

Construct a target distribution's own Prefix environment through a shared,
provider-neutral request/result contract and target-specific native adapters.
The common engine coordinates selection, isolation, provenance, and artifact
verification; it does not replace each distribution's package manager or
bootstrap model.

## Terminology

- **Host distribution:** the environment in which a build worker runs.
- **Target distribution:** the distribution whose Prefix environment is being
  constructed.
- **Stage3 input:** an optional, immutable rootfs/bootstrap artifact for the
  exact target tuple.
- **Prefix:** the target-owned software environment and package database
  produced by its native adapter under a declared prefix root.

The existing build.sh currently conflates the host/Stage3 base and target
Prefix identity. It accepts a distro name, but always executes Gentoo's
bootstrap-prefix.sh and Portage. This legacy behavior is not the desired
generic contract.

## Common request

A future versioned request must identify:
- target distribution, release, architecture, and ABI;
- Prefix profile and requested package set;
- exact Stage3/bootstrap source identity and digest, if used;
- adapter ID and immutable adapter/recipe revision;
- repository snapshot/trust metadata and toolchain identity;
- isolated workspace, resource limits, and network policy.

The request must not accept arbitrary shell fragments, host paths, credentials,
or unreviewed package-manager commands.

## Adapter responsibilities

Each target adapter owns its own:
- bootstrap method and package-manager invocation;
- repository configuration, trust roots, and immutable package metadata;
- package database format and dependency resolution;
- architecture/ABI mapping and filesystem layout;
- package selection, lifecycle operations, and cleanup;
- output manifest fields and target-specific validation.

The common engine owns:
- strict request validation and adapter capability negotiation;
- source lock and input digest verification;
- disposable workspace lifecycle and resource/network policy;
- deterministic plan generation and normalized results;
- output validation, SHA-256 digests, provenance, and audit evidence.

A distro name in a CLI or filename is not evidence that an adapter exists.
Unsupported targets must return an explicit unsupported/not-implemented
result. Never build one distribution's environment and relabel it as another.

## Gentoo boundary

Gentoo Prefix/Portage is a valid optional implementation, but it is not the
universal Prefix mechanism. Gentoo-specific bootstrap scripts, ebuilds,
Manifest formats, package names, and directory layouts must remain inside
the Gentoo adapter.

## Stage3 integration

When Stage3 is used, the adapter must consume an exact artifact identity:
repository, immutable source commit, target distro/release/architecture,
artifact path, SHA-256 digest, and provenance manifest. A floating
releases/latest URL is not sufficient for reproducible construction.

The Prefix result must record the exact Stage3 input digest and target tuple.
The Stage3 artifact is an input, not a substitute for the Prefix adapter.

## Security and isolation

- Build only inside a disposable worker and a unique per-run workspace.
- No host-global writes such as /usr/local installation.
- No host package installs, binfmt registration, service restart, or host
  device mounts from an adapter.
- No host home directory, SSH agent, cloud credentials, or forge credentials
  in the build workspace.
- Pin bootstrap scripts, patches, package snapshots, and toolchain inputs.
- Validate output paths and symlinks before packaging.
- Keep build, qualification, signing, publication, mirroring, and deployment
  as distinct lifecycle states.

## Current status

The current script is a legacy Gentoo Prefix implementation. The advertised
--distro values do not yet select distro-native Prefix adapters. The adapter
matrix in [adapter-matrix.md](adapter-matrix.md) is deliberately conservative
and must be updated only when code and target-specific tests exist.
