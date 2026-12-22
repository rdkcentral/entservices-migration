# Migration Plugin (org.rdk.Migration)

## Purpose
Expose, through a Thunder (WPEFramework) JSONRPC plugin, the device boot type and the ENTOS migration status, so that platform components and apps can coordinate an OS migration.

## Overview
This spec describes the behavior implemented in `plugin/` and verified by `Tests/`; where the docs (`PRODUCT.md`, `ARCHITECTURE.md`) disagree with the code, the code is authoritative (see Known Gaps under Description).

`org.rdk.Migration` offers three methods: `getBootTypeInfo`, `getMigrationStatus` and `setMigrationStatus`. It is split into a plugin shell (`Migration`) and an out-of-process implementation (`MigrationImplementation`) behind `Exchange::IMigration` (`entservices-apis`, `@json 1.0.0`).

## Description
- Boot type is read from the file `/tmp/bootType` (property `BOOT_TYPE`).
- Migration status is **written** to the file `/opt/secure/persistent/MigrationStatus` and **read** from the RFC/TR181 parameter `Device.DeviceInfo.Migration.MigrationStatus` (via `getRFCParameter("thunderapi", ...)`). The plugin does not read back its own file or write the RFC parameter.
- Status reads and writes emit the telemetry event `WPE_INFO_MigStatus_split` through `t2_event_s`.

### Known Gaps (code vs documentation)
- Storage asymmetry: `set` writes a file but `get` reads the RFC parameter; nothing in this plugin keeps them in sync. The interface comment says `setMigrationStatus` "sets the tr181 MigrationStatus parameter".
- Docs claim thread-safe atomic updates, caching, and a JSONRPC `-32602` error; the code has no locking or caching, and the temp-file path is fixed, so concurrent writers could race. Error codes are the Thunder codes listed under External Interfaces.
- `Deactivated` is never registered as a notification sink, so it is not invoked on remote connection loss at runtime (only by tests).
- Thunder config declares precondition `Platform`, while the plugin `Metadata` preconditions are empty.
- `Information()` returns an empty string.

## Requirements

### Requirement: Plugin identity and activation
The plugin SHALL be registered with callsign `org.rdk.Migration`, API version 1.0.0, autostart disabled, and precondition `Platform` in its Thunder config. It SHALL instantiate its implementation out of process via `Root<Exchange::IMigration>("MigrationImplementation", 5000ms)`.

#### Scenario: Successful initialization
- **WHEN** Thunder activates the plugin and the implementation is created
- **THEN** `Initialize` returns an empty string and `getBootTypeInfo`, `getMigrationStatus` and `setMigrationStatus` are registered on JSONRPC

#### Scenario: Implementation cannot be created
- **WHEN** `Root<IMigration>` returns null
- **THEN** `Initialize` returns `Migration plugin could not be initialised` and no JSONRPC methods are registered

### Requirement: Plugin shutdown
On `Deinitialize` the plugin SHALL unregister the JSONRPC methods, release the implementation, terminate the remote connection if present, release the shell and reset its connection id to 0. Failure to terminate the connection (exception) SHALL be logged and SHALL NOT prevent the release of the connection and the shell.

#### Scenario: Remote connection terminate throws
- **WHEN** `connection->Terminate()` throws during `Deinitialize`
- **THEN** a warning is logged, the connection and the shell are still released, and `Deinitialize` completes

### Requirement: Out-of-process crash handling
`Deactivated(connection)` SHALL submit a `DEACTIVATED` job with reason `FAILURE` for the shell only when `connection->Id()` equals the plugin's connection id.

#### Scenario: Matching connection id
- **WHEN** `Deactivated` is called with the plugin's connection id
- **THEN** a plugin deactivation job is submitted to the worker pool

#### Scenario: Different connection id
- **WHEN** `Deactivated` is called with another connection id
- **THEN** no job is submitted

### Requirement: Get boot type
`getBootTypeInfo` SHALL read the `BOOT_TYPE` property from `/tmp/bootType` and return `bootType` as one of `BOOT_INIT`, `BOOT_NORMAL`, `BOOT_MIGRATION`, `BOOT_UPDATE`. It SHALL return `ERROR_FILE_IO` if the file or property cannot be read or the value is not one of those four strings.

#### Scenario: Valid boot type
- **WHEN** `/tmp/bootType` contains `BOOT_TYPE=BOOT_MIGRATION`
- **THEN** the call returns `ERROR_NONE` with `bootType` = `BOOT_MIGRATION`

