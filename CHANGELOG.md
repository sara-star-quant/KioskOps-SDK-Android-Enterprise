# Changelog

All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

## [1.7.0] - 2026-12-06

The audit chain core moves into its own module, `kioskops-verify`, built for JVM, Android and iOS, and the SDK behaves as in 1.6.1. Update; no action is needed. The iOS runtime of the SDK itself is not in this release: only the audit chain core builds for iOS.

### Upgrade notes

- **The SDK now depends on `com.sarastarquant.kioskops:kioskops-verify`.** Gradle resolves it with the SDK; a build that does not use Gradle metadata sees an empty root pom for it. `AuditCheckpoint` ships from that module with the same package and class name, so source and binary callers are unaffected.
- **`AuditChainCore.verifyCheckpointSignature` takes a `SignatureVerifier`** instead of a `DeviceAttestationProvider`. It is not public API of the SDK; only code that reached into the core is affected.

### Changed

- **Golden vectors run on JVM, Android and the iOS simulator** from one JSON file, pinning the hash chain format on every target.
- **CI checks the source license headers and keeps `THIRD_PARTY_NOTICES.md` in step with the runtime classpath**, and refuses licenses outside an allow list.
- **The release workflow publishes `kioskops-verify` from a macOS job before the SDK.**
- Build tooling pins `opentelemetry-api` and `opentelemetry-context` to 1.68.0 (Dependabot alerts 98 and 99); they reach only the Kotlin Swift export worker and never ship in the AAR.
- Dependency updates: AGP 9.5.3, Gradle 9.9.3, androidx lifecycle 2.11.1, bouncycastle 1.87, plexus-utils 4.2.0, jazzer 0.30.0, CycloneDX plugin 3.6.1.

## [1.7.0-rc1] - 2026-11-25

A pre-release of 1.7.0, not a stable version. The audit chain core moves into its own module, `kioskops-verify`, built for JVM, Android and iOS, and the SDK behaves as in 1.6.1. Try it on a test fleet; production apps stay on 1.6.1 until 1.7.0.

### Upgrade notes

- **The SDK now depends on `com.sarastarquant.kioskops:kioskops-verify`.** Gradle resolves it with the SDK; a build that does not use Gradle metadata sees an empty root pom for it. `AuditCheckpoint` ships from that module with the same package and class name, so source and binary callers are unaffected.
- **`AuditChainCore.verifyCheckpointSignature` takes a `SignatureVerifier`** instead of a `DeviceAttestationProvider`. It is not public API of the SDK; only code that reached into the core is affected.
- **Pin `1.7.0-rc1` explicitly to try it.** It is marked as a GitHub pre-release and is not the latest release.

### Changed

- **Golden vectors run on JVM, Android and the iOS simulator** from one JSON file, pinning the hash chain format on every target.
- **CI checks the source license headers and keeps `THIRD_PARTY_NOTICES.md` in step with the runtime classpath**, and refuses licenses outside an allow list.
- **The release workflow publishes `kioskops-verify` from a macOS job before the SDK.**
- Dependency updates: androidx lifecycle 2.11.1, bouncycastle 1.87, Gradle 9.9.2, plexus-utils 4.2.0, jazzer 0.30.0, CycloneDX plugin 3.6.1.

## [1.6.1] - 2026-11-19

An erased user and a replaced signing key no longer make a valid audit chain look tampered, and signed audit exports now carry what an outside reader needs to recompute each hash. No schema change and no change to the checkpoint payload. Update; no action is needed unless you pin checkpoints on a server (see the key replacement note).

### Upgrade notes

- **User erasure keeps the audit chain verifiable.** `DataRightsManager.deleteUserData` removes the audit rows and appends one `user_data_deleted` row in the same transaction. The row lists the removed seq runs by boundary hash and carries no user id. `verifyChainIntegrity` returns Valid for such chains. A chain already broken by an erase made before this release stays Broken until retention prunes past those rows.
- **A replaced signing key is recorded.** When the key changes, the chain gets a `signing_key_changed` row and a new chainGeneration. A server that pins checkpoints reports the generation change as Regressed under rule R1, which is the intended alarm; re-pin the device by your operator procedure. Signatures made before the change keep verifying against the public key stored in the first marker. A key lost before upgrading cannot be detected afterwards.
- **Retention keeps signing key markers working.** Before pruning past the marker that governs the surviving rows, retention appends a copy of it. When a later marker still needs the older one, the prune waits until that later marker is itself old enough.
- **`DeviceAttestationProvider` gains `signingKeyId()`, `signingPublicKey()` and `verifyWithPublicKey()`.** They have defaults, so existing Kotlin and Java implementations keep compiling. A provider that implements them gets key-change markers.
- **`PersistentAuditTrail.deleteEventsByUserId` is deprecated.** It still removes chain links without a record. Use `deleteUserData`.
- **The retry ceiling is stated in code.** `Backoff.CEILING_MS` is 10,240,000 ms (about 2.8 hours). Behavior is unchanged; the older 6 hour figure was unreachable.

### Changed

- **`NOTICE` and `THIRD_PARTY_NOTICES.md` ship in the repository** and list the 70 runtime artifacts with their licenses.
- **Signed audit exports carry `seq` and `formatVersion` on every line**, so a reader can recompute each hash without the device. Existing fields are unchanged.

## [1.6.0] - 2026-11-16

The audit trail becomes something a server can anchor, and a sync flush no longer strands events when it is cancelled or fails. Upgrading migrates the audit database in place; read the upgrade notes first.

### Upgrade notes

- **Audit database schema 2 to 3.** It migrates on first open and SDK 1.5.x cannot open it afterwards. Rolling back needs the app data cleared.
- **Java source calling the 9-argument `SecurityPolicy` constructor stops compiling.** Binary callers still link. Use Kotlin named arguments, or pass the new `signedAuditCheckpoints` argument.
- **FedRAMP, CUI, CJIS, GDPR, and ASD presets now send an `auditCheckpoint` object with each sync batch.** Servers that validate the batch schema strictly must accept it (`docs/openapi.yaml`). `signedAuditCheckpoints = false` restores the old request body.
- **Retention deletes only the contiguous run of oldest rows past the cutoff.** After a backward clock step some rows stay longer than the window; none are deleted early.
- **Erasing a user's audit rows makes chain verification report a break**, and a pinning server reports a forked chain. See `docs/SECURE_DESIGN.md` for the erase and wipe limits.
- The `@RestrictTo` audit entity, chain state, and DAO classes changed signatures. They are not public API.

### Added

- `SecurityPolicy.signedAuditCheckpoints` and an `auditCheckpoint` field on the batch request: a signed head, count, and prune point linked to the last checkpoint the server acknowledged, so a server can detect rollback, truncation, and rewrites. The server rules and their limits are in `docs/SECURE_DESIGN.md`.
- Audit events carry a sequence number and a hash-format version. New events use a length-prefixed hash input, so a pipe in an event name cannot alias another event; v1 events keep verifying under their original rules.

### Changed

- Audit verification reads the chain in pages, orders by sequence instead of timestamp, and records where retention pruned.
- Sync flushes are serialized, so checkpoints reach the server in the order the device created them.
- A sync batch returns to the queue without an attempt bump when the flush is cancelled, the transport throws, or the audit checkpoint cannot be created. A throwing transport or signer yields `TransientFailure` (`transport_exception: <Class>` or `checkpoint_failed`) instead of an exception.
- An event whose stored payload cannot be decoded is no longer sent and no longer stalls its batch: it is reported `RETRY_SCHEDULED` or `QUARANTINED` with error `payload_decode_failed`, counts as rejected, and is quarantined at `maxAttemptsPerEvent`.
- Docs say "hash-chained audit trail a server can anchor" instead of "tamper-evident", and state what each claim covers.

