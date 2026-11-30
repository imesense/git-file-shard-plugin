# Spec Delta

## Purpose

Defines what a release contains, how its files are named and how the per-system
release pipeline turns build outputs into a publishable artifact set.

## ADDED Requirements

### Requirement: Release Artifact Inventory

A Windows release SHALL consist of the PyInstaller payload bundle, the Inno
Setup EXE installer, one WiX MSI per supported culture, the WiX symbol
databases, the Python source distribution and wheel, and the development
container image archive. A release SHALL NOT omit any of these artifacts.

#### Scenario: Complete Windows release

- **WHEN** a Windows release is produced for a version and an architecture
- **THEN** the release directory contains the payload bundle, the EXE
      installer, one MSI per culture, the symbols archive, the source
      distribution, the wheel and the container image archive

#### Scenario: Missing build output

- **WHEN** a release step finds no build output for an artifact it must pack
- **THEN** it exits with a non-zero status and an error naming the build
      command that produces the missing output

### Requirement: macOS and Linux Artifact Inventory

A macOS release SHALL consist of the PyInstaller payload bundle, the PKG
installer and the DMG image, and a Linux release SHALL consist of the
PyInstaller payload bundle and the Debian package. Both SHALL also carry the
Python source distribution, the wheel and the development container image
archive, like a Windows release.

#### Scenario: Complete macOS release

- **WHEN** a macOS release is produced for a version and an architecture
- **THEN** the release directory contains the payload bundle, the PKG installer,
      the DMG image, the source distribution, the wheel and the container image
      archive

#### Scenario: Complete Linux release

- **WHEN** a Linux release is produced for a version and an architecture
- **THEN** the release directory contains the payload bundle, the Debian
      package, the source distribution, the wheel and the container image
      archive

### Requirement: Artifact Naming Scheme

Packaged artifacts SHALL be named
`<name>-<version>-<component>-<system>-<arch>[-<detail>].<ext>`, where `<name>`
is the project name `git-file-shard-plugin`, `<version>` is the release version
as passed to the pipeline, and `<arch>` is the payload architecture of the
system (`x64`/`arm64` on Windows, `arm64`/`x86_64` on macOS, `amd64`/`arm64` on
Linux).

#### Scenario: Windows installer names

- **WHEN** the x64 installers are packed for version `v0.1.0`
- **THEN** the release contains
      `git-file-shard-plugin-v0.1.0-installer-windows-x64.exe` and
      `git-file-shard-plugin-v0.1.0-installer-windows-x64-en-US.msi`

#### Scenario: Symbols and payload names

- **WHEN** the x64 payload and symbols are packed for version `v0.1.0`
- **THEN** the release contains
      `git-file-shard-plugin-v0.1.0-bundle-windows-x64.zip` and
      `git-file-shard-plugin-v0.1.0-symbols-windows-x64-wixpdb.7z`

#### Scenario: macOS and Linux payload bundle names

- **WHEN** the macOS arm64 and Linux amd64 payloads are packed for version
      `v0.1.0`
- **THEN** the release contains
      `git-file-shard-plugin-v0.1.0-bundle-macos-arm64.tar.gz` and
      `git-file-shard-plugin-v0.1.0-bundle-linux-amd64.tar.gz`

#### Scenario: macOS installer names

- **WHEN** the arm64 macOS installers are packed for version `v0.1.0`
- **THEN** the release contains
      `git-file-shard-plugin-v0.1.0-installer-macos-arm64.pkg` and
      `git-file-shard-plugin-v0.1.0-installer-macos-arm64.dmg`

#### Scenario: Component before system

- **WHEN** any packaged artifact name is inspected
- **THEN** the component segment precedes the system segment and the
      architecture segment, and the locale, when present, is the last segment

### Requirement: Build Output Layout

A build step SHALL write its artifact under `bin/<arch>/`, and an artifact that
varies by culture SHALL go to `bin/<arch>/<locale>/`. The architecture and the
culture SHALL therefore never appear in the file name, because the path already
carries them.

#### Scenario: Windows EXE build output

- **WHEN** the Inno Setup installer is built for `x64`
- **THEN** the build directory holds `bin/x64/GitFileShardPlugin.exe`

#### Scenario: Windows MSI build output

- **WHEN** the WiX installers are built for `x64`
- **THEN** the build directory holds
      `bin/x64/en-US/GitFileShardPlugin.msi`,
      `bin/x64/ru-RU/GitFileShardPlugin.msi` and one `.wixpdb` per culture
      next to each MSI

#### Scenario: Payload build output