#### Scenario: Unknown boot type value
- **WHEN** `/tmp/bootType` contains `BOOT_TYPE=BOOT_FOO`
- **THEN** the call returns `ERROR_FILE_IO`

#### Scenario: Missing file
- **WHEN** `/tmp/bootType` does not exist
- **THEN** the call returns `ERROR_FILE_IO`

### Requirement: Get migration status
`getMigrationStatus` SHALL read the RFC parameter `Device.DeviceInfo.Migration.MigrationStatus` and return `migrationStatus` as one of the eight status names listed under External Interfaces. On success it SHALL emit telemetry event `WPE_INFO_MigStatus_split` with `Current ENTOS Migration Status is <STATUS>`. It SHALL return `ERROR_FILE_IO` if the RFC call fails or the value is unknown.

#### Scenario: Valid RFC value
- **WHEN** the RFC parameter returns `DEVICE_SETTINGS_MIGRATED`
- **THEN** the call returns `ERROR_NONE` with `migrationStatus` = `DEVICE_SETTINGS_MIGRATED` and a telemetry event is sent

#### Scenario: RFC failure
- **WHEN** `getRFCParameter` returns a status other than `WDMP_SUCCESS`
- **THEN** the call returns `ERROR_FILE_IO`

#### Scenario: Unrecognised RFC value
- **WHEN** the RFC parameter value is not one of the eight status strings
- **THEN** the call returns `ERROR_FILE_IO`

### Requirement: Set migration status
`setMigrationStatus` SHALL persist the status name to `/opt/secure/persistent/MigrationStatus` by writing `MigrationStatus.tmp` and renaming it over the target, then emit `WPE_INFO_MigStatus_split` and return `ERROR_NONE` with `success` = true. It SHALL return `ERROR_FILE_IO` on temp-file open or rename failure, and `ERROR_INVALID_PARAMETER` for an undefined enum value. No transition ordering is enforced.

#### Scenario: Valid status
- **WHEN** `setMigrationStatus` is called with `STARTED`
- **THEN** the file contains `STARTED`, the call returns `ERROR_NONE` and `success` = true

#### Scenario: Persistence failure
- **WHEN** the temp file cannot be opened or the rename fails
- **THEN** the call returns `ERROR_FILE_IO`

#### Scenario: Invalid status
- **WHEN** the status is missing, malformed or not a defined enum value
- **THEN** the call fails (JSONRPC parameter error, or `ERROR_INVALID_PARAMETER` from the implementation) and no file is written

#### Scenario: Sequence of updates
- **WHEN** statuses are set in order `STARTED`, `PRIORITY_SETTINGS_MIGRATED`, `MIGRATION_COMPLETED`
- **THEN** each call succeeds and the file holds the most recently set status

## Architecture / Design
```
 JSONRPC client
      |  org.rdk.Migration.<method>
      v
 Migration  (IPlugin + JSONRPC, Exchange::JMigration::Register)
      |  Root<IMigration>, out-of-process, 5000 ms
      v
 MigrationImplementation (Exchange::IMigration)
   getBootTypeInfo     <-- /tmp/bootType
   setMigrationStatus  --> /opt/secure/persistent/MigrationStatus (tmp + rename)
   getMigrationStatus  <-- RFC Device.DeviceInfo.Migration.MigrationStatus
   set/get             --> T2 event WPE_INFO_MigStatus_split
```
Build outputs: `WPEFrameworkMigration.so` (shell) and `WPEFrameworkMigrationImplementation.so` (implementation), installed to `${CMAKE_INSTALL_PREFIX}/lib/${STORAGE_DIRECTORY}/plugins`. The implementation links the Telemetry library when found and `TestMocklib` for L2 builds. Config keys: `PLUGIN_MIGRATION_MODE`, `PLUGIN_MIGRATION_STARTUPORDER`.

### Components and code mapping
| Component / layer | Responsibility | Code |
|---|---|---|
| Plugin shell (`Migration`) | Thunder `IPlugin`/`JSONRPC` lifecycle, JSONRPC registration, `Deactivated` handling | `plugin/Migration.h`, `plugin/Migration.cpp` |
| Implementation (`MigrationImplementation`) | Boot type read, status persistence, RFC read, telemetry | `plugin/MigrationImplementation.h`, `plugin/MigrationImplementation.cpp` |
| Module definition | `MODULE_NAME` Plugin_Migration, module declaration | `plugin/Module.h`, `plugin/Module.cpp` |
| Helper utilities | Logging macros and `/tmp/bootType` property parsing (`Utils::readPropertyFromFile`) from `UtilsLogging.h` and `UtilsgetFileContent.h` | provided by `${NAMESPACE}Helpers` |
| Config and build | Callsign, autostart, precondition, root locator; CMake targets | `plugin/Migration.config`, `plugin/Migration.conf.in`, `plugin/CMakeLists.txt` |

