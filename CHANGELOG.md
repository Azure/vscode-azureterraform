# Change Log

All notable changes to the "Microsoft Terraform" extension will be
documented in this file.

Check [Keep a Changelog](https://keepachangelog.com/) for recommendations on
how to structure this file.

## [0.10.6]

### Changed for 0.10.6

- Updated package dependencies:
  - `@types/lodash`: `4.17.27` to `4.17.28`
  - `@typescript-eslint/eslint-plugin`: `8.72.1` to `8.74.0`
  - `@typescript-eslint/parser`: `8.72.1` to `8.74.0`
  - `axios`: `1.21.0` to `1.21.1`
  - `brace-expansion`: `5.0.12` to `5.1.2`
  - `cross-spawn`: `7.0.6` to `7.1.2`
  - `eslint`: `10.13.0` to `10.16.0`
  - `eslint-config-prettier`: `10.1.8` to `10.1.9`
  - `fast-xml-parser`: `5.11.2` to `5.12.1`
  - `minimatch`: `10.2.5` and `10.2.6` to `11.0.9`
  - `prettier`: `3.9.10` to `3.10.1`
  - `semver`: `7.8.5` to `7.8.6`
  - `typescript-eslint`: `8.72.1` to `8.74.0`

## [0.10.5]

### Changed for 0.10.5

- Updated package dependencies:
  - `@azure/identity`: `4.13.1` to `4.14.1`
  - `@azure/msal-node`: `6.0.1` to `7.1.2`
  - `@azure/storage-file-share`: `12.32.0` to `12.33.0`
  - `@humanfs/node`: `0.16.7` to `0.16.8`
  - `@typescript-eslint/eslint-plugin`: `8.67.0` to `8.72.1`
  - `@typescript-eslint/parser`: `8.67.0` to `8.72.1`
  - `axios`: `1.19.0` to `1.21.0`
  - `brace-expansion`: `1.1.18` to `1.1.21`, `2.1.4` to `2.1.7`, and `5.0.9` to `5.0.12`
  - `eslint`: `10.8.1` to `10.13.0`
  - `eslint-plugin-prettier`: `5.5.6` to `5.5.7`
  - `follow-redirects`: `1.16.0` to `1.16.2`
  - `glob`: `10.4.5` to `10.5.0`
  - `js-yaml`: `3.14.2` to `3.15.2` and `4.1.1` to `4.3.2`
  - `prettier`: `3.9.6` to `3.9.10`
  - `typescript-eslint`: `8.67.0` to `8.72.1`
  - `@types/lodash`: `4.17.25` to `4.17.27`

## [0.10.4]

### Changed for 0.10.4

- Updated `ms-terraform-lsp` to `v0.10.0`
- Updated package dependencies:
  - `@typescript-eslint/eslint-plugin`: `^8.62.1` → `^8.67.0`
  - `@typescript-eslint/parser`: `^8.62.1` → `^8.67.0`
  - `@types/lodash`: `^4.17.24` → `^4.17.25`
  - `axios`: `^1.18.1` → `^1.19.0`
  - `esbuild`: `^0.28.1` → `^0.28.2`
  - `eslint`: `^10.6.0` → `^10.8.1`
  - `mocha`: `^11.7.6` → `^11.8.0`
  - `prettier`: `^3.9.3` → `^3.9.6`
  - `typescript-eslint`: `^8.62.1` → `^8.67.0`

### Fixed for 0.10.4

- Bump `brace-expansion` to `5.0.9` to resolve CVEs. ([#364](https://github.com/Azure/vscode-azureterraform/pull/364))

## [0.10.3]

### Changed for 0.10.3

- Updated package dependencies:
  - `@azure/storage-file-share`: `^12.30.0` → `^12.32.0`
  - `@typescript-eslint/eslint-plugin`: `^8.60.1` → `^8.62.1`
  - `@typescript-eslint/parser`: `^8.60.1` → `^8.62.1`
  - `axios`: `^1.17.0` → `^1.18.1`
  - `esbuild`: `^0.28.0` → `^0.28.1`
  - `eslint`: `^10.4.1` → `^10.6.0`
  - `prettier`: `^3.8.3` → `^3.9.3`
  - `typescript-eslint`: `^8.60.1` → `^8.62.1`

### Fixed for 0.10.3

- Fixed extension activation in CI by resolving `import.meta.url` in the esbuild bundle. ([#350](https://github.com/Azure/vscode-azureterraform/pull/350))
- Bumped `form-data` to `4.0.6` to resolve a CVE. ([#347](https://github.com/Azure/vscode-azureterraform/pull/347))
- Skipped the survey prompt when running under test mode. ([#345](https://github.com/Azure/vscode-azureterraform/pull/345))

## [0.10.2]

### Changed for 0.10.2

- Updated package dependencies:
  - `@typescript-eslint/eslint-plugin`: `^8.60.0` → `^8.60.1`
  - `@typescript-eslint/parser`: `^8.60.0` → `^8.60.1`
  - `axios`: `^1.16.1` → `^1.17.0`
  - `typescript-eslint`: `^8.60.0` → `^8.60.1`

## [0.10.1]

### Changed for 0.10.1

- Updated package dependencies:
  - `eslint`: `^10.4.0` → `^10.4.1`
  - `eslint-plugin-prettier`: `^5.5.5` → `^5.5.6`

## [0.10.0]

### Changed for 0.10.0

- Changed `azureTerraform.aztfpreflight.pathToBinary` from `resource` to `machine` scope.
- Updated package dependencies:
  - `@azure/identity`: `^4.9.1` → `^4.13.1`
  - `@azure/storage-file-share`: `^12.28.0` → `^12.30.0`
  - `@microsoft/vscode-azext-azureauth`: `^4.1.1` → `^4.2.2`
  - `@typescript-eslint/eslint-plugin`: `^8.56.1` → `^8.60.0`
  - `@typescript-eslint/parser`: `^8.56.1` → `^8.60.0`
  - `@vscode/extension-telemetry`: `^1.0.0` → `^1.5.2`
  - `axios`: `^1.13.5` → `^1.16.1`
  - `esbuild`: `^0.25.2` → `^0.28.0`
  - `eslint`: `^10.0.2` → `^10.4.0`
  - `lodash`: `^4.17.23` → `^4.18.1`
  - `mocha`: `^11.0.1` → `^11.7.6`
  - `opn`: `5.1.0` → `5.5.0`
  - `prettier`: `^3.8.1` → `^3.8.3`
  - `typescript-eslint`: `^8.56.1` → `^8.60.0`
  - `vscode-extension-telemetry-wrapper`: `^0.8.0` → `^0.15.3`

## [0.9.0]

### Changed for 0.9.0

- Updated ms-terraform-lsp to v0.9.0
- Migrated to ESLint v9 flat config. ([#304](https://github.com/Azure/vscode-azureterraform/pull/304))
- Refreshed several dependencies, including `axios`, `lodash`, `fast-xml-parser`, `flatted`, `js-yaml`, `jws`, and `minimatch`.

### Fixed for 0.9.0

- Skipped `.zip` files when locating the extracted `aztfpreflight` binary on Linux and macOS, preventing the downloader from renaming the archive by mistake. ([#309](https://github.com/Azure/vscode-azureterraform/pull/309))

## [0.8.0]

### Added for 0.8.0

- Update ms-terraform-lsp to v0.8.0
- Update survey link.

## [0.7.0]

### Added for 0.7.0

- Support for Terraform preflight validation command. Preflight validation
  runs against generated Terraform plans to identify potential issues before
  deployment
- Integrated `aztfpreflight` binary download and execution

## [0.6.0]

### Added for 0.6.0

- Support auto-completion and hover documentation for Azure Verified Modules.
- Add auto-completion and hover documentation for data sources.

## [0.5.0]

### Added for 0.5.0

- Suggest azapi provider resources, properties, and values for those
  properties
- On-hover documentation for azapi resources and properties
- Code actions to migrate resources between azurerm and azapi providers
- Copy ARM Template/Resource JSON and paste it as azapi configuration

## [0.4.0]

### Added for 0.4.0

- Suggest azurerm provider resources, properties, and values for those
  properties
- On-hover documentation for fields
- Suggestion and on-hover features for msgraph provider
- Integration with Azure Export for Terraform to export Azure resources as
  Terraform blocks
- Integrated survey for user feedback
- Support for code actions to generate required/missing permissions for
  `azurerm` providers

### Fixed for 0.4.0

- General improvements and bug fixes

## [0.3.3]

### Changed for 0.3.3

- Removed Azure Account extension dependency
  - [#254](https://github.com/Azure/vscode-azureterraform/pull/254)
- CloudShell functionality is temporarily unavailable
- Default terminal setting now falls back to integrated terminal when
  CloudShell is selected

## [0.3.2]

### Fixed for 0.3.2

- fix dependency issues
  - [#212](https://github.com/Azure/vscode-azureterraform/issues/212)
  - [#222](https://github.com/Azure/vscode-azureterraform/issues/222)

## [0.3.1]

### Fixed for 0.3.1

- fix some security issues
  - [#220](https://github.com/Azure/vscode-azureterraform/pull/220)

## [0.3.0]

### Fixed for 0.3.0

- fix some bugs and improve user experience
  - [#139](https://github.com/Azure/vscode-azureterraform/issues/139)
  - [#179](https://github.com/Azure/vscode-azureterraform/issues/179)
  - [#181](https://github.com/Azure/vscode-azureterraform/issues/181)
  - [#203](https://github.com/Azure/vscode-azureterraform/issues/203)

## [0.2.0]

### Added for 0.2.0

- Support linting and end to end test for terraform module.
  ([#166](https://github.com/Azure/vscode-azureterraform/issues/166))

### Changed for 0.2.0

- Combine push command with init, plan, apply and validate.
  ([#148](https://github.com/Azure/vscode-azureterraform/issues/148))

## [0.1.1]

### Changed for 0.1.1

- Leverage Azure Account extension to provision Cloud Shell.
  ([#145](https://github.com/Azure/vscode-azureterraform/issues/145))

### Fixed for 0.1.1

- Fix the Cloud Shell cannot be connected error if last session is closed
  because of socket timeout.
  ([#144](https://github.com/Azure/vscode-azureterraform/issues/144))

## [0.1.0]

### Added for 0.1.0

- Support Terraform commands: init, plan, apply, validate, refresh and
  destroy.
- Support visualizing the terraform module.
