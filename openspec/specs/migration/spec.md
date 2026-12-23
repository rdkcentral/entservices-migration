# Migration Plugin Specification

## Overview
The `Migration` plugin (callsign `org.rdk.Migration`, version 1.0.0) is a Thunder (WPEFramework) plugin that lets other components query the device boot type and read/update the ENTOS migration status. It exposes the `Exchange::IMigration` interface over JSON-RPC and COM-RPC.

## Description
During a platform migration the device moves through a sequence of migration stages (priority settings, device settings, cloud settings, app data). The Migration plugin is the single entry point for observing and recording that progress.

- **Boot type** is published by the platform in the file `/tmp/bootType` (property `BOOT_TYPE`).
- **Migration status** is persisted by the plugin to `/opt/secure/persistent/MigrationStatus` and read back through the RFC/TR-181 parameter `Device.DeviceInfo.Migration.MigrationStatus`.
- Every successful status read or write emits a Telemetry 2.0 event (`WPE_INFO_MigStatus_split`).

The plugin is split into two libraries: a thin plugin (`Migration`) that registers the JSON-RPC handlers, and an out-of-process implementation (`MigrationImplementation`) that does the actual work.

## Requirements

### Requirement: Plugin lifecycle
The plugin SHALL instantiate `MigrationImplementation` out-of-process via `Root<Exchange::IMigration>` (5000 ms timeout), register the generated `JMigration` JSON-RPC methods on success, and unregister and release them on deinitialization.

#### Scenario: Successful initialization
- **WHEN** Thunder activates the plugin and the implementation is created
- **THEN** `Initialize` returns an empty string and `getBootTypeInfo`, `getMigrationStatus` and `setMigrationStatus` are registered

#### Scenario: Implementation cannot be created
- **WHEN** `Root<Exchange::IMigration>` returns null
- **THEN** `Initialize` returns `"Migration plugin could not be initialised"` and no JSON-RPC methods are registered

#### Scenario: Deinitialization
- **WHEN** Thunder deactivates the plugin
- **THEN** JSON-RPC methods are unregistered, the implementation is released, the remote connection is terminated (an exception during termination is logged as a warning, not propagated), and the shell reference is released

#### Scenario: Out-of-process crash
- **WHEN** the remote connection whose id matches `_connectionId` is deactivated
- **THEN** the plugin submits a `DEACTIVATED` / `FAILURE` job for its shell
- **AND** a deactivation of a non-matching connection id is ignored

### Requirement: Get boot type
`getBootTypeInfo` SHALL read the `BOOT_TYPE` property from `/tmp/bootType` and return it as `bootType`. It SHALL take no parameters and trigger no events.

Allowed values: `BOOT_INIT`, `BOOT_NORMAL`, `BOOT_MIGRATION`, `BOOT_UPDATE` (mapped to `BOOT_TYPE_INIT`, `BOOT_TYPE_NORMAL`, `BOOT_TYPE_MIGRATION`, `BOOT_TYPE_UPDATE`).

#### Scenario: Valid boot type
- **WHEN** `/tmp/bootType` contains `BOOT_TYPE=BOOT_MIGRATION`
- **THEN** the call returns `ERROR_NONE` with `{"bootType": "BOOT_MIGRATION"}`

#### Scenario: Unrecognised boot type
- **WHEN** `/tmp/bootType` contains `BOOT_TYPE=INVALID_BOOT_TYPE`
- **THEN** the call returns `ERROR_FILE_IO` (1005)

#### Scenario: Missing or unreadable file
- **WHEN** `/tmp/bootType` does not exist or has no `BOOT_TYPE` property
- **THEN** the call returns `ERROR_FILE_IO` (1005) and logs "BootType is not present"

### Requirement: Get migration status
`getMigrationStatus` SHALL read the RFC parameter `Device.DeviceInfo.Migration.MigrationStatus` (caller id `thunderapi`) and return the mapped value as `migrationStatus`. It SHALL take no parameters and trigger no events.

Allowed values: `NOT_STARTED`, `NOT_NEEDED`, `STARTED`, `PRIORITY_SETTINGS_MIGRATED`, `DEVICE_SETTINGS_MIGRATED`, `CLOUD_SETTINGS_MIGRATED`, `APP_DATA_MIGRATED`, `MIGRATION_COMPLETED`.

#### Scenario: Valid status
- **WHEN** the RFC read succeeds and the value is one of the allowed strings
- **THEN** the call returns `ERROR_NONE` with the matching `migrationStatus`
- **AND** a Telemetry event `WPE_INFO_MigStatus_split` with value `Current ENTOS Migration Status is <STATUS>` is sent

#### Scenario: RFC read fails
- **WHEN** `getRFCParameter` does not return `WDMP_SUCCESS`
- **THEN** the call returns `ERROR_FILE_IO` (1005)

