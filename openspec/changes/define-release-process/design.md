# Design

## Context

See `proposal.md` - Why.

The build outputs already exist and are produced by dedicated wrappers: the
payload lands in `dist/git-file-shard.exe`, the installers in `bin/`, and the
Python distribution in `dist/`. The dev container image is exported by
`util/build-devcontainer-image.bat`, which resolves its compose files and its
output folder relative to the repository root. 7-Zip is already a de facto
dependency: `pack-symbols-windows-wixpdb.bat` needs it, and it is installed on
the Windows CI image.

`out/`, `bin/` and `dist/` are git-ignored, so nothing here can be validated by
inspecting the repository alone; every requirement is verified by running the
pipeline.

## Goals / Non-Goals

**Goals:**

- One entry point per system that a maintainer and CI both call, so the release
  contents cannot drift between local runs and CI.
- Artifact names that carry version, component, system and architecture, so two
  releases and two architectures can coexist in one download folder.
- Fail fast: an architecture mismatch or a missing tool must stop the run before
  an artifact with a misleading name is written.

**Non-Goals:**

- Implementing the macOS and Linux rework. The PKG, DMG and DEB artifacts are
  built by shell scripts that can only be verified on a matching host, so this
  change specifies their target state and records the tasks, while the scripts
  themselves are rewritten later on those hosts.
- Publishing to a package index or a container registry. The pipeline produces
  files; distribution stays manual or CI-defined.
- Cross-architecture releases from one host. PyInstaller does not cross-compile,
  so the architecture argument selects the wrappers and the payload guard
  rejects a mismatch; it does not make an arm64 build possible on x64.

## Decisions

### The architecture is an argument of the pipeline, not part of its name

`pack-release-windows.bat <version> <x64|arm64>` selects
`build-installer-windows-{exe,msi}-<arch>.bat` and
`pack-bundle-windows-<arch>.bat`, and validates the value up front.

*Alternative*: one script per architecture (`pack-release-windows-x64.bat`).
Rejected: the body would be duplicated and the architecture would appear twice
in the command, while the `pack-bundle-windows-<arch>` and
`build-installer-windows-*-<arch>` wrappers already carry it in their names.

### Build outputs are split by architecture into `bin/<arch>/`

Every build step writes under `bin/<arch>/`: the Inno EXE to
`bin/<arch>/GitFileShardPlugin.exe`, the WiX MSI to
`bin/<arch>/<locale>/GitFileShardPlugin.msi`, and the staged payload to
`bin/<arch>/git-file-shard.exe`. The architecture is a directory, not a part of
the file name.

*Alternative*: keep everything flat in `bin/` and encode the architecture in the
file name (`GitFileShardPlugin.<arch>.exe`, `<culture>/GitFileShardPlugin.<arch>.msi`).
Rejected: two problems. The payload has a fixed file name, so an x64 and an arm64
payload cannot coexist in `bin/` — the bundle step had to guess which architecture
the file at `dist/git-file-shard.exe` (or `bin/git-file-shard.exe`) belonged to,
and a stale build of the other architecture produced an archive named after the
wrong one. And the MSI localized folders (`en-US/`, `ru-RU/`) mixed locales with
architectures in one level, so the symbols step had to walk `bin/*/*.wixpdb` and
still could not tell which platform a symbol database came from. With
`bin/<arch>/` the path states the architecture once, the pack steps read it from
the directory instead of re-deriving it, and two architectures build into
separate trees without overwriting each other.

### The version enters at pack time, not at build time

Every build step writes a version-less artifact under `bin/<arch>/`
(`GitFileShardPlugin.exe`, `<locale>/GitFileShardPlugin.msi`), and the `pack-*`
wrappers add the version while copying into `out/<version>/`.

*Alternative*: keep the version in the build output name, as the macOS PKG and
DMG scripts do today (`GitFileShardPlugin.v$VERSION.$ARCH.pkg`). Rejected: the
build directory then holds one file per version, so rebuilding for a new version
leaves stale artifacts, and the PKG script already has to strip and re-add the
`v` prefix because the tag name carries it while the installer version must not.
Moving the version to the pack step gives every system the same rule: build
outputs are version-independent, the release copy is versioned.

### The release version is the Git tag name

The pipelines take the tag name verbatim (`v0.1.0`), so the release directory is
`out/v0.1.0/` and artifact names carry `-v0.1.0-`. Formats that cannot hold a
`v` use the same version without it: the wheel keeps `0.1.0` from
`pyproject.toml`, and the Debian `Version` field and file name must start with a
digit, which `src/installer_linux_deb/build.sh` already enforces.

*Alternative*: pass `0.1.0` and let each script add the `v`. Rejected: the tag
is what a release is identified by, and every caller (CI, local run, release
notes) already has it; deriving it in the scripts means the `v` prefix is
re-implemented per platform, as the PKG build does now.

### Packaging copies out of `bin/` and `dist/` instead of moving

The pack steps copy, so a failed release can be re-run without rebuilding and
`bin/` stays usable for a manual install test. Only the two archive steps write
into the build directory first and then move the archive into `out/`, because
7-Zip writes next to the files it archives.

*Alternative*: move the build outputs, as the boilerplate repository does.
Rejected: it destroys `bin/`, and the MSI/EXE build takes longer to repeat than
the copy.

### The payload bundle is a zip on Windows and a tar.gz elsewhere

The payload has a fixed file name and is not an installer, so the archive is the
only place where its architecture and version can be encoded. Keeping
`git-file-shard.exe` (or `git-file-shard` on macOS and Linux) at the root means
unpacking reproduces `dist/`. Every system ships a bundle, so the payload is
available without running an installer.

