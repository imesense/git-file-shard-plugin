# Delta for innosetup-installer

## MODIFIED Requirements

### Requirement: Build Reproducibility

The installer SHALL be built from `src/installer_windows_inno/Setup.iss`
with Inno Setup 7 (`ISCC.exe`), producing
`bin/<arch>/GitFileShardPlugin.exe` for the payload architecture, and SHALL
require `bin/<arch>/git-file-shard.exe`, `README.md` and `LICENSE.txt` to exist
beforehand.

#### Scenario: One wrapper per architecture

- **WHEN** the repository is inspected
- **THEN** `util/build-installer-windows-exe-x64.bat` and
  `util/build-installer-windows-exe-arm64.bat` exist,
  each passing its architecture through `/DArch` and forwarding the
  remaining arguments to `ISCC.exe` verbatim

#### Scenario: Local build

- **WHEN** `util\build-installer-windows-exe-x64.bat` runs after an x64
  PyInstaller payload is staged
- **THEN** `bin/x64/GitFileShardPlugin.exe` is produced without errors

#### Scenario: arm64 build

- **WHEN** `util\build-installer-windows-exe-arm64.bat` runs after an arm64
  PyInstaller payload is staged
- **THEN** `bin/arm64/GitFileShardPlugin.exe` is produced without errors

#### Scenario: Architecture mismatch

- **WHEN** `util\build-installer-windows-exe-arm64.bat` runs with an x64 payload
- **THEN** the build aborts with an error naming both architectures
- **AND** no installer is produced

#### Scenario: Architecture define

- **WHEN** `ISCC.exe Setup.iss` runs without `/DArch`
- **THEN** an `x64` installer is produced
- **AND** `ISCC.exe /DArch=bad Setup.iss` fails with an error about the
  unsupported `Arch` value