#### Scenario: Unknown RFC value
- **WHEN** the RFC read succeeds but the value is not an allowed string
- **THEN** the call returns `ERROR_FILE_IO` (1005) and no telemetry event is sent

### Requirement: Set migration status
`setMigrationStatus` SHALL accept `params.status` (one of the allowed status values above), persist the status string to `/opt/secure/persistent/MigrationStatus`, and return `{"success": true}`. It SHALL trigger no events.

The write SHALL be atomic: the value is written to `/opt/secure/persistent/MigrationStatus.tmp`, flushed and closed, then renamed over the target file.

#### Scenario: Valid status written
- **WHEN** `setMigrationStatus` is called with `{"status": "STARTED"}`
- **THEN** the file contains `STARTED`, a `WPE_INFO_MigStatus_split` telemetry event is sent, and the call returns `ERROR_NONE` with `{"success": true}`

#### Scenario: Temp file cannot be opened
- **WHEN** the `.tmp` file cannot be created or opened
- **THEN** the call returns `ERROR_FILE_IO` (1005)

#### Scenario: Rename fails
- **WHEN** the rename of the `.tmp` file to the target fails
- **THEN** the call returns `ERROR_FILE_IO` (1005) and no telemetry event is sent

#### Scenario: Status not in the mapping
- **WHEN** the implementation receives a `MigrationStatus` enum value that is not in its mapping
- **THEN** the call returns `ERROR_INVALID_PARAMETER`

#### Scenario: Full progression
- **WHEN** statuses are set in order `NOT_STARTED`, `STARTED`, `PRIORITY_SETTINGS_MIGRATED`, `DEVICE_SETTINGS_MIGRATED`, `CLOUD_SETTINGS_MIGRATED`, `APP_DATA_MIGRATED`, `MIGRATION_COMPLETED`
- **THEN** each call succeeds (no ordering is enforced by the plugin)

### Requirement: Plugin configuration
The plugin SHALL be configured with callsign `org.rdk.Migration`, precondition `Platform`, `autostart` defaulting to `false`, an optional `startuporder` (from `PLUGIN_MIGRATION_STARTUPORDER`), and a `root` object with `mode` (`PLUGIN_MIGRATION_MODE`) and `locator` `libWPEFrameworkMigrationImplementation.so`.

#### Scenario: Default startup
- **WHEN** no overrides are supplied
- **THEN** the plugin is not auto-started and waits for the `Platform` precondition

## Architecture / Design

High-level architecture diagram (layered: client, plugin, out-of-process implementation, platform resources):

```
 ┌───────────────────────────────────────┐
 │  JSON-RPC client / COM-RPC client     │
 └───────────────────┬───────────────────┘
                     │
                     ▼
 ┌───────────────────────────────────────┐   Root<IMigration>()   ┌───────────────────────────────────────┐
 │  Migration                            │ ─────────────────────► │  MigrationImplementation              │
 │  (IPlugin, JSONRPC)                   │   (out-of-process)     │  (Exchange::IMigration)               │
 │  plugin/Migration.{h,cpp}             │                        │  plugin/MigrationImplementation.{h,cpp}│
 └───────────────────────────────────────┘                        └──────┬──────────────┬─────────────┬───┘
                                                                         │              │             │
                                                                         ▼              ▼             ▼
                                                                  /tmp/bootType     RFC API      /opt/secure/persistent/
                                                                  (BOOT_TYPE)      (TR-181)      MigrationStatus (+ T2 event)
```

Key components and their interactions:

| Component | Code | Role |
| :-- | :-- | :-- |
| `Migration` (plugin) | `plugin/Migration.h`, `plugin/Migration.cpp` | Thunder `IPlugin` + `JSONRPC` front end; registers `JMigration`, owns the remote connection lifecycle |
| `MigrationImplementation` | `plugin/MigrationImplementation.h`, `plugin/MigrationImplementation.cpp` | Out-of-process `Exchange::IMigration` implementation; reads boot type, reads/writes migration status |
| Module definition | `plugin/Module.h`, `plugin/Module.cpp` | `MODULE_NAME` (`Plugin_Migration`) and build reference declaration |
| Build / configuration | `plugin/CMakeLists.txt`, `plugin/Migration.config`, `plugin/Migration.conf.in` | Library targets and Thunder plugin configuration |

- `Migration` registers/unregisters `JMigration` and owns the remote connection lifecycle.
- `MigrationImplementation` is registered with `SERVICE_REGISTRATION(..., 1, 0)` and exposes `GetBootTypeInfo`, `SetMigrationStatus`, `GetMigrationStatus`.
- Libraries: `libWPEFrameworkMigration.so` (plugin) and `libWPEFrameworkMigrationImplementation.so` (implementation), built with C++11 and installed under `lib/${STORAGE_DIRECTORY}/plugins`.
- Dependencies: Thunder Plugins/Definitions, Helpers (`UtilsgetFileContent`, `UtilsLogging`), RFC API (`rfcapi.h`), Telemetry (optional, `find_package(Telemetry)`).