- **WHEN** the plugin payload is bundled for `x64`
- **THEN** the build directory holds `bin/x64/git-file-shard.exe`
- **AND** the architecture of the payload can be read from its path, so packing
      never has to guess it

#### Scenario: macOS and Linux payload build output

- **WHEN** the plugin payload is bundled on macOS or Linux for the host
      architecture
- **THEN** the build directory holds `bin/<arch>/git-file-shard` without a file
      name extension
- **AND** the architecture of the payload can be read from its path, so packing
      never has to guess it

#### Scenario: Architectures do not overwrite each other

- **WHEN** the installers are built for `x64` and then for `arm64`
- **THEN** both outputs remain under their own `bin/<arch>/` directory

### Requirement: Build Outputs Are Version-Independent

A build step SHALL write its artifact under `bin/<arch>/` without the release
version in the file name, so the same build output can be packed into any
release version. The release version SHALL be added only when the artifact is
packed into the release directory.

#### Scenario: Windows build output

- **WHEN** the Windows installers are built for `x64`
- **THEN** the build directory holds `bin/x64/GitFileShardPlugin.exe` and
      `bin/x64/<locale>/GitFileShardPlugin.msi` without a version segment

#### Scenario: macOS build output

- **WHEN** the macOS installers are built for `arm64`
- **THEN** the build directory holds `bin/arm64/GitFileShardPlugin.pkg` and
      `bin/arm64/GitFileShardPlugin.dmg` without a version segment

#### Scenario: Version added at pack time

- **WHEN** a version-less build output is packed for version `v0.1.0`
- **THEN** the released copy carries `v0.1.0` in its name while the build
      output under `bin/<arch>/` keeps its version-less name

### Requirement: Name Format Exceptions

Artifacts whose file name format is defined by an external specification SHALL
keep that format, and artifacts that exist for a single platform SHALL omit the
system segment.

#### Scenario: Python distribution names

- **WHEN** the Python distribution is packed for version `v0.1.0`
- **THEN** the release contains `git_file_shard-0.1.0.tar.gz` and
      `git_file_shard-0.1.0-py3-none-any.whl` without project, platform or
      `v` prefixes

#### Scenario: Debian package name

- **WHEN** the Debian package is packed for version `v0.1.0`
- **THEN** the release contains `git-file-shard_0.1.0_<distro>_<arch>.deb`
      without a `v` prefix, because the Debian policy name and the `Version`
      field must start with a digit

#### Scenario: Development container archive name

- **WHEN** the development container image is exported for version `v0.1.0`
- **THEN** the archive is named
      `git-file-shard-plugin-v0.1.0-devcontainer-image.tar` without a system
      segment and without repeating the project name

### Requirement: Release Version Format

The release version SHALL be the Git tag name of the release (`v<semver>`) and
SHALL be passed verbatim to the release commands. It SHALL name the release
directory `out/<version>/` and the version segment of every packaged artifact.
Contexts with their own version format SHALL use the same version without the
leading `v`.

#### Scenario: Release directory and artifact names

- **WHEN** the release commands run with version `v0.1.0`
- **THEN** the artifacts are written under `out/v0.1.0/`
- **AND** every packaged artifact name contains `-v0.1.0-`

#### Scenario: Version without the tag prefix

- **WHEN** an artifact requires a version that cannot carry a `v` prefix, such
      as a wheel or a Debian package
- **THEN** the same version is used without the leading `v` in that name and in
      the embedded metadata

#### Scenario: Project metadata version

- **WHEN** the release is built for tag `v0.1.0`
- **THEN** `pyproject.toml` keeps the PEP 440 version `0.1.0` without the `v`
      prefix, so the sdist and wheel names stay valid for the Python packaging
      tooling

### Requirement: Release Output Layout

Every packaged artifact SHALL be written to `out/<version>/`, where `<version>`
is the release version as passed to the pipeline. Build outputs under
`bin/<arch>/` and `dist/` SHALL remain in place and SHALL NOT be consumed by
the packaging step.

#### Scenario: Release directory

- **WHEN** the Windows release is packed for version `v0.1.0`
- **THEN** every artifact is written under `out/v0.1.0/`
- **AND** the build outputs under `bin/<arch>/` and the payload under `dist/`
      still contain what they held before

#### Scenario: Repeated run

- **WHEN** a packaging step runs twice for the same version
- **THEN** the artifact is replaced rather than duplicated or appended to

### Requirement: Payload Architecture Guard

A step that packages a Windows payload SHALL verify the payload machine type
before producing an artifact and SHALL fail without writing the artifact when
it does not match the architecture named by the requested build directory.