The format follows the platform: zip on Windows, where it is the native
download format and the archiver is 7-Zip, and gzip-compressed tar on macOS and
Linux, where `tar` is the stock tool and preserves the executable bit on
unpacking. A zip would need a working `unzip` and would lose or misreport the
permission bits on some tools.

*Alternative*: publish the bare executable under the decorated name. Rejected:
the executable name is what Git resolves for the `git file-shard` subcommand,
so a decorated name would break the documented installation step.

*Alternative*: use zip on every system. Rejected: macOS and Linux hosts unpack
archives with `tar` out of the box, and a tar archive keeps the executable bit
without an extra extraction flag.

### The Windows archives use zip for the bundle and 7z for the symbols

The payload bundle is a user-facing download, so it uses the native archive of
its platform: zip on Windows, tar.gz on macOS and Linux. The symbols archive is
a Windows-only internal debugging artifact and 7-Zip is needed anyway for it, so
7z keeps one archiver for both Windows archives.

*Alternative*: zip for both Windows archives. Rejected: it would not remove the
7-Zip dependency and 7z compresses the symbol databases better.

### The pipeline runs from the repository root

`pack-release-windows.bat` changes into the repository root for the whole run
and restores the previous directory on every exit path. The dev container helper
and the compose files resolve relative paths, so running from another directory
would silently write to the wrong place.

*Alternative*: make every helper path-independent. Rejected: it is a larger
change than the release work needs, and the helpers are documented as run from
the repository root.

### Each pack step owns only its own artifacts

A pack step deletes and rewrites its own output for the version, and does not
clear the release directory. The pipeline therefore leaves artifacts of other
architectures or earlier runs untouched.

*Alternative*: wipe `out/<version>/` at the start of the pipeline. Rejected: it
would delete an arm64 release when an x64 release of the same version is packed
afterwards, and the pipeline cannot rebuild the other architecture on the same
host.

### CI calls the pipeline and uploads the release directory

The EXE and MSI jobs collapse into one job that runs the pipeline and uploads
`out/<version>/`. The version is the Git tag of the build, so CI invokes exactly
the command a maintainer runs on a host: the tag name (`v0.1.0`) goes to the
pipeline unchanged and names both the release directory and the artifact
versions.

*Alternative*: keep a hardcoded `PLUGIN_VERSION` in the workflow. Rejected: it
duplicates the version in a second place and lets the workflow publish artifacts
named after something other than the tag they were built from.

*Alternative*: derive the version inside the wrappers from `git describe`.
Rejected: the scripts would then disagree with an explicit local run, and a
build from an untagged commit would silently pick a different name than the
caller asked for.

### `pyproject.toml` keeps the PEP 440 version

The project metadata stays at `0.1.0`, without the `v`, because PEP 440 is the
only form the Python packaging tooling accepts. The release tag and the package
version are therefore two representations of the same release: `v0.1.0` names
the directory and the packaged artifacts, `0.1.0` names the sdist, the wheel and
the metadata inside them.

*Alternative*: write `v0.1.0` into `pyproject.toml`. Rejected: `uv build` fails
on a non-PEP 440 version, so the Python distribution could not be produced at
all.

## Risks / Trade-offs

- [The release version can disagree with `pyproject.toml`] → by design the two
  differ only by the tag prefix: `v0.1.0` for the release, `0.1.0` for the
  Python distribution. `out/v0.1.0/` therefore holds
  `git_file_shard-0.1.0.whl`, which is correct and expected. A local test run
  may use any tag-shaped string, so `out/v0.1.0-test/` holds the same wheel.
- [7-Zip becomes a hard build requirement] → the pack steps fail with an
  actionable message instead of writing a partial archive, and the dependency is
  documented next to Inno Setup and the .NET SDK.
- [CI keeps only the x64 release] → arm64 artifacts stay a local build; the
  pipeline accepts `arm64` and the payload guard makes a wrong-host run fail
  loudly rather than mislabel the artifact.
- [A renamed artifact breaks an external link] → the dev container archive, the
  Windows artifact paths and, after the macOS/Linux rework, the PKG, DMG and DEB
  names change; the renames are marked **BREAKING** in the proposal and covered
  by the documentation tasks.
- [macOS and Linux scripts drift from the spec while the tasks stay open] → the
  spec is the contract; the tasks are written down in this change so the rework
  on those hosts follows the same rules instead of inventing new names.
- [`pack-release-windows` takes minutes and rebuilds everything] → acceptable for
  a release entry point; individual wrappers remain available for iteration.

## Migration Plan

1. Add the new wrappers next to the old ones and verify them against the current
   build outputs.
2. Move the Windows build outputs into `bin/<arch>/` (`Setup.iss` `OutputDir`,
   the WiX `OutputName` and output path, the build wrappers and the pack steps
   that read them).
3. Rename the Windows build wrappers and the architecture detection helper, and
   update the call sites, `AGENTS.md` and the OpenSpec context.
4. Rename the dev container archive.
5. Switch the CI workflow to the pipeline and to the tag-derived version.
6. Drop the old wrapper names once nothing references them.
7. On a macOS host: drop the version from the PKG and DMG build output names,
   add the `pack-*.sh` wrappers and `pack-release-macos.sh`.
8. On a Linux host: add `pack-*.sh` wrappers and `pack-release-linux.sh`.

Steps 1-6 land in this change. Steps 7-8 are recorded as open tasks because they
cannot be verified on a Windows host.

Rollback is a revert of the commit: the old wrappers and artifact names come
back, and `out/` is git-ignored, so no released file has to be rewritten.

## Open Questions

- Whether the release pipeline should reject a `<version>` that does not match
  the tag shape (`v<semver>`). Deferred: the local runs used to verify the
  pipeline pass `v0.1.0-test`, and a strict check would block them without
  catching a real mistake, since the tag itself is the input.