### Fixed

- Events recorded in the same millisecond, or across a backward clock step, no longer verify as a broken chain.
- A fully pruned or head-pruned audit database from 1.5.x verifies as valid after the upgrade.


## [1.5.0] - 2026-11-08

Additive API only: a delivery listener and `enforceRetention()`. No breaking changes.

### Added

- `KioskOpsSdk.enforceRetention()` and a periodic retention worker scheduled by `applySchedulingFromConfig()`. Retention no longer depends on a heartbeat succeeding; `heartbeat()` still enforces it, so manual callers are unaffected.
- `KioskOpsSdk.setDeliveryListener()` reports a per-event `EventDelivery` (`DELIVERED`, `RETRY_SCHEDULED`, `QUARANTINED`) after the server acknowledges a sync batch. No payloads in the callback; a throwing listener is logged and ignored.
- Public API guard: `:kiosk-ops-sdk:checkApi` fails the build when the release API differs from `kiosk-ops-sdk/api/kiosk-ops-sdk.api`; `updateApi` refreshes it. Uses Kotlin `abi-tools`.

### Changed

- The six `*Blocking` Java wrappers share one internal helper; signatures and behavior are unchanged.
- Pin guava to 33.8.0-jre on the build classpaths (build tooling only; not in the AAR).

## [1.4.2] - 2026-11-08

No SDK API changes. Runtime dependencies and CI actions updated.

### Changed

- Update okhttp to 5.5.1 and sqlcipher-android to 4.19.1.
- Update androidx core-ktx 1.19.1, work 2.12.0, datastore 1.3.0, kotlinx-serialization 1.12.0, kover 0.9.11, junit 6.1.3.
- Update CI actions: upload-artifact, deploy-pages, attest-build-provenance, gradle/actions wrapper-validation and dependency-submission.

## [1.4.1] - 2026-10-22

No SDK API or runtime behavior changes. Dependency fixes are in build and test tooling; the AAR now targets Java 17 and a Kotlin 2.3 language floor (see Changed).

### Security

- Raise build-tooling dependency pins: bouncycastle 1.86, netty 4.1.139.Final, jackson 2.18.12 (doc build) and 2.21.8 (gradle plugins), wire 6.4.7, freemarker 2.3.35, jsoup 1.23.2.
- Update Kotlin to 2.4.21.
- Pin the ClusterFuzzLite base image by digest.

### Changed

- The AAR now emits Java 17 bytecode instead of Java 21, matching the documented Java 17+ requirement.
- Kotlin language and API version are pinned to 2.3, so consumers need Kotlin 2.3 or newer. The README requirement now says so.
- Compile against Android API 37 (required by androidx core-ktx 1.19.0). minSdk is unchanged.
- Update androidx room 2.8.5, androidx benchmark 1.5.0, gradle 9.6.1, junit 6.1.1, and CI actions.

### Fixed

- CodeQL analyze and init now run the same action version.
- OpenSSF Scorecard workflow pulls its image from ghcr.io after gcr.io began refusing pulls.
- `periodicWorkIsEnqueuedByTag` no longer fails when the worker is already running at assertion time.

## [1.4.0] - 2026-06-24

### Fixed

- Database encryption crashed on the first database open with `UnsatisfiedLinkError`. `cuiDefaults()`
  (and any config that enables `encryptDatabase`) loaded the SQLCipher factory by reflection but never
  called `System.loadLibrary("sqlcipher")`. The SDK now loads the native library before use. Consumers
  using database encryption must depend on `net.zetetic:sqlcipher-android`; see `docs/sample-app.md`.

### Added

- On-device reliability suite that boots the SDK under every compliance preset and runs the queue,
  encrypted-database, sync, and data-rights flows on an emulator. It gates pull requests and caught the
  encryption crash above.
- ClusterFuzzLite continuous fuzzing for the payload codec, on pull requests and a weekly batch.

### Removed

- The `kioskops-bom` Maven BOM. It constrained a single artifact, so it added publish complexity and
  consumer ceremony with no version-alignment value. Depend on `kiosk-ops-sdk` directly. A BOM can
  return additively if the SDK ever splits into multiple co-versioned artifacts.

## [1.3.1] - 2026-06-20

Release-pipeline fixes only. No API or runtime changes; artifacts are identical in behavior to 1.3.0.

### Fixed

- Maven Central multi-module publish. The vanniktech publish plugin loaded its `MavenCentralBuildService`
  under two classloaders when applied only in the `kiosk-ops-sdk` and `kioskops-bom` subprojects, so
  `publishAndReleaseToMavenCentral` failed and the release skipped Central. The plugin now loads once at the
  root with `apply false`.
- JitPack builds. `signAllPublications()` ran unconditionally, so JitPack (which has no signing key) failed
  every build with "no configured signatory". Signing is now gated on `signingInMemoryKey`, so Maven Central
  still ships signed artifacts while JitPack and local `publishToMavenLocal` builds succeed unsigned.
- Release workflow no longer swallows a Maven Central publish failure as a warning, and the GitHub Release
  step is idempotent so a release can be re-run safely.

## [1.3.0] - 2026-06-13

Distribution release: coordinated packaging, supported maintenance branches, and
code-surface cleanups. No breaking API changes.

### Added

- `kioskops-bom` Maven BOM (`java-platform`) so consumers can pin the KioskOps version
  once via `platform(...)`; published to Maven Central and GitHub Packages alongside the
  SDK. BOM and Gradle version-catalog usage documented in `docs/INTEGRATION.md`.
- Long-term-support maintenance branches `release/v1.2.x` and `release/v1.1.x`, plus a
  label-triggered backport workflow (`.github/workflows/backport.yml`). Policy in
  `CONTRIBUTING.md`.
- Kover line-coverage report attached to each GitHub Release, with coverage noted in the
  release notes (CII Silver `test_coverage_documented`).
- Detekt baseline-rot CI guard that fails when the committed baseline contains suppressions
  no longer triggered.
- `docs/LEGAL.md`: single canonical legal disclaimer; the nine files that previously carried
  duplicated boilerplate now link to it.

### Changed

- Release signing migrated to cosign 3.x Sigstore bundles (`--bundle`); release assets ship
  one `.bundle` per artifact instead of `.sig` + `.pem`. `docs/RELEASE_VERIFICATION.md`
  documents the new and legacy verification commands.
- `KioskOpsConfig.toString()` is now a multi-line redacted pretty-print (`adminExitPin`
  still redacted; `equals`/`hashCode` unchanged).
- High-security presets (`fedRampDefaults`/`cuiDefaults`/`cjisDefaults`/
  `asdEssentialEightDefaults`) share a private factory; resolved configurations are
  unchanged.

### Fixed

- `SdkLifecycleObserver` now deregisters on `register`/teardown, removing the leaked
  `ProcessLifecycleOwner` observer that intermittently fired `heartbeat("app_backgrounded")`
  across Robolectric test classes. Replaced the `skipLifecycleObserverRegistrationForTesting`
  workaround with proper isolation.

### Removed

- Dead `apiCheck` step from `scripts/pre-release-verify.sh` and the orphan
  binary-compatibility-validator catalog entries (BCV was dropped in 1.2.1).

## [1.2.2] - 2026-06-12

Build toolchain upgrade and dependency security hygiene. No SDK API changes.

### Security

- Pinned `io.netty` to 4.1.135.Final across all subproject configurations. netty
  is a transitive of `grpc-netty` in the Android Unified Test Platform (test
  execution only); it is absent from `releaseRuntimeClasspath` and never ships
  in the AAR. Closes GHSA-3qp7-7mw8-wx86 and GHSA-x4gw-5cx5-pgmh (netty-handler,
  high) and GHSA-5x3r-wrvg-rp6q and GHSA-c2gf-v879-257j (netty-codec-http2, medium).

