# base Changelog
All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [3.25.1-1] - 2026-12-21
### Changed
- Bump Alpine to v3.25.1
- Update Makefiles to v11.5.0
- Update ces-build-lib to 6.3.0
- Update dogu-build-lib to v5.1.1

## [3.24.4-1] - 2026-11-18
### Changed
- Run the pipeline on `cpu2mem4` workers
- Bump Alpine to v3.24.4
- Update ces-build-lib to 6.1.1
- Update dogu-build-lib to v5.0.0
- Update Makefiles to v11.2.1

## [3.24.3-2] - 2026-11-03
### Changed
- Bump doguctl to v0.17.2 to fix CVE-2026-33747, CVE-2026-53488 and CVE-2026-78663
- Update Makefiles to v11.2.0
- Update ces-build-lib to 6.1.0
- Update dogu-build-lib to v4.2.0
- Send the release notification with `Webhook.notifyRelease()` from dogu-build-lib

## [3.24.3-1] - 2026-10-22
### Changed
- Bump Alpine to v3.24.3
- Bump doguctl to v0.17.1

## [3.24.2-4] - 2026-10-21
### Changed
- Update Makefiles to v11.1.2
- Update ces-build-lib to 6.0.0
- Update dogu-build-lib to v4.1.0
### Security
- Update ca-certificates to 20261020 to distrust the compromised eMudhra roots "emSign ECC Root CA - G3", "emSign Root CA - C1" and "emSign ECC Root CA - C3"

## [3.24.2-3] - 2026-10-19
### Changed
- Bump doguctl to v0.17.0