Orphaned-code notes (from the coverage report): `Information()` returns an empty string via `return string();` in `plugin/Migration.cpp`; the destructor `~Migration` and the private `Deactivated` handler are declared in `plugin/Migration.h`; `file` is the `std::ofstream` used to write the temporary status file in `SetMigrationStatus` and to create `/tmp/bootType` in tests.

## External Interfaces
| Method | Params | Result | Errors |
|---|---|---|---|
| `getBootTypeInfo` | none | `{bootType}` | `ERROR_FILE_IO` |
| `getMigrationStatus` | none | `{migrationStatus}` | `ERROR_FILE_IO` |
| `setMigrationStatus` | `{status}` | `{success}` | `ERROR_FILE_IO`, `ERROR_INVALID_PARAMETER` |

Enums: BootType = {BOOT_INIT, BOOT_NORMAL, BOOT_MIGRATION, BOOT_UPDATE}; MigrationStatus = {NOT_STARTED, NOT_NEEDED, STARTED, PRIORITY_SETTINGS_MIGRATED, DEVICE_SETTINGS_MIGRATED, CLOUD_SETTINGS_MIGRATED, APP_DATA_MIGRATED, MIGRATION_COMPLETED}. The plugin emits no JSONRPC events.

### Usage examples
Generated API documentation is in `Migration.md`; a quick-start is in `plugin/README.md`. Endpoint: `http://127.0.0.1:9998/jsonrpc`.

```json
{"jsonrpc": "2.0", "id": 0, "method": "org.rdk.Migration.getBootTypeInfo"}
{"jsonrpc": "2.0", "id": 0, "result": {"bootType": "BOOT_MIGRATION"}}

{"jsonrpc": "2.0", "id": 1, "method": "org.rdk.Migration.getMigrationStatus"}
{"jsonrpc": "2.0", "id": 1, "result": {"migrationStatus": "STARTED"}}

{"jsonrpc": "2.0", "id": 2, "method": "org.rdk.Migration.setMigrationStatus", "params": {"status": "STARTED"}}
{"jsonrpc": "2.0", "id": 2, "result": {"success": true}}
```

## Performance
No performance requirement is enforced or measured in the code or tests. The following targets are only documented in `ARCHITECTURE.md` and are unverified:
- Latency target: status read/write under 100 ms; RFC parameter access under 200 ms; plugin initialization under 1 second.
- Memory target: about 1-2 MB resident; no continuous polling.
- Test coverage: no L1 or L2 test measures these values.
- Result: no measured results exist; see Open Queries.

## Security
- The persisted status lives under `/opt/secure/persistent/`, which is the secure persistent location, so the file is not in a world-writable path such as `/tmp`.
- The plugin handles no credentials or tokens itself. Access control relies on the Thunder security token mechanism (authorization is a framework concern).
- Threat analysis: the plugin trusts `/tmp/bootType`, a writable temporary path; an attacker able to write it can change the reported boot type. Input is restricted to known enum strings, and unknown values are rejected, which limits the risk of malformed input.
- The plugin SHALL accept only the eight defined status values on write (see Set migration status).
- The write uses write-to-temp-then-rename, so readers never observe a partially written file.
- Validation: L1 and L2 tests verify rejection of invalid, missing and malformed `status` parameters and of unknown boot type values. No dedicated security audit or scan is recorded.

## Versioning & Compatibility
- Scheme: API version 1.0.0 (major 1, minor 0, patch 0 via `API_VERSION_NUMBER_*` in `Migration.cpp`); the interface is `@json 1.0.0` in `entservices-apis` (`IMigration.h`, `ID_MIGRATION`). Plugin sources are built as C++11.
- Compatibility: 1.0.0 defines no deprecated or legacy method aliases. The JSONRPC method names and the enum string names are the client-visible surface. The code does not state a formal backward/forward compatibility policy (see Open Queries).
- Migration path: the plugin itself supports the legacy-to-ENTOS OS transition through the `BOOT_MIGRATION` boot type and the eight migration statuses. `ARCHITECTURE.md` lists additional states, boot types and events as possible future extensions.