### Changed

- Android Gradle Plugin 9.1.1 -> 9.2.1
- Gradle 9.3.1 -> 9.5.1
- Migrated `publishToMavenCentral(SonatypeHost.CENTRAL_PORTAL)` to the no-arg
  `publishToMavenCentral()`; Central Portal is the default and the `SonatypeHost`
  overload was removed in vanniktech maven-publish 0.36.0. Same publish target.
- Sample app error-listener wiring no longer uses reflection.

### Dependencies

- kotlin 2.3.20 -> 2.3.21
- kotlinx-coroutines 1.10.2 -> 1.11.0
- junit5 6.0.3 -> 6.1.0
- vanniktech maven-publish 0.30.0 -> 0.36.0
- actions/checkout 6.0.2 -> 6.0.3
- actions/dependency-review-action 4.9.0 -> 5.0.0
- codeql-action 4.35.3 -> 4.36.2
- sigstore/cosign-installer 4.1.1 -> 4.1.2

## [1.2.1] - 2026-05-28

Build toolchain upgrade. No SDK API changes.

### Changed
- Android Gradle Plugin 8.10.1 -> 9.1.1
- Gradle 8.11.1 -> 9.3.1
- JDK toolchain 17 -> 21
- Migrated to AGP 9's built-in Kotlin; removed `kotlin-android` plugin
- Bouncy Castle force-resolution extended to all subproject configurations (1.84)

### Removed
- binary-compatibility-validator (discontinued, incompatible with AGP 9 built-in Kotlin); `.api` file retained

### Fixed
- Flaky `heartbeat reason is reflected in healthCheck` test caused by leaked lifecycle observer

### Dependencies
- detekt 1.23.7 -> 1.23.8
- cyclonedx 3.2.3 -> 3.2.4
- foojay-resolver-convention 0.9.0 -> 1.0.0
- codeql-action 4.35.2 -> 4.35.3
- gradle/actions 4.4.1 -> 6.1.0
- actions/setup-java 4.7.1 -> 5.2.0
- actions/deploy-pages 4.0.5 -> 5.0.0
- actions/upload-pages-artifact 3.0.1 -> 5.0.0

## [1.2.0] - 2026-04-20

Reliability and security hardening release. Closes the v1.0 audit follow-ups,
adds the transport-layer integrity upgrade, tightens defaults for
high-security presets, and completes the observability primitives integrators
asked for. No breaking changes; one source-compat nuance on
`DiagnosticsSchedulePolicy` positional constructors noted below.

### Added

- `QueueDao.reconcileStaleSending` and `KioskOpsSdk.init` call site that reset
  queue rows stranded in `SENDING` for more than five minutes back to
  `PENDING`. Events abandoned by a mid-sync crash no longer rot silently
  until retention deletes them.
- `QueueDao.markBatchFailureNoAttemptBump` and `QueueRepository`
  equivalent. `SyncEngine` uses this path for batch-level transient and
  permanent failures so a long outage no longer marches the entire backlog
  to `maxAttemptsPerEvent` and quarantines it.
- `CorruptionHandlingOpenHelperFactory` wraps the Room open-helper factory
  (SQLCipher or framework default) so corruption surfaces via
  `KioskOpsErrorListener.StorageError` and lands in the audit trail before
  Room's default delete-and-recreate runs.
- `SyncPolicy.connectTimeoutSeconds`, `readTimeoutSeconds`,
  `writeTimeoutSeconds`, `callTimeoutSeconds` with fleet-safe defaults
  (15/30/30/60). Previously the SDK-built `OkHttpClient` inherited OkHttp
  defaults with no `callTimeout` at all, so a slow server could stall the
  sync worker indefinitely.
- `QueueDao.countNotSentFlow` and `QueueRepository.countActiveFlow`. These
  back the new Room-reactive `KioskOpsSdk.queueDepthFlow()` and
  `healthStatusFlow()` behavior.
- `DiagnosticsSchedulePolicy.maxExportBytes` (default 50 MiB) caps the
  diagnostics ZIP size. Oversized entries are omitted and a
  `truncation.txt` marker is added to the ZIP.
- `RemoteConfigPolicy.PilotConfig` nested annotation.
  `RemoteConfigPolicy.pilotDefaults` is now `@RequiresOptIn(WARNING)` so
  production call sites must acknowledge the lower-security posture.
- `InstallSecret.zeroize(bytes)` helper for defense-in-depth zeroing of
  caller-owned secrets after use.
- New documentation in `docs/`:
  - `TROUBLESHOOTING.md` operator runbook with nine symptom-diagnosis-fix
    recipes.
  - `SECURE_DESIGN.md` seven design principles the SDK is built to.
  - `HARDENING.md` eleven-item production checklist with compliance
    rationale per item.
  - `VULNERABILITY_RESPONSE.md` SLA, severity bands, coordinated-disclosure
    expectations.
- GitHub Pages publishing of the Dokka API reference via
  `.github/workflows/dokka-pages.yml`. The published site replays the same
  Dokka HTML output used for the Maven Central javadoc JAR.

### Changed

- `SecureKeyDerivation.deriveDeterministic` now uses HKDF-SHA256 (RFC 5869)
  instead of PBKDF2 over an `ISO-8859-1` char-array bridge. HKDF is the
  correct primitive for reproducible derivation from high-entropy keying
  material; the prior PBKDF2 path was lossy across JCE providers. Output
  bytes differ; `deriveDeterministic` has no production callers yet, so
  the change is behavior-safe.
- `InstallSecret.getOrCreate` now wraps the per-install secret with an
  Android Keystore AES-GCM key (parity with `DatabaseEncryptionProvider`).
  Legacy unwrapped entries are migrated in place on first access. Callers
  using the SDK's idempotency path are unaffected.
- `FileSink.emit` is now guarded by a dedicated monitor. Prior
  `AtomicInteger + ConcurrentLinkedDeque` racing drained the buffer to
  empty on a single overflow event and could produce negative sizes under
  concurrent emit.
- `KioskOpsSdk.shutdown` flushes the final audit and telemetry record under
  `NonCancellable` before cancelling `sdkJob`. Prior ordering cancelled
  the scope first and the `sdk_shutdown` entry was silently dropped.
- `applySchedulingFromConfig` now uses `ExistingPeriodicWorkPolicy.KEEP`
  for both the heartbeat and event-sync periodic work. Prior `UPDATE`
  reset WorkManager's exponential-backoff counter on every SDK init,
  which caused a crash-loop app to retry immediately instead of backing
  off.
- `RemoteConfigManager._configUpdates` uses
  `BufferOverflow.DROP_OLDEST`. Prior default-SUSPEND could back-pressure
  the applier's critical path from a slow collector.
- `CertificatePinningInterceptor` usage replaced with OkHttp's native
  `okhttp3.CertificatePinner` installed on the `OkHttpClient.Builder`.
  Pin validation now runs inside the TLS handshake, so a rogue server
  cannot receive a request body before the SDK rejects the connection.
  The interceptor class is retained as `@Deprecated(WARNING)` for source
  compatibility; removal targeted for 1.4.0.
- `KioskOpsSdk.queueDepthFlow()` and `healthStatusFlow(intervalMs)` are
  Room-reactive since this release. `queueDepthFlow` emits on DB change,
  not on timer; `healthStatusFlow` combines DB change with the ticker so
  non-reactive fields still refresh on schedule. The `intervalMs` parameter
  on `queueDepthFlow` is retained for binary compatibility but ignored.
- `QueueRepository.markFailed` and `markBatchFailureNoAttemptBump` truncate
  the stored `lastError` at 256 characters with a `...[truncated]` marker,
  bounding DB growth and accidental PII from misbehaving server error
  bodies.