## External Interfaces

Interface: `Exchange::IMigration` (v1.0.0, `entservices-apis/apis/Migration/IMigration.h`). Callsign: `org.rdk.Migration`. Endpoint: `http://127.0.0.1:9998/jsonrpc`.

| Method | Params | Result |
| :-- | :-- | :-- |
| `org.rdk.Migration.getBootTypeInfo` | none | `{"bootType": string}` |
| `org.rdk.Migration.getMigrationStatus` | none | `{"migrationStatus": string}` |
| `org.rdk.Migration.setMigrationStatus` | `{"status": string}` | `{"success": bool}` |

Example:
```json
{"jsonrpc": "2.0", "id": 2, "method": "org.rdk.Migration.setMigrationStatus", "params": {"status": "STARTED"}}
```
```json
{"jsonrpc": "2.0", "id": 2, "result": {"success": true}}
```

No notifications/events are emitted by any method.

Configuration options:

| Name | Type | Description |
| :-- | :-- | :-- |
| callsign | string | Plugin instance name (default `org.rdk.Migration`) |
| classname | string | `Migration` |
| locator | string | Library name `libWPEFrameworkMigration.so` |
| autostart | boolean | Start automatically with the framework |

Error codes: `ERROR_NONE`, `ERROR_FILE_IO` (1005), `ERROR_INVALID_PARAMETER`.

## Performance
No explicit performance targets (latency, throughput, CPU, memory) are defined for this plugin in the repository.

Characteristics evident from the implementation and tests:
- Out-of-process implementation creation via `Root<Exchange::IMigration>` is bounded by a 5000 ms timeout.
- Each call performs a single small operation: one file read (`getBootTypeInfo`), one RFC read plus one Telemetry event (`getMigrationStatus`), or one atomic small-file write plus one Telemetry event (`setMigrationStatus`).
- The L2 tests use a `JSON_TIMEOUT` of 1000 ms (1 s) for JSON-RPC calls (`Tests/L2Tests/tests/Migration_L2Test.cpp`).
- There is no dedicated performance test or benchmark, and no performance results are recorded. See Open Queries for the missing targets.

## Security
- Status is persisted under `/opt/secure/persistent/`, a protected persistent location.
- The write uses a temp-file-and-rename pattern to avoid partially written status files.
- The JSON-RPC endpoint is local (`127.0.0.1`); no authentication is implemented by the plugin itself.

Threats considered (derived from the behaviour above):
- **Corrupted or partial status file** — mitigated by the atomic temp-file-and-rename write; a failed open or rename returns `ERROR_FILE_IO` and sends no telemetry event.
- **Untrusted or malformed input** — an unknown status or boot type value is rejected (`ERROR_INVALID_PARAMETER` / `ERROR_FILE_IO`) rather than being persisted or returned.
- **Unauthorised caller** — the plugin performs no authentication or authorisation of its own; access is limited to the local endpoint (see Open Queries).

Security requirements:
- The plugin SHALL write the migration status only to `/opt/secure/persistent/MigrationStatus`.
- The plugin SHALL write the status atomically (temp file, flush, close, rename).
- The plugin SHALL NOT persist or return a status or boot type value that is not in the allowed mapping.

Validation: invalid/missing/malformed parameters, invalid boot type, and file I/O and RFC failure paths are exercised by the L1 and L2 tests (see Conformance Testing & Validation). No dedicated security audit or scan result is recorded in this repository.

## Versioning & Compatibility
- Plugin/API version: 1.0.0 (`API_VERSION_NUMBER_MAJOR/MINOR/PATCH` = 1/0/0).
- The documented status strings omit the `MIGRATION_STATUS_` prefix used by the C++ enum (e.g. `STARTED` maps to `MIGRATION_STATUS_STARTED`); boot type strings keep the `BOOT_` prefix while the enum uses `BOOT_TYPE_`.
- Versioning scheme: semantic versioning of the form major.minor.patch (1.0.0), carried by `Exchange::IMigration` and the plugin.
- Compatibility: no explicit backward or forward compatibility guarantee is documented in this repository. The compatibility surface evident from the code is the set of JSON-RPC method names, the status and boot type strings, and the `ERROR_*` codes returned (see External Interfaces).
- Change tracking: `plugin/CHANGELOG.md` records changes per version using the labels Added, Changed, Deprecated, Removed, Fixed and Security.
- Migration paths: no upgrade or deprecation path is defined for this interface; the plugin itself carries the ENTOS migration status (see Description).