## [3.24.2-2] - 2026-10-08
### Added
- Add tzdata package again, it is needed for the time zone on classic CES (reverts #86)

### Changed
- Update Makefiles to v11.1.1

## [3.24.2-1] - 2026-09-24
### Changed
- [#99] Bump Alpine to v3.24.2
- [#99] Bump doguctl to v0.16.0

## [3.24.1-3] - 2026-09-03
### Security
- Update doguctl to v0.15.2 to fix [CVE-2026-56854](https://nvd.nist.gov/vuln/detail/CVE-2026-56854)

## [3.24.1-2] - 2026-07-21
### Changed
- Upgrade installed Alpine packages

## [3.24.1-1] - 2026-06-24
### Changed
- Upgrade Alpine to v3.24.1

## [3.24.0-1] - 2026-06-10
### Changed
- Update Alpine to v3.24.0
- Update Makefiles to v10.9.1

## [3.23.4-2] - 2026-05-11
### Removed
- [#86] remove tzdata package

## [3.23.4-1] - 2026-04-22
### Changed
- Update Alpine to v3.23.4
- Update Makefiles to v10.9.0

## [3.23.3-6] - 2026-03-19
### Added
- [#84] add tzdata package to set timezone in all dogus

## [3.23.3-5] - 2026-03-10
### Changed
- Update Makefiles to v10.6.1

## [3.23.3-4] - 2026-02-17
### Changed
- Update doguctl to v0.15.1

## [3.23.3-3] - 2026-02-12
### Security
- Update doguctl to v0.15.0 to fix [CVE-2025-61732](https://avd.aquasec.com/nvd/2026/CVE-2025-61732) and [CVE-2025-68121](https://avd.aquasec.com/nvd/2026/CVE-2025-68121).

## [3.23.3-2] - 2026-02-05
### Security
- Fixes [CVE-2026-24515](https://avd.aquasec.com/nvd/2026/cve-2026-24515)

## [3.23.3-1] - 2026-02-02
### Changed
- Update Alpine to v3.23.3

## [3.23.2-2] - 2026-01-19
### Security
- Fixes [CVE-2026-0861](https://avd.aquasec.com/nvd/2026/cve-2026-0861)

## [3.23.2-1] - 2026-01-15
### Changed
- Update Alpine to v3.23.2

## [3.23.0-1] - 2025-12-05
### Changed
- [#72] Update Alpine to v3.23.0
- [#72] Update Makefiles to v10.5.0

## [3.22.0-5] - 2025-11-20
### Changed
- [#71] Update Alpine packages
- [#71] Update Makefiles to v10.4.0

## [3.22.0-4] - 2025-08-04
### Changed
- [#69] Update Alpine packages
- [#69] Update Makefiles to v10.4.0

## [3.22.0-3] - 2025-06-30
### Changed
- [#67] Update Makefiles to v10.1.1
- [#67] Automated pipeline builds

## [3.22.0-2] - 2025-06-10
### Changed
- [#64] Upgrade doguctl to v0.13.3

## [3.22.0-1] - 2025-06-05
### Changed
- [#61] Upgrade alpine to v3.22.0
- [#61] Upgrade doguctl to v0.13.2

## [3.21.0-1] - 2024-12-27
### Security
- [#58] Update doguctl to version 0.13.1
  - Fixes CVE-2024-45337

## [3.20.3-3] - 2024-10-15
### Changed
- [#56] Update doguctl to version 0.13.0

## [3.20.3-2] - 2024-09-18
### Changed
- [#50] Relicense to AGPL-3.0-only

## [3.20.3-1] - 2024-09-12
### Changed
- [#48] Upgrade alpine to v3.20.3
- [#48] Upgrade doguctl to v0.12.2

## [3.20.2-1] - 2024-08-06
### Changed
- [#42] Upgrade alpine to v3.20.2
- [#42] Upgrade doguctl to v0.12.1

### Security
- this release closes CVE-2024-41110

## [3.20.1-2] - 2024-06-26
### Changed
- [#28] Update doguctl to v0.12.0

### Security
- this release closes the following CVEs
    - CVE-2024-24788
    - CVE-2024-24789
    - CVE-2024-24790

## [3.20.1-1] - 2024-06-24
### Changed
- Update to alpine 3.20.1
- [#25] Update doguctl to v0.11.0

### Security
- This release fixes these CVEs against alpine 3.20.0
  - CVE-2024-4741
  - CVE-2023-42364
  - CVE-2023-42365

## [3.19.1-2] - 2024-06-06
### Changed
- [#25] Update doguctl to v0.10.0

## [3.19.1-1] - 2024-05-16
### Changed
- Upgrade to alpine 3.19.1 (#23)

## [3.18.6-1] - 2024-04-17
### Changed
- Upgrade to alpine 3.18.6 (#20)

## [3.18.3-1] - 2023-09-20
### Changed
- Upgrade to alpine 3.18.3 (#19)

## [3.17.3-2] - 2023-04-21
### Changed
- Remove curl and wget (#16)

## [3.17.3-1] - 2023-04-21
### Changed
- Upgrade to alpine 3.17.3 (#14)

## [3.17.1-1] - 2023-02-06
### Changed
- Upgrade to alpine 3.17.1 (#11)

## [3.15.3-1] - 2022-03-30
### Changed
- Upgrade to alpine 3.15.3 (#9)

## [3.15.2-1] - 2022-03-29
### Changed
- Upgrade to alpine 3.15.2 (#7)

## [3.15.0-1] - 2022-02-08
### Changed
- Upgrade to alpine 3.15.0


## [3.14.3-1] - 2022-02-04
### Changed
- Upgrade to alpine 3.14.3

## [3.12.4-2] - 2022-01-10

Re-release of the 3.12 branch for fresh alpine packages, no further changes

## [3.14.2-3] - 2021-10-19

This is just a technical re-release, no changes

## [3.14.2-2] - 2021-09-16
### Added
- Add support for additional certificates (#2)
   - see the [operations docs](docs/operations_en.md) for more information

### Changed
- Verify `doguctl` binary during image building
- Update Alpine packages

## [3.14.2-1]
### Changed
- update base image to Alpine 3.14.2

## [3.11.6-3]
## Changed
- Nominal dogu change counter changed for reasons of external side effects
- Updates Alpine packages

## [3.11.6-2]
### Changed
- Updates `doguctl` to v0.7.0
- Updates Alpine packages

## [3.11.6-1]
### Changed
- Updates Alpine base to 3.11.6 and all used packages
- Updates `doguctl` to v0.6.0

## [3.11.5-1]
### Changed
- Updates Alpine base to 3.11.5 and all used packages

## [3.10.3-2]
### Changed
- Updates `doguctl` to v0.5.0
- Updates Alpine packages

## [3.10.3-1]
### Changed3.10.3
- Updates Alpine base to 3.10.3 and all used packages

## [3.9.4-1]
### Changed
- Updates Alpine base to 3.9.4 and all used packages