- `DiagnosticsExporter` streams into a byte-counting `OutputStream` and
  respects `DiagnosticsSchedulePolicy.maxExportBytes`.
- `KioskOpsSdk.notifyError` now logs `warn` on listener-side exceptions
  instead of silently swallowing, so a broken host-app error listener is
  observable in logcat and diagnostics.
- High-security preset factories (`fedRampDefaults`, `cuiDefaults`,
  `cjisDefaults`, `asdEssentialEightDefaults`) log `android.util.Log.e`
  when called with an HTTPS `baseUrl` but without certificate pins or
  Certificate Transparency configured.
- Toolchain bump: Kotlin 2.1.0 to 2.3.20, KSP 2.1.0-1.0.29 to 2.3.6,
  kotlinx-serialization-json 1.8.0 to 1.11.0, androidx.room 2.7.1 to
  2.8.4, androidx.lifecycle 2.9.0 to 2.10.0, androidx.work 2.11.1 to
  2.11.2, androidx.test runner/rules/ext-junit bumped to 1.7.0/1.7.0/1.3.0,
  binary-compatibility-validator 0.16.3 to 0.18.1, kover 0.9.1 to 0.9.8.
- Build-classpath CVE pins: bouncycastle bcprov/bcpkix/bcutil/bcpg to 1.84,
  plexus-utils to 4.0.3. Addresses GHSA-c3fc-8qff-9hwx, GHSA-wg6q-6289-32hp,
  the bcpg Uncontrolled Resource Consumption advisory, and
  GHSA-6fmv-xxpf-w3cw. None of these libraries ship in the SDK AAR; they
  are transitive build-time dependencies.
- GitHub org rename across all user-facing URLs (badges, POM metadata,
  CHANGELOG release-tag links, CONTRIBUTING, ROADMAP, release workflow
  summary). Coordinates on Maven Central and PGP-signed artifacts are
  unchanged.

### Deprecated

- `CertificatePinningInterceptor`. Use OkHttp's native
  `okhttp3.CertificatePinner`; the SDK wires this automatically when
  `TransportSecurityPolicy.certificatePins` is non-empty.

### Security

- Closes the v1.0 audit follow-up to replace `deriveDeterministic`'s
  ISO-8859-1 bridge with HKDF.
- Closes the v1.0 audit follow-up to lock `FileSink`'s size counter.
- Closes the v1.0 audit follow-up to move certificate pinning into the
  TLS handshake.
- Closes the v1.0 audit follow-up to warn on high-security presets with an
  HTTPS endpoint but no pins or CT.
- Closes the v1.0 audit follow-up to gate `pilotDefaults` behind opt-in.
- Partial completion of the v1.0 audit follow-up for full SCT verification:
  the native `CertificatePinner` lands now (bigger material win); full
  SCT verification is deferred to v1.3.0 with three candidate
  implementation paths documented in `ROADMAP.md` (self-implement
  RFC 6962, re-vet appmattus once its Scorecard improves, or use
  Conscrypt native CT).

### Source compatibility

- `DiagnosticsSchedulePolicy` data class constructor gains `maxExportBytes`
  as the tenth parameter. Callers using named arguments are unaffected.
  Callers using the nine-arg positional constructor must add the new
  parameter or migrate to named arguments.

### Binary compatibility

- All other additions are purely additive; existing binary-compiled
  consumers continue to resolve. `queueDepthFlow(Long)` retains its
  signature so the `$default` synthetic is unchanged.

## [1.1.0] - 2026-04-18

Security hardening release. Fixes several audit-surfaced confidentiality and
transport defects from the 1.0.0 audit; raises the minimum supported Android
version; adds new typed rejection and exception paths so operators see
encryption failures instead of silent plaintext fallbacks.

### Changed (breaking)

- `minSdk` raised from 31 to 33 (Android 13). Devices on Android 12 / 12L are
  no longer supported.
- `DatabaseEncryptionProvider.createFactory()` now takes a `Context` and the
  SQLCipher passphrase is a 256-bit random value wrapped with the Android
  Keystore AES-256-GCM key (was: `key.encoded` with a broken `.toString()`
  fallback that produced a non-random passphrase on hardware-backed devices).
  Databases encrypted under 1.0.0 cannot be opened on 1.1.0; operators must
  wipe and recreate the Room databases on first launch after upgrade.
- `FieldLevelEncryptor.encryptFields` / `decryptFields` throw
  `FieldEncryptionException` on failure instead of returning the original
  plaintext payload. Events that require field-level encryption but fail the
  operation are now rejected with the new
  `EnqueueResult.Rejected.FieldEncryptionFailed`.
- `MtlsClientBuilder.build` throws `MtlsConfigurationException` on failure
  instead of silently downgrading to an unauthenticated TLS client.
- `CertificateTransparencyValidator` no longer treats a known-CA issuer DN
  as a substitute for embedded SCT presence; the issuer-string bypass was
  not a security boundary and has been removed.

### Security

- `DataRightsManager.wipeAllSdkData` now enumerates the app's `shared_prefs`
  directory and removes every `kioskops*` preferences file plus every Android
  Keystore alias under `kioskops*`. Prior behavior left key metadata, device
  identifiers, and attestation signing keys in place after an Art. 17 wipe.
- Key attestation challenge generated by `KeystoreAttestationProvider` is now
  32 cryptographically random bytes (was: `Build.MODEL:Build.MANUFACTURER:currentTimeMillis()`
  padded to 32 bytes, which allowed trivial replay of attestation blobs
  across same-model devices).
- `KioskOpsConfig.toString()` redacts `adminExitPin`. Previous default data-class
  `toString` included the PIN, allowing it to leak via logs, crash reports, or
  diagnostics bundles.
- `VersionedCryptoProvider.deleteKeyVersion` now logs Keystore deletion
  failures and retains metadata so a future cleanup cycle can retry. Silent
  deletion failures previously orphaned Keystore entries.

### Removed

- `CertificateTransparencyValidator.isFromKnownCa` (internal) and its
  hard-coded CA issuer list.

### Build

- Gradle wrapper validation workflow retained; binary artifact (gradle-wrapper.jar)
  scorecard alert marked as expected-exception.
- SDK module still publishes 1.0.0-API-compatible public surface except for
  the listed breaking changes.

## [1.0.0] - 2026-04-04

Stable release: API freeze, data rights authorization, semantic versioning commitment.

### Added

- `DataRightsAuthorizer` callback for host-app identity verification before export/delete/wipe operations
- `DataRightsOperation` enum: EXPORT, DELETE, WIPE
- `DataDeletionResult.Unauthorized` and `DataExportResult.Unauthorized` result types
- `KioskOpsConfig.requireDataRightsAuthorization` flag (enabled by default in CUI and CJIS presets)
- `KioskOpsSdk.setDataRightsAuthorizer()` for registering the authorization callback
- Migration guide for v0.9.x to v1.0.0

### Changed

- CUI and CJIS presets now require `DataRightsAuthorizer`; without one, data rights operations return `Unauthorized`
- API surface frozen; breaking changes only in major versions per semantic versioning

### Security

- Shared kiosk devices: prevents one user from accessing or erasing another user's local data
- All authorization decisions (allowed, denied, blocked) are audit-logged

## [0.9.0] - 2026-04-04

Lifecycle-aware telemetry, reactive config updates, global PII patterns, anomaly baseline seeding, instrumented tests, and Maven Central publication.

### Added

