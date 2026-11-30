# Proposal

## Why

The repository builds a PyInstaller payload, two Windows installers, a dev
container image and a Python distribution, but nothing defines what a release
actually contains or how the files are named. Artifact names grew ad hoc:
installers are `bin/GitFileShardPlugin.<arch>.exe`, the payload is a bare
`dist/git-file-shard.exe`, the Python package follows PEP 625, and the dev
container archive mixes the project name with the Docker tag. Nothing collects
them into a single release folder, so the "release" step exists only as a list
of commands in `AGENTS.md` and as ad-hoc `path:` lists in CI.

This change turns that implicit knowledge into a capability: one naming scheme,
one artifact inventory, one pipeline entry point per system, and CI that
publishes the result of the pipeline instead of individual build outputs.

## What Changes

- Add `util/build-bundle.bat` (locked `uv sync` plus PyInstaller) and
  `util/build-package-python.bat` (`uv build`) as the two build entry points
  that do not belong to a specific installer; the macOS and Linux rework adds
  the matching `util/build-bundle.sh`.
- Add the `pack-*` wrappers that copy or archive build outputs into
  `out/<version>/` under the release naming scheme:
  `pack-bundle-windows[-<arch>].bat`, `pack-installer-windows-exe.bat`,
  `pack-installer-windows-msi.bat`, `pack-symbols-windows-wixpdb.bat` and
  `pack-package-python.bat`.
- Add `util/pack-release-windows.bat <version> <x64|arm64>` as the single
  entry point for a Windows release: build payload, pack payload, build and
  pack installers, build and pack the Python distribution, build and export
  the dev container image.
- Define the artifact naming scheme
  `<name>-<version>-<component>-<system>-<arch>[-<detail>]` for packaged
  artifacts on every system, with documented exceptions: sdist and wheel keep
  their PEP 517/625 names, the Debian package keeps the policy name
  `<package>_<version>_<distro>_<arch>.deb`, and the dev container archive
  carries no system segment.
- Define the build output layout: every build step writes to `bin/<arch>/`, and
  an artifact that varies by culture goes to `bin/<arch>/<locale>/`, so the
  architecture and the culture live in the path instead of the file name.
  `Setup.iss`, the WiX project and the build wrappers are reworked to write
  there, and the payload is staged as `bin/<arch>/git-file-shard.exe`.
- Define the release version as the Git tag name (`v<semver>`), passed verbatim
  to the release commands: it names the release directory `out/<tag>/` and the
  `<version>` segment of every packaged artifact. Contexts with their own
  version format, such as PEP 440 or the Debian `Version` field, use the same
  version without the leading `v`.
- Define the artifact inventory per system: payload bundle (`zip` on Windows,
  `tar.gz` on macOS and Linux), EXE installer, MSI per culture and WiX symbols
  (`7z`) for Windows; PKG and DMG for macOS; DEB for Linux; plus the sdist, the
  wheel and the dev container image (`tar`) for every release.
- Define that every wrapper that packages a Windows payload verifies its PE
  architecture and refuses to produce an artifact on a mismatch.
- **BREAKING**: the Windows build wrappers are renamed from
  `util/build-exe-<arch>.bat`, `util/build-msi-<arch>.bat` and
  `util/_build-windows-installer.bat` to
  `util/build-installer-windows-exe-<arch>.bat`,
  `util/build-installer-windows-msi-<arch>.bat` and
  `util/build-installer-windows.bat`, and
  `util/detect-payload-arch.ps1` becomes
  `util/detect-payload-architecture.ps1`.
- **BREAKING**: the Windows build outputs move from `bin/GitFileShardPlugin.<arch>.exe`
  and `bin/<culture>/GitFileShardPlugin.<arch>.msi` to
  `bin/<arch>/GitFileShardPlugin.exe` and
  `bin/<arch>/<locale>/GitFileShardPlugin.msi`; the architecture is dropped
  from the file names because the directory already carries it.
- **BREAKING**: the dev container archive is renamed from
  `git-file-shard-plugin-devcontainer-<version>-devcontainer-image.tar` to
  `git-file-shard-plugin-<version>-devcontainer-image.tar`.
