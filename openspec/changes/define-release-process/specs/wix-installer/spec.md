# Delta for wix-installer

## MODIFIED Requirements

### Requirement: Build Reproducibility

The MSI SHALL be built from
`src/installer_windows_wix/GitFileShard.Installer.Wix.wixproj` with WiX
Toolset 7 (`dotnet build`), producing
`bin/<arch>/<culture>/GitFileShardPlugin.msi` for the `en-US` and `ru-RU`
cultures, and SHALL require `bin/<arch>/git-file-shard.exe`, `README.md` and
`LICENSE.txt` to exist beforehand.

#### Scenario: One wrapper per architecture

- **WHEN** the repository is inspected
- **THEN** `util/build-installer-windows-msi-x64.bat` and
  `util/build-installer-windows-msi-arm64.bat` exist,
  each passing its architecture through `-p:Platform=<arch>` and forwarding
  the remaining arguments to `dotnet build` verbatim

#### Scenario: Local build

- **WHEN** `util\build-installer-windows-msi-x64.bat` runs after an x64
  PyInstaller payload is staged
- **THEN** `bin/x64/en-US/GitFileShardPlugin.msi` and
      `bin/x64/ru-RU/GitFileShardPlugin.msi` are produced without errors

#### Scenario: Default platform

- **WHEN** the WiX project is built without an explicit `Platform` property
- **THEN** the empty or `AnyCPU` platform becomes `x64`
- **AND** the MSI platform and the output directory both use `x64`

#### Scenario: arm64 build

- **WHEN** the WiX project is built with `-p:Platform=arm64` after an arm64
  PyInstaller payload is staged
- **THEN** `bin/arm64/en-US/GitFileShardPlugin.msi` with platform `Arm64` is
  produced

#### Scenario: Architecture mismatch

- **WHEN** `util\build-installer-windows-msi-arm64.bat` runs with an x64 payload
- **THEN** the build aborts with an error naming both architectures
- **AND** no MSI is produced