## Conformance Testing & Validation
- **L1 (unit)** — `Tests/L1Tests/tests/test_Migration.cpp` (18 `TEST_F` cases): registered methods, each boot type value, invalid/missing boot type file, set-status for each value, invalid/missing/malformed parameters, RFC failure on get, plugin Initialize/Deinitialize/Deactivated paths.
- **L2 (integration)** — `Tests/L2Tests/tests/Migration_L2Test.cpp` (21 `TEST_F` cases): COM-RPC and JSON-RPC get/set flows, status sequence, enum coverage, RFC success/failure/invalid value, missing/invalid boot type, interface unavailable.
- **Automation** — the L1, L2 and L2 out-of-process suites run as automated CI jobs through the GitHub workflows `.github/workflows/L1-tests.yml`, `.github/workflows/L2-tests.yml` and `.github/workflows/tests-trigger.yml`. Coverage instrumentation is configured in `Tests/gcc-with-coverage.cmake`.
- **How to run** — see `Tests/README.md`: the workflows can be run locally with `act` (`./bin/act -W .github/workflows/tests-trigger.yml`), and individual suites can be selected by removing the other triggers from `tests-trigger.yml`.
- **Results** — pass/fail results are tracked per run in GitHub Actions.

## Covered Code
- plugin/Migration.h:
    - Migration (class)
    - Migration::Migration
    - ~Migration
    - Deactivated
- plugin/Migration.cpp:
    - string (`return string();` in Migration::Information)
    - Migration::Migration
    - Migration::~Migration
    - Migration::Initialize
    - Migration::Deinitialize
    - Migration::Information
    - Migration::Deactivated
- plugin/MigrationImplementation.h:
    - MigrationImplementation (class)
- plugin/MigrationImplementation.cpp:
    - MigrationImplementation::MigrationImplementation
    - MigrationImplementation::~MigrationImplementation
    - MigrationImplementation::GetBootTypeInfo
    - MigrationImplementation::GetMigrationStatus
    - MigrationImplementation::SetMigrationStatus
    - file (local `std::ofstream` temp file in MigrationImplementation::SetMigrationStatus)
- plugin/Module.h:
    - MODULE_NAME
- plugin/Module.cpp:
    - MODULE_NAME_DECLARATION
- plugin/CMakeLists.txt
- plugin/Migration.config
- plugin/Migration.conf.in
- Tests/L1Tests/tests/test_Migration.cpp
- Tests/L2Tests/tests/Migration_L2Test.cpp

---

## Open Queries
- `setMigrationStatus` writes to `/opt/secure/persistent/MigrationStatus`, but `getMigrationStatus` reads RFC `Device.DeviceInfo.Migration.MigrationStatus`, while Migration.md says set "sets the tr181 MigrationStatus parameter". How the file and the TR-181 parameter are synchronised is not defined in this repo.
- L1 test `SetMigrationStatus_InvalidStatus_APIBehavior` documents that an invalid status string over JSON-RPC returns success. Is this intended, or should invalid status be rejected with `ERROR_INVALID_PARAMETER`?
- Failure of `getBootTypeInfo` / `getMigrationStatus` for an unrecognised value returns `ERROR_FILE_IO`, which is not a file error. Is a more specific error code desired?
- Should status transitions be validated (e.g. forbid moving backwards from `MIGRATION_COMPLETED`)? Currently any status may be set at any time.
- Migration.md lists `MIGRATION_STATUS_*` names in prose but unprefixed values in the parameter tables; confirm the unprefixed strings are the wire format.
- `Migration::Information()` returns an empty string; confirm this is intended.
- No access control on `setMigrationStatus` is defined; confirm whether any caller restriction is required.
- No performance targets (latency, throughput, resource usage) are defined; confirm whether any are required and add a performance test if so.
- No backward/forward compatibility guarantee or deprecation policy is documented for `Exchange::IMigration` 1.0.0; confirm the intended policy.
- No dedicated security audit or scan result is recorded for this plugin; confirm whether one is required.

## References
- [Migration.md](../../../../Migration.md) — generated API documentation
- `entservices-apis/apis/Migration/IMigration.h` — interface definition (external repo)
- [Thunder](https://rdkcentral.github.io/Thunder/)
- [plugin/README.md](../../../plugin/README.md), [plugin/CHANGELOG.md](../../../plugin/CHANGELOG.md)

## Change History
- 2026-12-23 - openspec-explore - Initial single-plugin spec generated from Migration.md, plugin sources and L1/L2 tests.
- 2026-12-23 - openspec-coverage - Improved coverage: added architecture diagram and component table, performance/security/versioning/conformance details, and completed Covered Code for `plugin/`.
- 2026-12-23 - openspec-templater - Restructured to match spec template.