- Specify the same treatment for the macOS and Linux artifacts, so the scheme
  is defined for the whole project: PKG and DMG become
  `git-file-shard-plugin-<version>-installer-macos-<arch>.{pkg,dmg}`, the
  payload bundle becomes
  `git-file-shard-plugin-<version>-bundle-macos-<arch>.tar.gz` and
  `git-file-shard-plugin-<version>-bundle-linux-<arch>.tar.gz`, the
  Debian package keeps its policy name, and the shell wrappers are renamed to
  the `<action>-<component>-<system>-<detail>.sh` convention.
- Make the macOS build scripts follow the same split as Windows: `build.sh`
  writes a version-less artifact to `bin/` (`GitFileShardPlugin.<arch>.pkg`,
  `GitFileShardPlugin.<arch>.dmg`), and the new `pack-*` wrappers add the
  version when copying into `out/<version>/`. Today the version is baked into
  the build output name, and the PKG build prefixes it with `v` itself.
- Defer the macOS and Linux script rework to hosts of those systems: the
  current change runs on Windows and only records the tasks, because the PKG,
  DMG and DEB builds cannot be verified anywhere else.
- CI builds and publishes the Windows release through the pipeline and uploads
  `out/<version>/` instead of individual `bin/` paths, taking the version from
  the Git tag of the build, so CI runs the same command a maintainer runs
  locally. `pyproject.toml` keeps a PEP 440 version without the `v` prefix,
  because that is the only form the Python packaging tooling accepts.
- Record the scheme in `AGENTS.md`, `README.md` and the OpenSpec project
  context.

## Capabilities

### New Capabilities

- `release-packaging`: the release artifact inventory, the artifact naming
  scheme and its documented exceptions, the per-system release pipeline entry
  points, the payload architecture guard and the CI publication of the
  pipeline output.

### Modified Capabilities

- `innosetup-installer`: the Build Reproducibility requirement moves the build
  output under `bin/<arch>/`, requires the payload as
  `bin/<arch>/git-file-shard.exe` and renames the wrapper scripts.
- `wix-installer`: the Build Reproducibility requirement moves the build output
  under `bin/<arch>/<culture>/`, requires the payload as
  `bin/<arch>/git-file-shard.exe` and renames the wrapper scripts.

`devcontainer` keeps its requirements: the dev container rename touches only
the archive name, which the `devcontainer` spec deliberately leaves
unspecified. `release-packaging` owns what a release contains and how its files
are named, while the installer capabilities keep describing how a single
artifact is built.

## Impact

- Affected code: `util/build-bundle.bat` (new),
  `util/build-package-python.bat` (new), `util/pack-*.bat` (new),
  `util/build-installer-windows.bat`,
  `util/build-installer-windows-exe-{x64,arm64}.bat`,
  `util/build-installer-windows-msi-{x64,arm64}.bat`,
  `util/detect-payload-architecture.ps1`, `util/build-devcontainer-image.bat`.
  Follow-up on macOS and Linux hosts: `util/build-pkg-*.sh`,
  `util/build-dmg-*.sh`, `util/build-deb-*.sh`,
  `src/installer_macos_pkg/build.sh`, `src/installer_macos_dmg/build.sh`,
  `src/installer_linux_deb/build.sh` and the new `pack-*.sh` wrappers
  (including `util/build-bundle.sh`, `pack-bundle-macos.sh` and
  `pack-bundle-linux.sh`).
- Removed: `util/_build-windows-installer.bat`, `util/build-exe-*.bat`,
  `util/build-msi-*.bat`, `util/detect-payload-arch.ps1`.
- Affected CI: `.github/workflows/build-application.yml`.
- Affected documentation: `AGENTS.md`, `README.md`, `openspec/config.yaml`.
- Artifact names change for the dev container archive and for every Windows
  artifact that moves into `out/<version>/`; any download page or release note
  that references `bin/GitFileShardPlugin.<arch>.exe`,
  `bin/<culture>/GitFileShardPlugin.<arch>.msi` or the old dev container
  archive name must be updated.
- No new runtime dependencies: `7-Zip` becomes a build requirement on Windows
  (taken from `%ProgramFiles%\7-Zip`, then `PATH`), next to Inno Setup 7, the
  .NET 8 SDK and Docker.
- macOS and Linux scripts are specified here but not implemented: their rework
  needs a matching host, so the tasks stay open until someone runs them there.
  Windows is the only system whose pipeline and artifacts are completed and
  verified by this change.