- `SdkLifecycleObserver` with `ProcessLifecycleOwner` integration: automatic heartbeat on app background transition
- `configUpdateFlow()` reactive API emitting `Applied`, `Rejected`, and `RolledBack` config change events from `RemoteConfigManager`
- Country-specific PII detection patterns: Australian TFN, UK NIN, Canadian SIN, German Steuer-ID, Japan My Number, India Aadhaar, Brazil CPF, South Africa ID
- Safe pattern exclusions for PII scanner: UUIDs, ISO timestamps, and version strings no longer trigger false positives
- Anomaly detection baseline seeding: learning mode via `baselineEventCount`, `seedBaseline()` API, `BaselineStats` data class
- Sample app: `BatchEnqueueActivity` (queue overflow demo), `DataRightsActivity` (GDPR Art. 17/20 walkthrough)
- Instrumented test suite (`androidTest`): crypto on real AndroidKeyStore, Room on device SQLite, WorkManager on real scheduler
- CI emulator step for instrumented tests (main branch only)
- Build attestation summary in CI: test count, coverage percentage, AAR SHA-256, SBOM hash, toolchain versions

### Changed

- `minSdk` raised from 26 to 31 (Android 12); aligns with security baseline and simplifies API surface
- Kover coverage threshold remains at 70%

### Build

- AAR size CI gate enforcing 1.5 MB limit
- Detekt SARIF upload to GitHub Security tab for static analysis findings
- Maven Central publication with GPG signing, sources JAR, and javadoc JAR
- Build attestation summary (test count, coverage, AAR SHA-256, SBOM hash, toolchain versions) appended to CI job summary

### Security

- Global PII detection covers 8 additional country-specific identifier formats
- Anomaly baseline seeding eliminates cold-start blind spot where initial events bypassed anomaly flags
- `ProcessLifecycleOwner` heartbeat ensures telemetry reaches the server even when the app is backgrounded unexpectedly
- Detekt SARIF findings visible in GitHub Security tab for proactive code quality review

### Test Coverage

- 1003 tests (up from 821 in v0.8.0)
- 76.5% line coverage (up from 75.5% in v0.8.0); threshold enforced at 70%
- Instrumented tests: AndroidKeyStore encryption round-trip, Room database operations on real SQLite, WorkManager scheduling on device
- Country-specific PII patterns: positive and negative cases for AU TFN, UK NIN, CA SIN, DE Steuer-ID, JP My Number, IN Aadhaar, BR CPF, ZA ID
- Safe pattern exclusions: UUIDs, timestamps, version strings verified as non-PII
- Anomaly baseline seeding: learning mode transitions, `seedBaseline()` correctness, `BaselineStats` accuracy
- Config update flow: `Applied`, `Rejected`, `RolledBack` event emission and subscriber lifecycle

---

## [0.8.0] - 2026-04-03

Compliance presets, database encryption, reactive APIs, SDK lifecycle, and comprehensive test coverage.

### Added

- `cuiDefaults()` config preset for NIST SP 800-171 / Controlled Unclassified Information deployments
- `cjisDefaults()` config preset for CJIS Security Policy / law enforcement kiosk deployments
- `asdEssentialEightDefaults()` config preset for Australian government (ASD Essential Eight) deployments
- `DatabaseEncryptionPolicy` and `DatabaseEncryptionProvider` for SQLCipher database-at-rest encryption; enabled by default in CUI and CJIS presets
- `DatabaseCorruptionHandler` for corruption recovery with `KioskOpsErrorListener` notification
- `queueDepthFlow()` reactive API for polling-based queue depth observation via Kotlin Flow
- `healthStatusFlow()` reactive API for polling-based health status streaming via Kotlin Flow
- `shutdown()` method for graceful SDK teardown (scope cancellation, singleton cleanup)
- Compliance mapping documents: NIST SP 800-171, CJIS, ASD Essential Eight, BSI IT-Grundschutz, Australian Privacy Act, Data Flow

### Changed

- Package renamed from `com.peterz.kioskops` to `com.sarastarquant.kioskops` (aligns with sarastarquant.com domain)
- Maven group ID changed from `com.peterz.kioskops` to `com.sarastarquant.kioskops`
- `resetForTesting()` now cancels coroutine scopes to prevent test leaks
- Kover coverage threshold raised from 65% to 70%
- CycloneDX plugin upgraded from 2.2.0 to 3.2.3 (fixes CVE-2025-64518, CVE-2025-48924)

### Build

- CUI and CJIS presets enable `DatabaseEncryptionPolicy` by default (requires `sqlcipher-android` on classpath)
- Room databases (`QueueDatabase`, `AuditDatabase`) accept optional `SupportSQLiteOpenHelper.Factory` for encryption

### Test Coverage

- 821 tests (up from 517 in v0.7.0)
- 75.5% line coverage (up from 68% in v0.7.0); threshold enforced at 70%
- Pipeline rejection tests: validation, PII, anomaly, size guardrails, queue overflow, idempotency dedup
- Queue repository tests: overflow strategies (DROP_OLDEST, DROP_NEWEST, BLOCK), byte-based limits, data field preservation
- Transport security tests: certificate pinning (95.3% coverage), CT validation, mTLS
- VersionedCryptoProvider: key rotation, multi-version decrypt, blob validation
- GeofenceManager: state machine, transitions, profiles, listeners

---

## [0.7.0] - 2026-04-02

Pre-1.0 hardening release; Java interop, error observability, supply chain compliance, and test coverage push.

### Added

- `@JvmStatic` on `KioskOpsSdk.init()`, `get()`, `getOrNull()`, `SDK_VERSION` for direct Java access
- `@JvmOverloads` on `enqueue`, `enqueueDetailed`, `quarantinedEvents`, `heartbeat`, `uploadDiagnosticsNow`, `verifyAuditIntegrity`, `processRemoteDiagnosticsTrigger`, `init`, and `KioskOpsConfig` constructor
- Blocking wrapper methods for Java callers: `enqueueBlocking()`, `enqueueDetailedBlocking()`, `syncOnceBlocking()`, `heartbeatBlocking()`, `queueDepthBlocking()`, `healthCheckBlocking()` returning `CompletableFuture`
- `healthCheck()` API returning `HealthCheckResult` (queue depth, sync status, auth state, encryption, SDK version)
- `KioskOpsErrorListener` and `KioskOpsError` sealed class for non-fatal error callbacks via `setErrorListener()`
- `ExperimentalKioskOpsApi` opt-in annotation for experimental APIs
- `DebugLogBroadcastReceiver` for runtime log level toggle via ADB broadcast intent
- `FipsComplianceChecker` for FIPS 140-2/3 runtime detection with documentation of FIPS-compliant SDK crypto operations
- CycloneDX SBOM generation in CI for EO 14028 / FedRAMP supply chain requirements
- Kover 65% line coverage enforcement threshold in CI

### Changed

- `HardwareAcceleratedDetector` now annotated with `@ExperimentalKioskOpsApi` (callers must opt in)
- `GeofenceManager` is now `open` with `protected open` extension point methods (`registerGeofences`, `unregisterGeofences`)
- Removed jackson-core force-patch from Dokka V1 build classpath (Dokka V2 does not use Jackson)
- Added Gradle foojay toolchain resolver for automatic JDK provisioning
- Consumer ProGuard rules updated for new types (`HealthCheckResult`, `KioskOpsErrorListener`, `KioskOpsError`, `ExperimentalKioskOpsApi`)
- Error listener notified on sync transient and permanent failures
- SDK library `isMinifyEnabled` set to `false` for release builds (libraries must not self-minify; consumer R8 handles shrinking)
- Threading KDoc added to all public suspend functions (main-safe vs IO dispatcher)
- Sync ordering limitation documented on `SyncEngine`

### Fixed

