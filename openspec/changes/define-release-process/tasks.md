# Tasks

## 1. Build entry points

- [ ] 1.1 Add `util/build-bundle.bat` that runs `uv sync --locked` and
      `uv run --locked pyinstaller git-file-shard.spec --noconfirm` from the
      repository root; verify it produces `dist/git-file-shard.exe` and returns
      zero
- [ ] 1.2 Add `util/build-package-python.bat` that runs `uv build` and reports
      the produced files; verify it produces
      `dist/git_file_shard-<version>.tar.gz` and
      `dist/git_file_shard-<version>-py3-none-any.whl`

## 2. Build output layout

- [ ] 2.1 Update `src/installer_windows_inno/Setup.iss`: `OutputDir` becomes
      `bin\<arch>` selected by the `/DArch` define and `OutputBaseFilename`
      becomes `GitFileShardPlugin` without the architecture suffix; verify
      `ISCC.exe /DArch=x64` writes `bin\x64\GitFileShardPlugin.exe` and
      `/DArch=arm64` writes `bin\arm64\GitFileShardPlugin.exe` without
      overwriting the other
- [ ] 2.2 Update `src/installer_windows_wix/GitFileShard.Installer.Wix.wixproj`:
      `OutputName` becomes `GitFileShardPlugin` without `$(Platform)`, while the
      culture subdirectories (`en-US\`, `ru-RU\`) stay; verify the build writes
      `bin\x64\en-US\GitFileShardPlugin.msi`, the matching `.wixpdb` and the
      `ru-RU` pair when the output directory is `bin\x64`
- [ ] 2.3 Stage the payload under the architecture directory: after
      `util/build-bundle.bat` produces `dist/git-file-shard.exe`, detect its PE
      architecture and copy it to `bin/<arch>/git-file-shard.exe`, keeping
      `dist/` as PyInstaller wrote it; verify an x64 build yields
      `bin/x64/git-file-shard.exe` and an arm64 build `bin/arm64/git-file-shard.exe`
- [ ] 2.4 Update `util/build-installer-windows.bat` to read the payload from
      `bin/<arch>/git-file-shard.exe`, pass `-o "%REPO_ROOT%\bin\<arch>"` to
      `dotnet build` and report the new output paths; verify the payload guard
      still aborts when the staged payload does not match the requested
      architecture

## 3. Wrapper naming

- [ ] 3.1 Rename `util/_build-windows-installer.bat` to
      `util/build-installer-windows.bat`,
      `util/build-exe-<arch>.bat` to
      `util/build-installer-windows-exe-<arch>.bat`,
      `util/build-msi-<arch>.bat` to
      `util/build-installer-windows-msi-<arch>.bat` and
      `util/detect-payload-arch.ps1` to
      `util/detect-payload-architecture.ps1`; verify
      `util\build-installer-windows-exe-x64.bat` still builds
      `bin\x64\GitFileShardPlugin.exe`
- [ ] 3.2 Rename the dev container archive to
      `git-file-shard-plugin-<version>-devcontainer-image.tar`; verify the
      script no longer repeats the project name and keeps the Docker tag
      unchanged

## 4. Pack wrappers

- [ ] 4.1 Add `util/pack-bundle-windows.bat <arch> <version>` plus
      `pack-bundle-windows-x64.bat` / `pack-bundle-windows-arm64.bat` that
      archive `bin/<arch>/git-file-shard.exe` into
      `out/<version>/git-file-shard-plugin-<version>-bundle-windows-<arch>.zip`;
      verify the archive contains only `git-file-shard.exe` at its root and that
      the arm64 wrapper aborts against an x64 payload without writing a file
- [ ] 4.2 Add `util/pack-installer-windows-exe.bat <version>`; verify it writes
      `git-file-shard-plugin-<version>-installer-windows-<arch>.exe` for every
      `bin/<arch>/GitFileShardPlugin.exe` present
- [ ] 4.3 Add `util/pack-installer-windows-msi.bat <version>`; verify it writes
      `git-file-shard-plugin-<version>-installer-windows-<arch>-<locale>.msi`
      for every `bin/<arch>/<locale>/GitFileShardPlugin.msi` present
- [ ] 4.4 Add `util/pack-symbols-windows-wixpdb.bat <version>`; verify the
      archive contains `en-US/GitFileShardPlugin.wixpdb` and
      `ru-RU/GitFileShardPlugin.wixpdb` taken from `bin/<arch>/` and no MSI
      files
- [ ] 4.5 Add `util/pack-package-python.bat <version>`; verify the sdist and
      wheel are copied to `out/<version>/` with their PEP 517/625 names
      unchanged

## 5. Release pipeline

- [ ] 5.1 Add `util/pack-release-windows.bat <version> <x64|arm64>` that runs
      the build and pack steps in order, stops at the first failure, and
      restores the caller working directory on every exit path; verify it
      rejects a missing or unsupported architecture with the usage line and a
      non-zero status before building anything
- [ ] 5.2 Verify the pipeline end to end with
      `util\pack-release-windows.bat v0.1.0-test x64`; verify
      `out\v0.1.0-test\` contains the bundle, the EXE, both MSIs, the symbols
      archive, the sdist, the wheel and the container image archive
- [ ] 5.3 Verify `util\pack-release-windows.bat v0.1.0-test arm64` aborts with
      the payload architecture error and writes no artifact

## 6. Documentation

- [ ] 6.1 Finish `AGENTS.md`: add `util\pack-package-python.bat` to the command
      list, describe the release pipeline next to the Windows installers and
      update the `bin/<arch>/` output paths; verify every documented command
      exists in `util/`
- [ ] 6.2 Update the `openspec/config.yaml` context: add `release-packaging` to
      the capability list, describe `out/<version>/` and the `pack-*` wrappers;
      verify the context names the release pipeline
- [ ] 6.3 Update the `README.md` Verification section to use the wrapper
      commands instead of raw `ISCC.exe` / `dotnet build`; verify the documented
      commands match the wrapper names

## 7. CI

- [ ] 7.1 Replace the separate Windows EXE and MSI jobs with one job that runs
      `util\pack-release-windows.bat <version> x64` and uploads
      `out/<version>/`; verify the workflow YAML parses and the upload path
      matches the pipeline output
- [ ] 7.2 Drop the hardcoded `PLUGIN_VERSION` and derive the version from the
      Git tag of the build, so the workflow passes the tag name unchanged the
      way a local run does; verify a run for tag `v0.1.0` produces
      `out/v0.1.0/` with `-v0.1.0-` in the artifact names
- [ ] 7.3 Keep `pyproject.toml` at the PEP 440 version `0.1.0` and pass the
      stripped value only where the format demands it (the Debian `Version`
      field and the macOS PKG metadata); verify `uv build` still produces
      `git_file_shard-0.1.0-py3-none-any.whl`

## 8. macOS rework (requires a macOS host)

- [ ] 8.1 Drop the version and the architecture from the PKG build output name
      and move it under the architecture directory: `build.sh` writes
      `bin/<arch>/GitFileShardPlugin.pkg`, the `--plain-name` option goes away
      and `--version` stays only for the installer metadata, stripped of the
      leading `v` because a package version must start with a digit; verify the
      build produces a version-less file under `bin/arm64/` and the package
      metadata shows the release version without `v`
- [ ] 8.2 Drop the version and the architecture from the DMG build output name
      and move it under the architecture directory: `build.sh` writes
      `bin/<arch>/GitFileShardPlugin.dmg` and consumes the version-less plain
      PKG; verify the DMG is built from `bin/<arch>/GitFileShardPlugin.pkg`
- [ ] 8.3 Rename the shell wrappers to the
      `<action>-<component>-<system>-<detail>.sh` convention
      (`build-installer-macos-pkg-arm64.sh`,
      `build-installer-macos-pkg-x86_64.sh`,
      `build-installer-macos-dmg-arm64.sh`,
      `build-installer-macos-dmg-x86_64.sh`); verify `bash -n` passes for each
      and the wrappers still forward `--version`, `--arch` and extra arguments
- [ ] 8.4 Add `pack-installer-macos-pkg.sh` and `pack-installer-macos-dmg.sh`
      that copy `bin/<arch>/GitFileShardPlugin.{pkg,dmg}` to
      `out/<version>/git-file-shard-plugin-<version>-installer-macos-<arch>.{pkg,dmg}`;
      verify both artifacts appear in the release directory with the version
      and architecture in the name
- [ ] 8.5 Add `util/build-bundle.sh` that runs `uv sync --locked` and
      `uv run --locked pyinstaller git-file-shard.spec --noconfirm` from the
      repository root and stages the result as `bin/<arch>/git-file-shard`,
      taking the architecture from the host (`arm64` or `x86_64`); the script is
      shared by macOS and Linux, so verify it on either host
- [ ] 8.6 Add `pack-bundle-macos.sh` that archives `bin/<arch>/git-file-shard`
      into
      `out/<version>/git-file-shard-plugin-<version>-bundle-macos-<arch>.tar.gz`;
      verify the archive contains only `git-file-shard` at its root and that
      the unpacked file keeps its executable bit
- [ ] 8.7 Add `pack-release-macos.sh <version> <arm64|x86_64>` that builds and
      packs the payload bundle, the PKG, the DMG, the Python distribution and
      the container image; verify it produces the full macOS release and stops
      at the first failure
- [ ] 8.8 Update the macOS sections of `AGENTS.md` and `README.md` and the
      `pkg-installer` / `dmg-installer` context in `openspec/config.yaml` to the
      new wrapper, layout and artifact names; verify every documented command
      exists

## 9. Linux rework (requires a Linux host)

- [ ] 9.1 Move the DEB output under the architecture directory:
      `src/installer_linux_deb/build.sh` writes
      `bin/<arch>/git-file-shard_<version>_<distro>_<arch>.deb` instead of
      `bin/`; verify the package lands under `bin/amd64/` and `bin/arm64/`
      without overwriting the other architecture
- [ ] 9.2 Rename the shell wrappers to the
      `<action>-<component>-<system>-<detail>.sh` convention
      (`build-installer-linux-deb-amd64.sh`,
      `build-installer-linux-deb-arm64.sh`); verify `bash -n` passes for each
      and the wrappers still forward `--version`, `--arch`, `--distro` and extra
      arguments
- [ ] 9.3 Add `pack-installer-linux-deb.sh` that copies the built
      `bin/<arch>/git-file-shard_<version>_<distro>_<arch>.deb` to
      `out/<version>/` keeping the Debian policy name, and that strips a leading
      `v` from the release tag for both the file name and the `Version` field;
      verify `v0.1.0` yields `git-file-shard_0.1.0_<distro>_<arch>.deb`
- [ ] 9.4 Add `pack-bundle-linux.sh` that archives `bin/<arch>/git-file-shard`
      into
      `out/<version>/git-file-shard-plugin-<version>-bundle-linux-<arch>.tar.gz`;
      verify the archive contains only `git-file-shard` at its root and that
      the unpacked file keeps its executable bit
- [ ] 9.5 Add `pack-release-linux.sh <version> <amd64|arm64>` that builds and
      packs the payload bundle, the DEB, the Python distribution and the
      container image; verify it produces the full Linux release and stops at
      the first failure
- [ ] 9.6 Update the Linux sections of `AGENTS.md` and `README.md` and the
      `deb-installer` context in `openspec/config.yaml` to the new wrapper,
      layout and artifact names; verify every documented command exists

## 10. Integration verification

- [ ] 10.1 Run `uv run --locked python -m compileall -q src`,
      `uv run --locked python -m py_compile git-file-shard.spec` and
      `bash -n` over the macOS/Linux build and pack scripts; verify all succeed
- [ ] 10.2 Run `openspec validate --strict define-release-process`; verify the
      change validates without warnings
- [ ] 10.3 Manual install test from the packed release: install
      `out/<version>/git-file-shard-plugin-<version>-installer-windows-x64-en-US.msi`
      and the EXE, run `git file-shard --help`, then uninstall; verify the
      plugin lands in `C:\Program Files\ImeSense\Git File Shard Plugin\bin` and
      PATH is restored

## Workflow follow-up

- Archive the change after the user has reviewed and verified the
  implementation.