#### Scenario: Matching architecture

- **WHEN** the arm64 payload packager reads `bin/arm64/git-file-shard.exe`
- **THEN** the payload machine type matches the path and the artifact is
      produced with `arm64` in its name

#### Scenario: Mismatched architecture

- **WHEN** the arm64 payload packager finds a payload built for `x64`
- **THEN** it exits with a non-zero status and an error naming both
      architectures
- **AND** no artifact is written to the release directory

### Requirement: Payload Bundle Archive

The payload bundle SHALL contain the payload executable at its root, so
unpacking it reproduces the `dist/` layout the plugin expects. A Windows
bundle SHALL be a zip archive; a macOS or Linux bundle SHALL be a gzip-compressed
tar archive, so the executable keeps its permission bits and the archive is
unpacked with the stock tooling of the system.

#### Scenario: Windows bundle contents

- **WHEN** the Windows payload bundle archive is listed
- **THEN** it contains `git-file-shard.exe` at the archive root and nothing
      else

#### Scenario: macOS and Linux bundle contents

- **WHEN** the macOS or Linux payload bundle archive is listed
- **THEN** it contains `git-file-shard` at the archive root and nothing else
- **AND** the unpacked file is executable without changing its permissions

### Requirement: Symbols Archive Contents

The symbols archive SHALL contain only the WiX symbol databases, with the
culture directories preserved, and SHALL NOT contain installers or any other
file from the build output directory.

#### Scenario: Symbols archive contents

- **WHEN** the symbols archive for the x64 build is listed
- **THEN** it contains `en-US/GitFileShardPlugin.wixpdb` and
      `ru-RU/GitFileShardPlugin.wixpdb` and no MSI files

### Requirement: Release Pipeline Entry Point

The repository SHALL provide one release pipeline command per system that
builds and packs every artifact of that system for a given version and
architecture, and that stops at the first failing step.

#### Scenario: Windows release pipeline

- **WHEN** the Windows release pipeline runs for version `v0.1.0` and
      architecture `x64` on a host with the required tools
- **THEN** it builds the payload, the installers, the Python distribution and
      the container image, packs them into `out/v0.1.0/`, and exits with a zero
      status

#### Scenario: macOS and Linux release pipelines

- **WHEN** a macOS or Linux host runs the release pipeline of its system for a
      version and an architecture
- **THEN** it builds the payload, the system installers and packs them together
      with the Python distribution and the container image into `out/<version>/`
- **AND** it stops at the first failing step like the Windows pipeline

#### Scenario: Unsupported architecture

- **WHEN** the Windows release pipeline is invoked with an architecture other
      than `x64` or `arm64`
- **THEN** it prints the usage and exits with a non-zero status before building
      anything

#### Scenario: Failing step

- **WHEN** any step of the pipeline fails
- **THEN** the pipeline exits with a non-zero status without running the
      remaining steps
- **AND** the working directory it was invoked from is restored

### Requirement: Packaging Tool Discovery

A packaging step that requires 7-Zip SHALL locate `7z.exe` in
`%ProgramFiles%\7-Zip` first and on `PATH` second, and SHALL fail with an
actionable error when neither contains it.

#### Scenario: 7-Zip available

- **WHEN** a packaging step runs on a host with 7-Zip installed in
      `%ProgramFiles%\7-Zip`
- **THEN** the archives are produced without further configuration

#### Scenario: 7-Zip missing

- **WHEN** a packaging step runs on a host without `7z.exe` in either location
- **THEN** it exits with a non-zero status and an error naming 7-Zip and `PATH`
- **AND** no partial archive is written to the release directory

### Requirement: CI Publication of the Release

The build workflow SHALL produce the Windows release through the release
pipeline and SHALL publish the contents of the release directory as its
artifact, instead of uploading individual build outputs.

#### Scenario: Workflow artifact contents

- **WHEN** the Windows installer job of the build workflow completes
- **THEN** the uploaded workflow artifact contains the files of
      `out/<version>/` for the built architecture

#### Scenario: Version comes from the Git tag

- **WHEN** the workflow runs for the Git tag `v0.1.0`
- **THEN** it passes `v0.1.0` to the release pipeline unchanged
- **AND** the uploaded files live under `out/v0.1.0/` and carry `-v0.1.0-` in
      their names, exactly as a local run of the same command

#### Scenario: Pipeline failure surfaces in CI

- **WHEN** the release pipeline fails inside the workflow
- **THEN** the job fails and no release artifact is uploaded