- `QuarantinedEventSummary` now annotated with `@Serializable` (was missing, caused runtime crash in diagnostics export)
- `RemoteConfigSignatureTest` test isolation: clearing `ConfigDatabase` singleton in tearDown prevents stale database poisoning across tests
- `ConfigDatabase.setInstance` now accepts nullable to allow clearing singleton in tests

### Build

- CycloneDX SBOM plugin added to build; SBOM artifact uploaded in CI and release workflows
- Kover `koverVerifyDebug` step added to CI pipeline
- SBOM artifact uploaded with 90-day retention
- Dokka V2 plugin mode enabled (`V2EnabledWithHelpers`); CI updated to `dokkaGeneratePublicationHtml`
- room-testing dependency added for migration tests
- Test coverage: 68% line coverage (517 tests, up from 52% / 400 tests in v0.6.0)

### Security

- FIPS 140 runtime checker documents which SDK crypto operations are FIPS-compliant (AES-256-GCM, ECDSA P-256, SHA-256, HMAC-SHA256)
- Dependabot already configured for Gradle and GitHub Actions (verified, not new)

### Documentation

- `GeofenceManager` extension point methods documented with subclass integration guidance
- `DebugLogBroadcastReceiver` usage documented for field technician ADB access

### Test Coverage

- PersistentAuditTrail: record/verify round-trip, chain integrity, retention, GDPR user deletion, statistics, export
- QueueDao: state transitions, backoff eligibility, retention purge, user queries, anomaly filtering, quarantine summaries
- RemoteConfigManager: version monotonicity, cooldown enforcement, A/B variants, rollback, minimum version, disabled policy, missing version
- OkHttpTransport: success path, HTTP 4xx/5xx classification, auth header injection, SDK version header, example.invalid guard
- HealthCheck and ErrorListener: structured status, queue depth reflection, heartbeat reason, error types
- FipsComplianceChecker: runtime detection, data class accessibility
- DevicePostureCollector: device info, groups, resilience to system service failures
- DiagnosticsExporter: ZIP creation, manifest content, health snapshot, quarantined summaries
- Room migrations: QueueDatabase v3->v4 column/index verification, AuditDatabase v1->v2 userId column
- ProGuard integration: sample-app release build with R8 minification validates consumer-rules.pro

### Accessibility

- Sample app rewritten with WCAG 2.1 AA patterns: semantic headings, content descriptions, 48dp touch targets, live region announcements, sufficient contrast

---

## [0.6.0] - 2026-04-01

API freeze readiness release; hardening the API surface, adding quality tooling, removing deprecated APIs, and implementing real config signature verification in preparation for v1.0.

### Added

- Binary Compatibility Validator (BCV) enforcing API stability via `apiCheck` in CI
- Dokka HTML API documentation generation (`dokkaHtml` task)
- Detekt static analysis with baseline configuration
- JaCoCo code coverage reporting (report-only, no enforcement threshold)
- `@RestrictTo(LIBRARY)` annotations on internal Room DAOs, database classes, entities, and WorkManager workers
- Real ECDSA P-256 signature verification for remote config bundles (replaces placeholder stub)

### Changed

- Consumer ProGuard rules refined from blanket keep to categorized rules per API surface, Room, serialization, and WorkManager
- CI pipeline expanded with binary compatibility check, Detekt, JaCoCo coverage, and Dokka doc generation steps
- androidx-core-ktx 1.17.0 -> 1.18.0
- androidx-work 2.11.0 -> 2.11.1
- androidx-datastore 1.2.0 -> 1.2.1
- JUnit 5 5.11.4 -> 5.14.3

### Removed

- `SecurityPolicy.denylistJsonKeys` and `SecurityPolicy.allowRawPayloadStorage` - use `PiiPolicy` for structured PII detection instead
- `EnqueueResult.Rejected.DenylistedKey` - PII detection is now handled by `PiiPolicy` in the enqueue pipeline
- `DataRightsManager.exportLocalFiles()` - use `exportAllLocalData()` instead
- Unused `crypto` parameter from `PersistentAuditTrail` constructor

### Fixed

- `KioskOpsSdk.init()` now throws `KioskOpsAlreadyInitializedException` if called twice (previously silently overwrote the first instance, losing in-memory state)
- `KioskOpsSdk.get()` now throws `KioskOpsNotInitializedException` instead of generic `IllegalStateException`
- `QueueRepository` now distinguishes disk-full (`SQLiteFullException` -> `QueueFull`) from duplicate idempotency key (`SQLiteConstraintException` -> `DuplicateIdempotency`) and unexpected errors (`Unknown`)

### Documentation

- Added `MIGRATION.md` with code examples for all v0.5.x to v0.6.0 breaking changes
- Updated all docs to replace stale "denylist" terminology with `PiiPolicy` references
- Updated CONTRIBUTING.md with new quality tool tasks (Detekt, apiCheck, Dokka, JaCoCo)

### Build

- Switched from JaCoCo to Kover for accurate Kotlin code coverage (JaCoCo underreported by ~40% due to coroutine bytecode)
- `KioskOpsSdk.SDK_VERSION` now reads from `BuildConfig` (injected from `gradle.properties`); version is defined in one place only
- Added `androidx.work:work-testing` for WorkManager test initialization
- Test coverage: 52% line coverage (up from 47% with new tests for metrics, tracing, profiler, init, signature verification, enqueue errors)

### Security

- Internal database classes and WorkManager workers annotated as library-internal to discourage direct consumer access
- Consumer ProGuard rules now explicitly document what is preserved and why
- Remote config signature verification now uses real ECDSA P-256 cryptographic verification (BSI APP.4.4.A3)

---

## [0.5.3] - 2026-03-17

Patch release with documentation, project governance, and release workflow updates.

### Changed

- Copyright holder updated to SARA STAR QUANT LLC across all source files and LICENSE
- Added legal and security disclaimers to README, SECURITY.md, SECURITY_COMPLIANCE.md, FEATURES.md
- Updated documentation with v0.5.0 feature coverage
- Release workflow restructured for immutable release compatibility (workflow_dispatch trigger)
- GitHub Packages publish step is non-fatal on version conflict (safe re-runs)
- Branch protection enabled on main (PR reviews required, build status check)
- SECURITY.md supported versions updated to >= 0.5.x only

---

## [0.5.0] - 2026-03-17

Data quality, compliance, and validation release targeting NGO and US federal (NIST 800-53 / FedRAMP / GDPR) deployments.

### Added

#### Event Validation (NIST SI-10)
- **JsonSchemaValidator** with Draft 2020-12 subset (type, required, properties, pattern, minLength/maxLength, enum, format, minimum/maximum, items, additionalProperties)
- **SchemaRegistry** for thread-safe event type schema management
- **ValidationPolicy** with strict/permissive modes and configurable unknown event type handling
- **ValidationListener** callback interface for validation outcomes

#### PII Protection (NIST SI-19)
- **RegexPiiDetector** with compiled patterns for EMAIL, PHONE, SSN, CREDIT_CARD, ADDRESS, DOB, IP_ADDRESS, PASSPORT, NATIONAL_ID
- **PiiRedactor** for JSON tree manipulation; replaces values with `[REDACTED:TYPE]` markers
- **PiiPolicy** with REJECT, REDACT_VALUE, FLAG_AND_ALLOW actions
- **DataClassification** tagging (PUBLIC/INTERNAL/CONFIDENTIAL/RESTRICTED)
- **HardwareAcceleratedDetector** stub for optional NNAPI-backed inference on API 27+
- Pluggable **PiiDetector** interface for custom implementations

#### Anomaly Detection (NIST SI-4)
- **StatisticalAnomalyDetector** with payload size z-score, event rate anomaly, schema deviation scoring, and field cardinality tracking
- **AnomalyPolicy** with LOW/MEDIUM/HIGH sensitivity and configurable flag/reject thresholds
- Pluggable **AnomalyDetector** interface for custom implementations