## Conformance Testing & Validation
- L1 test suite (`Tests/L1Tests/tests/test_Migration.cpp`): method registration, boot type values and failures, status setting per enum, invalid/missing/malformed params, RFC error, plugin Initialize/Deinitialize/Deactivated paths.
- L2 test suite (`Tests/L2Tests/tests/Migration_L2Test.cpp`): end-to-end getBootTypeInfo, get/setMigrationStatus, status sequence, enum coverage, RFC success/failure/invalid value, invalid parameters.
- Automation: tests run in GitHub workflows `.github/workflows/L1-tests.yml`, `L2-tests.yml` and `tests-trigger.yml` (CI pipeline), using mocks from `entservices-testframework`.
- How to run: locally with `act` as described in `Tests/README.md` (`./bin/act -W .github/workflows/tests-trigger.yml -s GITHUB_TOKEN=<token>`); a test run reports pass or fail per test case.
- Results: pass/fail results are tracked by the CI run for each pull request; no coverage percentage is recorded in this repo.

## Covered Code
- plugin/Migration.cpp:
    - Migration::Initialize
    - Migration::Deinitialize
    - Migration::Information
    - Migration::Deactivated
    - string (return type in `Migration::Information`, detected by the coverage script as a method)
- plugin/Migration.h:
    - Migration
    - ~Migration
    - Deactivated
- plugin/MigrationImplementation.cpp:
    - MigrationImplementation::SetMigrationStatus
    - MigrationImplementation::GetMigrationStatus
    - MigrationImplementation::GetBootTypeInfo
    - file (std::ofstream temp status file in `SetMigrationStatus`, detected by the coverage script as a method)
- plugin/MigrationImplementation.h:
    - MigrationImplementation
- plugin/Migration.config:
    - callsign, autostart, preconditions, root configuration
- plugin/Migration.conf.in:
    - callsign, autostart, preconditions, root configuration
- plugin/CMakeLists.txt:
    - WPEFrameworkMigration, WPEFrameworkMigrationImplementation targets
- plugin/Module.h:
    - MODULE_NAME (Plugin_Migration)
- plugin/Module.cpp:
    - MODULE_NAME_DECLARATION
- Tests/L1Tests/tests/test_Migration.cpp:
    - MigrationTest, MigrationBootTypeTest, MigrationStatusTest, GetMigrationStatusTest
    - file (std::ofstream creating `/tmp/bootType` in boot type tests)
- Tests/L1Tests/tests/test_UtilsFile.cpp:
    - UtilsFileTest::createFolder_createFile_moveFile_verifyFile
- Tests/L2Tests/tests/Migration_L2Test.cpp:
    - MigrationL2Test
    - CreateMigrationInterfaceObjectUsingComRPCConnection
    - file (std::ofstream creating `/tmp/bootType` in L2 tests)

---

## Open Queries
- Should `setMigrationStatus` also update the RFC/TR181 parameter, or is another component (e.g. a script reading the file) expected to do so?
- Is it intended that unknown `/tmp/bootType` values and RFC failures both map to `ERROR_FILE_IO` rather than a more specific code?
- Should status transitions be validated (e.g. forbid moving back from `MIGRATION_COMPLETED`)?
- Should a formal backward/forward compatibility policy be defined for API 1.0.0?
- Should the latency and memory targets from `ARCHITECTURE.md` be measured and tested, or removed?
- `Migration.md` (generated) lists `MIGRATION_STATUS_*` names in the `getMigrationStatus`/`setMigrationStatus` descriptions, while the actual JSON values are `NOT_STARTED` ... `MIGRATION_COMPLETED`; should the interface comment be fixed in `entservices-apis`?
- Should the `Deactivated` notification be registered, and should `Platform` be added to the metadata preconditions?

## References
- `ARCHITECTURE.md`, `PRODUCT.md`, `plugin/README.md`, `Migration.md` (generated API documentation), `Tests/README.md`
- `entservices-apis/apis/Migration/IMigration.h`

## Change History
- 2026-12-22 - openspec-explore - Initial baseline spec generated from code and tests.
- 2026-12-22 - openspec-templater - Restructured to match spec template.
- 2026-12-22 - openspec-coverage - Covered orphaned code from the coverage report; added component mapping, usage examples, performance targets, and security/versioning/conformance detail.