#### Field-Level Encryption (NIST SC-28)
- **FieldLevelEncryptor** encrypts individual JSON fields into `{"__enc":"...","__alg":"AES-256-GCM","__kid":"v1"}` envelopes
- **FieldEncryptionPolicy** with per-event-type and default field configuration

#### Compliance APIs
- **DataRightsManager** rewrite with full GDPR support:
  - `exportUserData(userId)` - Art. 20 data portability (ZIP export)
  - `deleteUserData(userId)` - Art. 17 right to erasure
  - `wipeAllSdkData()` - full device-level data wipe
  - `exportAllLocalData()` - replaces deprecated `exportLocalFiles()`
- **RetentionEnforcer** for centralized retention across all stores
- **NistControl** source-retention annotation for compliance mapping
- Minimum audit retention (365 days) per NIST AU-11

#### Database Migrations
- **AuditDatabase v1->v2**: non-destructive migration adding userId column (replaces destructive fallback)
- **QueueDatabase v3->v4**: adds userId, dataClassification, anomalyScore columns

#### Audit Trail Unification
- All SDK events now route through PersistentAuditTrail (Room-backed)
- SyncEngine updated to use PersistentAuditTrail
- userId propagation through enqueue and audit pipelines

#### Debug & Development
- **DebugOverlay** data-only state inspector (queue depth, quarantine count, policy hash, feature flags)
- **PerformanceProfiler** for operation timing (enqueue, validation, PII scan, anomaly, encryption, sync)
- **Config presets**: `KioskOpsConfig.fedRampDefaults()` and `KioskOpsConfig.gdprDefaults()`

### Changed

- `KioskOpsConfig` now includes validationPolicy, piiPolicy, fieldEncryptionPolicy, dataClassificationPolicy, anomalyPolicy
- `KioskOpsSdk.enqueue()` and `enqueueDetailed()` now accept optional `userId` parameter
- `RetentionPolicy` now includes `minimumAuditRetentionDays` (default 365)
- `EnqueueResult` sealed class expanded with ValidationFailed, PiiDetected, AnomalyRejected, PiiRedacted
- `KioskOpsSdk.SDK_VERSION` updated to "0.5.0"
- `gradle.properties` VERSION_NAME updated to "0.5.0-SNAPSHOT"
- PolicyDriftDetector projection includes validation, PII, and anomaly policy knobs

### Deprecated

- `SecurityPolicy.denylistJsonKeys` - use PiiPolicy for structured PII detection
- `DataRightsManager.exportLocalFiles()` - use `exportAllLocalData()`

### Security

- Enqueue pipeline validates events before persistence (NIST SI-10)
- PII detection runs before encryption to satisfy NIST SI-19 scan-before-persist
- All new pipeline steps are fail-safe (try-catch with fallback to allow-through)
- AuditDatabase migration is non-destructive (compliance hazard resolved)
- Anomaly detection catches data exfiltration patterns (NIST SI-4)
- Field-level encryption protects sensitive attributes independently of document encryption

---

## [0.4.0] - 2026-01-25

Observability and developer experience release with geofence-aware policy switching.

### Added

#### Observability Infrastructure
- **ObservabilityPolicy** for centralized observability configuration
  - Configurable logging, tracing, and metrics collection
  - Development, production, and full observability presets
  - Trace sampling rate control (ISO 27001 A.12.4)
- **CorrelationContext** for distributed tracing correlation
  - Thread-local correlation ID propagation
  - W3C Trace Context compatible trace/span IDs
  - Cross-thread context propagation helpers
- **Correlated operations** with automatic timing and metadata
  - `correlatedOperation()` for suspending operations
  - `correlatedBlock()` for blocking operations
  - `trackedOperation()` with success/failure callbacks

#### Structured Logging
- **Multi-sink StructuredLogger** with automatic context enrichment
  - Correlation IDs, trace IDs, thread info auto-included
  - Level filtering per sink (BSI SYS.3.2.2.A12)
- **LogcatSink** for Android Logcat output
  - Configurable tag prefix and min level
  - Key fields visible in log output
- **FileSink** for in-memory ring buffer logging
  - Configurable max lines with automatic rotation
  - JSON and text export formats
  - Filter by level, tag, or correlation ID

#### Distributed Tracing
- **OpenTelemetry-compatible tracing API**
  - TracerProvider, Tracer, SpanBuilder, Span interfaces
  - SpanContext with W3C traceparent support
  - Span events and exception recording
- **KioskOpsTracer** implementation
  - Configurable sampling rate
  - Automatic correlation context integration
  - No-op fallback when tracing disabled

#### Metrics Collection
- **OpenTelemetry-compatible metrics API**
  - MeterProvider, Meter interfaces
  - Counter, Gauge, Histogram instruments
- **MetricRegistry** for in-memory metric storage
  - Thread-safe concurrent data structures
  - Histogram bucket distribution
- **PrometheusExporter** for metrics export
  - Standard Prometheus text format
  - Debug builds only

#### Debug Features
- **EventInspector** for queue debugging (debug builds only)
  - Paginated event listing with metadata
  - Queue statistics and state breakdown
  - Quarantine management (retry, clear)
- **NetworkLoggingInterceptor** for HTTP debugging
  - Request/response logging with correlation
  - Sensitive header redaction
  - Duration timing

#### Geofence-Aware Policy Switching
- **GeofencePolicy** for location-based configuration
  - Circular geofence regions with Haversine distance
  - Priority-based region overlap handling
  - Dwell time and accuracy configuration
  - Privacy-preserving (no coordinate storage - GDPR Art. 5)
- **GeofenceRegion** with validation and containment checks
  - W3C-compliant coordinate validation
  - Min/max radius enforcement (Android limits)
- **PolicyProfile** for named configuration profiles
  - Sync, telemetry, diagnostics policy overrides
  - Factory methods for common profiles (high connectivity, battery saver, offline-first)
- **GeofenceManager** for monitoring lifecycle
  - Permission and location service checks
  - Region transition handling with audit logging
  - Listener interface for callbacks

### Changed

- `KioskOpsConfig` now includes `observabilityPolicy`, `geofencePolicy`, `policyProfiles`
- `gradle.properties` VERSION_NAME updated to "0.4.0-SNAPSHOT"

### Security

- All observability features are opt-in with secure defaults
- Remote logging/tracing endpoints require HTTPS
- Debug features restricted to debug builds via `@RequiresDebugBuild`
- Geofence location processing is local-only (no transmission)

---

## [0.3.0] - 2026-01-25

Fleet operations release focused on enhanced tooling for managing device fleets at scale.

### Added

#### Remote Configuration
- **Push-based config refresh** via managed config or FCM (`RemoteConfigManager`)
  - Version monotonicity enforcement prevents rollback attacks (BSI APP.4.4.A5)
  - Optional ECDSA P-256 signature verification for config bundles
  - Cooldown period prevents rapid config cycling attacks
- **Config versioning and rollback support** (`ConfigVersion`, `ConfigRollbackResult`)
  - Retained version history for safe rollback
  - Minimum version floor prevents security downgrades
  - Audit logging of all version transitions
- **A/B testing configuration support**
  - Deterministic variant assignment based on device ID
  - Sticky assignment across config updates (optional)

#### Diagnostics Scheduling
- **Scheduled diagnostics collection** (`DiagnosticsSchedulerWorker`)
  - Daily or weekly schedule with configurable time (BSI SYS.3.2.2.A8)
  - Power-efficient WorkManager integration
  - Prefers idle device and unmetered network
- **Remote diagnostics trigger** via managed config (`RemoteDiagnosticsTrigger`)
  - Rate limiting (maxRemoteTriggersPerDay) prevents abuse (BSI APP.4.4.A7)
  - Cooldown period between triggers
  - Deduplication of trigger requests
  - All triggers (accepted/rejected) are audit logged
- **Auto-upload option** for scheduled diagnostics (requires uploader configuration)

#### Extended Device Posture
- **Battery status** (`BatteryStatus`)
  - Level, charging state, health, power saver mode
  - Critical/low battery detection
  - No PII collected (GDPR compliant)
- **Storage status** (`StorageStatus`)
  - Internal/external storage metrics
  - Low storage and critical storage detection
  - Human-readable formatting helper
- **Connectivity status** (`ConnectivityStatus`)
  - Network type, validation, metered status
  - WiFi signal level, cellular type
  - VPN and airplane mode detection
  - No IP addresses, MAC addresses, or network identifiers (GDPR compliant)

#### Device Groups
- **Device group tagging** for fleet segmentation (`DeviceGroupProvider`)
  - Groups assignable via managed config or programmatic API
  - Merged view of managed + local assignments
  - ISO 27001 A.8 asset classification support
  - Group-based policy targeting in fleet management

### Changed

- `KioskOpsConfig` now includes `remoteConfigPolicy` and `diagnosticsSchedulePolicy`
- `DevicePosture` now includes `battery`, `storage`, `connectivity`, `deviceGroups` fields
- `KioskOpsSdk.SDK_VERSION` updated to "0.3.0"
- `applySchedulingFromConfig()` now schedules diagnostics collection

### Security

- Config version monotonicity prevents rollback attacks
- Remote trigger rate limiting prevents DoS attacks
- All policy-relevant operations are audit logged
- Extended posture collection follows GDPR privacy principles

---

## [0.2.0] - 2025-01-25

Security hardening release focused on certification readiness (SOC 2, FedRAMP preparation).

### Added

#### Transport Security
- **Certificate pinning** with configurable pin sets (`TransportSecurityPolicy`)
  - Multiple pins per hostname for rotation support
  - Wildcard hostname matching (e.g., `*.example.com`)
  - Audit events on pin validation failure
- **mTLS client certificate support** (`MtlsClientBuilder`, `ClientCertificateProvider`)
  - Hardware-backed client certificates via Android Keystore
  - Flexible provider interface for custom certificate sources
- **Certificate Transparency validation** (optional)
  - SCT validation for misissued certificate detection
  - Configurable per-deployment

#### Cryptography
- **Key rotation with versioned encryption** (`VersionedCryptoProvider`)
  - Multi-version key management for seamless rotation
  - Backward-compatible decryption of old data
  - Configurable rotation policy (`KeyRotationPolicy`)
- **Hardware-backed key attestation reporting** (`KeyAttestationReporter`)
  - Security level detection (SOFTWARE, TEE, STRONGBOX)
  - Attestation challenge-response for remote verification
  - Device posture now includes attestation status
- **Configurable key derivation parameters** (`KeyDerivationConfig`)
  - OWASP 2023 recommended defaults (310,000 iterations)
  - Configurable algorithm, iteration count, salt length
  - High-security preset available

#### Audit Trail
- **Persistent audit chain across app restarts** (Room-backed)
  - Audit events survive app restarts and updates
  - Chain generation tracking for integrity verification
  - Separate database from event queue for isolation
- **Signed audit entries with device attestation** (`KeystoreAttestationProvider`)
  - ECDSA P-256 signatures with hardware-backed keys
  - Attestation certificate chain for verification
  - Opt-in via `SecurityPolicy.signAuditEntries`
- **Audit trail integrity verification API**
  - `verifyAuditIntegrity()` - Check hash chain validity
  - `getAuditStatistics()` - Event counts and chain status
  - `exportSignedAuditRange()` - Export signed events for compliance

### Changed

- `SecurityPolicy` now includes `keyRotationPolicy`, `keyDerivationConfig`, `useRoomBackedAudit`, `signAuditEntries`
- `KioskOpsConfig` now includes `transportSecurityPolicy`
- `DevicePosture` now includes attestation status fields
- `HealthSnapshot` now includes key attestation information
- Certificate validation failures are treated as permanent transport failures

### Security

- Transport layer now validates server certificates against configured pins
- mTLS provides mutual authentication for high-security deployments
- Key attestation enables verification of hardware-backed key storage
- Signed audit entries provide non-repudiation for compliance audits

## [0.1.0] - 2025-01-23

Initial release of KioskOps SDK for Android Enterprise.

### Added

#### Security & Data Protection
- AES-256-GCM encryption at rest via Android Keystore
- Automatic PII filtering with configurable denylist
- Tamper-evident audit trail with SHA-256 hash chain
- Configurable payload size limits (default: 64 KB)

#### Event Queue
- Durable Room-based storage with encryption
- Queue pressure control (10K events / 50 MB default)
- Overflow strategies: `DROP_OLDEST`, `DROP_NEWEST`, `BLOCK`
- Configurable retention policies (7-30 days)

#### Fleet Operations
- Policy drift detection via config hash comparison
- Device posture snapshots (device owner, lock-task mode, security patch level)
- On-demand diagnostics export (ZIP bundle)
- Managed configuration support via Android Enterprise

#### Network Sync (Opt-in)
- Batch ingest with per-event acknowledgements
- Exponential backoff with jitter (10s base, 6h max)
- Optional HMAC request signing
- Poison event quarantine for non-retryable failures

#### Developer Experience
- Sample application with reference integration
- OpenAPI specification for server API contract
- Comprehensive documentation

### Requirements
- Android API 26+ (Android 8.0)
- Java 17+
- Kotlin 2.1+

[1.2.1]: https://github.com/sara-star-quant/KioskOps-SDK-Android-Enterprise/releases/tag/v1.2.1
[1.2.0]: https://github.com/sara-star-quant/KioskOps-SDK-Android-Enterprise/releases/tag/v1.2.0
[1.1.0]: https://github.com/sara-star-quant/KioskOps-SDK-Android-Enterprise/releases/tag/v1.1.0
[1.0.0]: https://github.com/sara-star-quant/KioskOps-SDK-Android-Enterprise/releases/tag/v1.0.0
[0.9.0]: https://github.com/sara-star-quant/KioskOps-SDK-Android-Enterprise/releases/tag/v0.9.0
[0.8.0]: https://github.com/sara-star-quant/KioskOps-SDK-Android-Enterprise/releases/tag/v0.8.0
[0.7.0]: https://github.com/sara-star-quant/KioskOps-SDK-Android-Enterprise/releases/tag/v0.7.0
[0.6.0]: https://github.com/sara-star-quant/KioskOps-SDK-Android-Enterprise/releases/tag/v0.6.0
[0.5.3]: https://github.com/sara-star-quant/KioskOps-SDK-Android-Enterprise/releases/tag/v0.5.3
[0.5.2]: https://github.com/sara-star-quant/KioskOps-SDK-Android-Enterprise/releases/tag/v0.5.2
[0.5.1]: https://github.com/sara-star-quant/KioskOps-SDK-Android-Enterprise/releases/tag/v0.5.1
[0.5.0]: https://github.com/sara-star-quant/KioskOps-SDK-Android-Enterprise/releases/tag/v0.5.0
[0.4.0]: https://github.com/sara-star-quant/KioskOps-SDK-Android-Enterprise/releases/tag/v0.4.0
[0.3.0]: https://github.com/sara-star-quant/KioskOps-SDK-Android-Enterprise/releases/tag/v0.3.0
[0.2.0]: https://github.com/sara-star-quant/KioskOps-SDK-Android-Enterprise/releases/tag/v0.2.0
[0.1.0]: https://github.com/sara-star-quant/KioskOps-SDK-Android-Enterprise/releases/tag/v0.1.0
