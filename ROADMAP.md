# Roadmap

This document outlines planned features and improvements for KioskOps SDK, organized by target release.

> **Note**: This roadmap reflects current planning and may change based on community feedback and enterprise customer needs.

---

## v0.2.0 - Security Hardening [RELEASED]

Focus: Strengthen security posture for high-compliance deployments.

### Transport Security
- [x] Certificate pinning with configurable pin sets
- [x] mTLS client certificate support
- [x] Certificate transparency log validation (optional)

### Cryptography
- [x] Key rotation support with versioned encryption
- [x] Hardware-backed key attestation reporting
- [x] Configurable key derivation parameters

### Audit Trail
- [x] Persistent audit chain across app restarts (Room-backed)
- [x] Signed audit entries with device attestation
- [x] Audit trail integrity verification API

---

## v0.3.0 - Fleet Operations [RELEASED]

Focus: Enhanced tooling for managing device fleets at scale.

### Remote Configuration
- [x] Push-based config refresh via managed config or FCM
- [x] Config versioning and rollback support
- [x] A/B testing configuration support

### Diagnostics
- [x] Batch diagnostics collection for fleet-wide analysis
- [x] Remote diagnostics trigger via managed config
- [x] Diagnostic report scheduling (daily/weekly summaries)

### Device Management
- [x] Enhanced device posture reporting (battery, storage, connectivity)
- [x] Geofence-aware policy switching (completed in v0.4.0)
- [x] Device group tagging for fleet segmentation

---

## v0.4.0 - Observability & Developer Experience [RELEASED]

Focus: Better debugging, monitoring, and integration options.

### Logging & Tracing
- [x] OpenTelemetry integration for distributed tracing
- [x] Structured logging with configurable sinks (Logcat, file, remote)
- [x] Correlation IDs across SDK operations

### Debugging
- [x] SDK debug overlay for development builds (completed in v0.5.0)
- [x] Event inspector (view queued events in debug builds)
- [x] Network request/response logging (debug only)

### Metrics
- [x] Prometheus-compatible metrics endpoint
- [x] Custom metrics API for host app instrumentation
- [x] Performance profiling hooks (completed in v0.5.0)

### Geofencing (from v0.3.0)
- [x] Geofence-aware policy switching
- [x] Policy profiles for location-based configuration
- [x] Privacy-preserving location handling (no coordinate storage)

---

## v0.5.0 - Data & Validation [RELEASED]

Focus: Stronger data quality and compliance tooling.

### Event Validation
- [x] JSON Schema-based event validation (Draft 2020-12 subset)
- [x] Schema registry integration (SchemaRegistry)
- [x] Validation failure callbacks and metrics (ValidationListener)

### PII Protection
- [x] Regex-based PII detection (RegexPiiDetector) with pluggable interface
- [x] ML-assisted PII detection stub (HardwareAcceleratedDetector, NNAPI API 27+)
- [x] Field-level encryption for sensitive attributes (FieldLevelEncryptor)
- [x] Data classification tagging (DataClassification)
- [x] PII redaction with configurable actions (REJECT/REDACT/FLAG)

### Anomaly Detection
- [x] Statistical anomaly detector (payload size, event rate, schema deviation, cardinality)
- [x] Pluggable AnomalyDetector interface

### Compliance APIs
- [x] GDPR data export API (`dataRights.exportUserData()`)
- [x] GDPR deletion API (`dataRights.deleteUserData()`)
- [x] Full device wipe (`dataRights.wipeAllSdkData()`)
- [x] Data retention policy enforcement with audit logging (RetentionEnforcer)
- [x] NIST compliance annotations (@NistControl)

### Debug & Development
- [x] SDK debug overlay (DebugOverlay)
- [x] Performance profiling hooks (PerformanceProfiler)
- [x] Config presets (fedRampDefaults, gdprDefaults)

---

## v0.6.0 API Freeze Readiness [RELEASED]

Focus: Harden the API surface, add quality tooling, and prepare for v1.0 API freeze.

### API Stability
- [x] Binary Compatibility Validator (BCV) with CI enforcement
- [x] Initial API dump baseline (`.api` files)
- [x] `@RestrictTo(LIBRARY)` on internal Room DAOs and WorkManager workers
- [x] Real ECDSA P-256 config signature verification (replaces placeholder)
- [x] Removed deprecated `SecurityPolicy.denylistJsonKeys` (replaced by `PiiPolicy`)
- [x] Removed deprecated `DataRightsManager.exportLocalFiles()`
- [x] Removed unused `crypto` parameter from `PersistentAuditTrail`
- [x] Double-init protection (`KioskOpsAlreadyInitializedException`)
- [x] SDK-specific exception types (`KioskOpsException`, `KioskOpsNotInitializedException`)
- [x] Disk-full handling in QueueRepository (distinct from duplicate idempotency)
- [x] Migration guide (`MIGRATION.md`) for v0.5.x to v0.6.0 breaking changes

### Quality Tooling
- [x] Dokka API documentation generation
- [x] Detekt static analysis with baseline
- [x] Kover code coverage reporting (replaced JaCoCo for accurate Kotlin coverage)
- [x] Tests for observability metrics (MetricRegistry, PrometheusExporter)
- [x] Tests for distributed tracing (KioskOpsTracer, span lifecycle)
- [x] Tests for debug profiler (PerformanceProfiler)
- [x] Tests for SDK init (double-init, exceptions, version)
- [x] Tests for config signature verification (ECDSA P-256)
- [x] Tests for enqueue error differentiation (duplicate idempotency, disk full)

### Maintenance
- [x] Consumer ProGuard rules refined from blanket keep to categorized rules
- [x] Dependency updates (core-ktx, work, datastore, junit5)

---

## v0.7.0 Pre-1.0 Hardening

Focus: Java interop, error handling, observability, API contract finalization, federal/gov compliance tooling, accessibility, and quality gates before the 1.0 freeze.

### Java Interop & Developer Experience
- [x] `@JvmStatic` on `KioskOpsSdk.init()`, `get()`, `getOrNull()` companion methods
- [x] `@JvmOverloads` on public functions with default parameters
- [x] Blocking wrapper methods for Java callers (`enqueueBlocking()`, `syncOnceBlocking()`)
- [x] `healthCheck()` API returning structured status (connectivity, queue depth, last sync timestamp, auth state)
- [x] Runtime debug log level toggle via ADB broadcast intent (for field technicians)
- [x] Error callback hooks for consumers (`KioskOpsSdk.setErrorListener()`)

### API Contract
- [x] Mark `HardwareAcceleratedDetector` as `@RequiresOptIn` experimental (stub until companion `kiosk-ops-sdk-ml` artifact ships)
- [x] Document `GeofenceManager` as extension point (stub `registerGeofences`/`unregisterGeofences` are intentional for subclassing)
- [x] Nullability and sealed hierarchy audit (no accidental `open` classes, no mutable collection returns)
- [x] Threading/dispatcher documentation per public `suspend` function (main-safe vs IO)
- [x] Document sync ordering limitation (batches may arrive out of order under retry)

### Build Infrastructure
- [x] Dokka V1 -> V2 migration (eliminates vulnerable jackson-core, netty, woodstox transitive dependencies from build classpath)
- [x] Gradle Daemon toolchain (auto-detect/download JDK, align CLI and IDE, single Daemon)
- [x] GitHub Packages page: description, installation instructions, README rendering, link to docs

### Supply Chain & Compliance
- [x] SBOM generation (CycloneDX) in CI for EO 14028 / FedRAMP supply chain requirements
- [x] Transitive dependency CVE audit and Dependabot/Renovate setup
- [x] FIPS 140 runtime check (detect BoringCrypto/FIPS mode on device) and documentation of which SDK crypto operations are FIPS-compliant

### Accessibility
- [x] DebugOverlay WCAG 2.1 AA pass (content descriptions, minimum 48dp touch targets, sufficient contrast ratios, screen reader compatibility)
- [x] Sample app accessibility review (demonstrate accessible patterns consumers can copy)

### Test Coverage (target: 65% line coverage)
- [x] Audit trail tests: AuditTrail record/verify round-trip, PersistentAuditTrail chain integrity, retention enforcement, GDPR user deletion
- [x] Queue DAO tests: QueueDao with in-memory Room DB (state transitions, backoff eligibility, retention purge, user queries)
- [x] RemoteConfigManager tests: version monotonicity, cooldown, A/B variant assignment, rollback
- [x] Transport security tests: MtlsClientBuilder, CertificateTransparencyValidator, OkHttpTransport error paths
- [x] Fleet tests: DevicePostureCollector with Robolectric shadows, DiagnosticsExporter zip validation
- [x] Room migration tests with `androidx.room:room-testing` MigrationTestHelper
- [x] ProGuard integration test (sample-app release build with minifyEnabled)

---

## v0.8.0 Compliance Presets, Documentation and Developer Experience

Focus: Compliance presets for government deployments, expanded sample app, comprehensive documentation, and developer experience polish.

### Configuration Presets
- [x] `cuiDefaults()` - NIST SP 800-171 preset for Controlled Unclassified Information (defense contractors)
- [x] `cjisDefaults()` - CJIS Security Policy preset for law enforcement kiosk deployments (session timeout, encryption requirements)
- [x] `asdEssentialEightDefaults()` - ASD Essential Eight preset for Australian government deployments

### Compliance Mapping Documents
- [x] NIST SP 800-171 control mapping (CUI protection families: AC, AU, IA, MP, SC, SI)
- [x] CJIS Security Policy mapping (sections 5.4-5.10: access control, auditing, encryption)
- [x] ASD Essential Eight mapping (application hardening, logging, patching)
- [x] BSI IT-Grundschutz mapping (APP.4.4, SYS.3.2.2 controls already referenced in code)
- [x] Australian Privacy Act / APPs mapping (data export/deletion alignment with Australian Privacy Principles)
- [x] Data flow documentation (what data leaves the device, encryption posture at rest and in transit)
- [ ] VPAT / Accessibility Conformance Report (Section 508 / EN 301 549)

### Developer Experience
- [x] Expanded sample app with real-world scenarios (batch enqueue, error handling, networking, data rights, geofence switching) (completed in v0.9.0)
- [ ] README overhaul (configuration matrix, troubleshooting, dependency impact, quick-start under 5 minutes)
- [ ] Published AAR size and method count in release notes

### Security & Data Protection
- [x] Database-at-rest encryption via SQLCipher (`SupportFactory` for Room) for federal/DoD deployments where device disk encryption alone is insufficient
- [x] Database corruption recovery with `DatabaseErrorHandler` callback and consumer notification via `KioskOpsErrorListener`

### Reactive APIs
- [x] `queueDepthFlow(): Flow<Long>` for reactive queue depth observation
- [x] `healthStatusFlow(): Flow<HealthCheckResult>` for health status streaming
- [x] Config update event flow from `RemoteConfigManager` (completed in v0.9.0)

### SDK Lifecycle
- [x] Cancel `javaInteropScope` on SDK teardown / process death
- [x] `ProcessLifecycleOwner` integration for auto-heartbeat on background (completed in v0.9.0)
- [x] Graceful cleanup on app death (flush queues, close databases)

### Test Coverage (target: 70% line coverage)
- [x] Crypto module: VersionedCryptoProvider key rotation, versioned blob format, multi-version decrypt, cleanup policy
- [x] GeofenceManager state machine (permission checks, transitions, profile switching)
- [x] KioskOpsSdk orchestrator integration tests (enqueue pipeline end-to-end, sync, heartbeat)
- [x] Instrumented test suite for crypto (AndroidKeyStore), Room (on-device SQLite), and WorkManager (real scheduler) (completed in v0.9.0)

### CI & Size Budget
- [x] AAR size and method count regression gate in CI (completed in v0.9.0)
- [ ] Dex method count tracking per release

### Documentation Accessibility
- [ ] Dokka HTML output WCAG compliance review (alt text, heading structure, keyboard navigation)
- [ ] Compliance mapping documents in accessible format

---

## v0.9.0 Lifecycle, Config Flow, Global PII, Baseline Seeding, Maven Central [RELEASED]

Focus: Lifecycle-aware telemetry, reactive config updates, global PII coverage, anomaly baseline seeding, instrumented tests, and Maven Central distribution.

### Lifecycle & Config
- [x] `ProcessLifecycleOwner` integration: auto-heartbeat on app background via `SdkLifecycleObserver`
- [x] `configUpdateFlow()` emitting `Applied`, `Rejected`, `RolledBack` config change events

### PII & Anomaly Detection
- [x] Country-specific PII patterns: AU TFN, UK NIN, CA SIN, DE Steuer-ID, JP My Number, IN Aadhaar, BR CPF, ZA ID
- [x] Safe pattern exclusions (UUIDs, timestamps, version strings) to reduce false positives
- [x] Anomaly baseline seeding: learning mode with `baselineEventCount`, `seedBaseline()` API, `BaselineStats`

### Sample App
- [x] `BatchEnqueueActivity` (queue overflow demo)
- [x] `DataRightsActivity` (GDPR Art. 17/20 walkthrough)

### Build & CI
- [x] `minSdk` raised from 26 to 31 (Android 12)
- [x] AAR size CI gate (1.5 MB limit)
- [x] Detekt SARIF upload to GitHub Security tab
- [x] Build attestation summary (test count, coverage, AAR SHA-256, SBOM hash, toolchain versions)

### Distribution
- [x] Maven Central publication with GPG signing
- [x] Sources JAR and Javadoc JAR published alongside the AAR

### Test Coverage (target: 70% line coverage)
- [x] 1003 tests, 76.5% line coverage; Kover threshold at 70%
- [x] Instrumented test suite (`androidTest`): crypto on real AndroidKeyStore, Room on device SQLite, WorkManager on real scheduler
- [x] CI emulator step for instrumented tests (main branch only)

---

## v1.0.0 Stable Release and Platform Expansion [RELEASED]

Focus: Production stability, distribution, LTS commitment, and cross-platform support.

### Stability
- [x] API freeze and semantic versioning commitment
- [ ] Long-term support (LTS) branch (deferred to v1.2.0)
- [x] Migration guides for all breaking changes

### Distribution
- [x] Maven Central publication with PGP-signed artifacts (completed in v0.9.0)
- [ ] BOM artifact (`com.sarastarquant.kioskops:kioskops-bom`) for coordinated version management (deferred to v1.2.0)
- [ ] Gradle Version Catalog snippet for consumers (deferred to v1.2.0)
- [x] Source JAR and Javadoc JAR published alongside the AAR (completed in v0.9.0)

---

## v1.1.0 Security Hardening [RELEASED]

Focus: Fix audit-surfaced defects from the 1.0.0 release, raise the Android
baseline to the current minimum security posture, and close silent-failure
paths in cryptographic and transport code.

### Critical crypto and transport fixes
- [x] `DatabaseEncryptionProvider` now wraps a random 256-bit SQLCipher passphrase
  with the Keystore AES-GCM key; removed the broken `key.encoded ?: key.toString()`
  fallback that produced a non-random passphrase on hardware-backed devices
- [x] `FieldLevelEncryptor` throws `FieldEncryptionException` on failure instead
  of silently falling back to plaintext; event pipeline rejects events with
  `EnqueueResult.Rejected.FieldEncryptionFailed`
- [x] `MtlsClientBuilder` throws `MtlsConfigurationException` on failure instead
  of silently downgrading to unauthenticated TLS
- [x] `CertificateTransparencyValidator.isFromKnownCa` issuer-string bypass removed;
  validation now requires embedded SCTs regardless of issuer DN

### High-severity fixes
- [x] `DataRightsManager.wipeAllSdkData` enumerates all `kioskops*` SharedPreferences
  files and all `kioskops*` Android Keystore aliases
- [x] `KeystoreAttestationProvider` generates 32-byte `SecureRandom` attestation
  challenges (was: predictable device-model + timestamp)
- [x] `VersionedCryptoProvider.deleteKeyVersion` logs Keystore deletion failures
  and retains metadata so a future cleanup retries
- [x] `KioskOpsConfig.toString()` redacts `adminExitPin`

### Platform baseline
- [x] `minSdk` raised from 31 to 33 (Android 13). Drops Android 12 / 12L support
- [x] Simplified `Build.VERSION.SDK_INT >= S` / `>= N` / `>= 27` branches in
  crypto, attestation, and connectivity modules

### Dependency hygiene
- [x] Dependabot PR triage for GitHub Actions bumps (safe minor/patch)
- [x] Open Dependabot alerts (bouncycastle 1.79, plexus-utils) reviewed; all
  occur only in buildscript classpath (AGP, cyclonedx plugin) and do not
  ship in the published AAR; tracked for AGP 9.x evaluation in v1.2.0

### OpenSSF Scorecard follow-ups
- [x] Binary-Artifacts: documented gradle-wrapper.jar as required-binary
  (gradle-wrapper-validation workflow already present)
- [x] Fuzzing: Jazzer integration already exists; tracked to enable the
  `fuzzTest` task in a scheduled workflow so Scorecard sees it
- [x] Branch-Protection / Code-Review: documented as single-maintainer
  constraint; tracked for CII Best Practices badge application in v1.2.0

---

## v1.2.0 Reliability and Security Hardening [RELEASED]

Focus: close the v1.0 audit follow-ups, finish reliability, make the SDK
diagnosable. Re-scoped from the original "Distribution and Platform
Expansion" plan after substantial reliability work accumulated on `main`;
distribution/platform items moved to v1.3 / v1.4.

### Reliability
- [x] `DatabaseCorruptionHandler` wired into the Room open-helper factory
  for both queue and audit databases; host sees `StorageError` and audit
  trail records `database_corruption_detected` before Room recreates the
  DB (PR #92)
- [x] Reset `SENDING` rows stranded across a process crash on `init()`
  with a 5-minute age gate (PR #92)
- [x] Stop bumping per-event `attempts` on batch-level transient and
  permanent failures so a long outage does not quarantine the backlog
  (PR #92)
- [x] Configurable OkHttp connect/read/write/call timeouts on `SyncPolicy`
  so a slow server cannot stall the sync worker indefinitely (PR #93)
- [x] `shutdown()` teardown record/emit run under `NonCancellable`
  before the scope is cancelled (PR #93)
- [x] WorkManager `ExistingPeriodicWorkPolicy.KEEP` for heartbeat + sync
  periodic work (PR #93)
- [x] `configUpdateFlow` backed by `BufferOverflow.DROP_OLDEST` (PR #93)
- [x] Room-reactive `queueDepthFlow` and `healthStatusFlow` (PR #100)
- [x] Cap `lastError` at 256 chars and diagnostics export ZIP at
  `maxExportBytes` (default 50 MiB) with `truncation.txt` marker
  (PR #99)
- [x] Warn on swallowed `KioskOpsErrorListener` exceptions (PR #102)

### Audit follow-ups from the v1.0 review
- [x] `SecureKeyDerivation.deriveDeterministic` migrated to HKDF-SHA256
  (RFC 5869); PBKDF2-over-ISO-8859-1 bridge removed (PR #95)
- [x] `FileSink` size counter guarded by a dedicated monitor (PR #95)
- [x] Certificate pinning moved to OkHttp's native `CertificatePinner`
  enforced inside the TLS handshake; hook preserved via
  `EventListener` (PR #97)
- [x] High-security presets (`fedRampDefaults`, `cuiDefaults`,
  `cjisDefaults`, `asdEssentialEightDefaults`) log ERROR on HTTPS
  `baseUrl` without pins or CT (PR #98)
- [x] `RemoteConfigPolicy.pilotDefaults` marked
  `@RequiresOptIn(WARNING)` via nested `@PilotConfig` annotation
  (PR #98)
- [x] `InstallSecret` wrapped with Keystore AES-GCM and zeroed after
  use (PR #96)

### Documentation
- [x] `docs/TROUBLESHOOTING.md` operator runbook (PR #101)
- [x] `docs/SECURE_DESIGN.md`, `docs/HARDENING.md`,
  `docs/VULNERABILITY_RESPONSE.md` for CII Passing application
  (PR #104)
- [x] API reference (Dokka) published to GitHub Pages (PR #103)
- [x] `INTEGRATION.md` installation section corrected (PR #92)

### Security and assurance
- [x] OpenSSF CII Best Practices badge application (Passing tier) --
  documented scaffolding in this release; actual application filed
  post-tag
- [x] Scheduled weekly fuzzing workflow on `main` (already present in
  `.github/workflows/fuzz.yml`)

---

## v1.3.0 Distribution [RELEASED]

Focus: fleet-friendly packaging and the cleanups the code surface has
earned after 1.2.

### Distribution
- [x] BOM artifact (`com.sarastarquant.kioskops:kioskops-bom`) for
  coordinated version management (removed post-1.3.0; it constrained a single
  artifact, so it carried no version-alignment value; see CHANGELOG)
- [x] Gradle Version Catalog snippet for consumers (`docs/INTEGRATION.md`)
- [x] LTS branch policy (`release/v1.2.x`, `release/v1.1.x`) with a
  label-triggered backport workflow

### Platform
- [x] AGP 9.x evaluation (AGP 9.2.1 shipped in v1.2.2; closes the
  build-classpath CVE exposure root cause)

### Security and quality
- [x] Publish Kover coverage reports per release tag (CII Silver
  `test_coverage_documented`)
- [x] Fix the intermittently flaky `KioskOpsSdkIntegrationTest` heartbeat
  test via proper Robolectric lifecycle-observer isolation
- [x] Preset builder de-duplication (shared private factory; `gdprDefaults`
  keeps its distinct permissive shape)
- [x] `KioskOpsConfig.toString()` multi-line redacted pretty-print
- [x] Detekt baseline-rot CI guard
- [x] Migrate `release.yml` cosign signing to the Sigstore `--bundle` form
  (cosign 3.x)

### Documentation
- [x] `FEATURES.md` capability matrix (already structured by version)
- [x] Legal disclaimer consolidated to `docs/LEGAL.md`

The `cfg()` snapshot item was dropped after inspection: the public entry
points either do not read config or already snapshot once, so there was no
torn-read to fix.

---

## v1.5.0 Reliability and API Guard [RELEASED]

Focus: enforce the public API, and close the delivery and retention loops.

### Internal
- [x] Public API guard: `checkApi` diffs the release API against `api/kiosk-ops-sdk.api`
  (Kotlin `abi-tools`; BCV and the Kotlin ABI plugin dump nothing under AGP 9)
- [x] Retention on a dedicated periodic worker (`enforceRetention()`)
- [x] Java `*Blocking` wrappers share one future helper

### Observability
- [x] Per-event delivery confirmation callbacks (`setDeliveryListener()`)

---

## v1.6.0 Audit Integrity and Sync Safety [RELEASED]

Focus: an audit trail a server can anchor, and a sync flush that keeps events
retryable through failures. Ships ahead of the cross-platform work because
both are prerequisites for it: the chain core and the flush logic are what
the common module carries.

### Audit
- [x] Sequence-ordered audit chain, length-prefixed hash format, golden vectors
- [x] Paged verification; retention records where it pruned
- [x] Signed checkpoints linked to the last acknowledged pin
  (`SecurityPolicy.signedAuditCheckpoints`, on in the regulated presets)
- [x] Server rules and limits documented (`docs/SECURE_DESIGN.md`)

### Sync
- [x] Pure decision core for per-event outcomes
- [x] Batches return to the queue after cancellation, checkpoint failure, or a
  transport exception; undecodable events are quarantined on their own
- [x] Flushes serialized

---

## v1.6.1 Audit Continuity [RELEASED]

Focus: an operator can erase a user, lose a device key, or reset a device and
still hand an auditor a chain that verifies. Correctness only; no new feature
surface.

- [x] A data-rights erasure keeps the chain verifiable: the erase is recorded as
  a chain event, so a GDPR request no longer turns the next audit export into a
  reported break
- [x] Key loss is visible, not silent: when the signing key is reset or
  invalidated, the chain starts a new generation with a recorded discontinuity
  an auditor can read
- [x] Retry timing matches what operators are told: one documented backoff
  ceiling, covered by a test (the code stops doubling at about 2.8 hours; older
  notes say 6)

---

## v1.7.0 Cross-platform foundation

Focus: second runtime, first platform; plus the verification, security, and
documentation items carried over from v1.3.

Order of work: the portable core lands before the iOS target, so Android
behavior and its public API are settled before a second runtime depends on them.

Status: the 1.7.0 tag shipped the audit chain core as `kioskops-verify` (JVM, Android, iOS) with golden vectors on every target. The unchecked items below are not in that tag and continue in 1.7.x.

### Platform
- [ ] Kotlin Multiplatform common module carved out of core (audit chain core shipped as `kioskops-verify` in 1.7.0; validation, PII, anomaly, sync and policy still to move)
- [ ] iOS target (Darwin) with Swift-friendly interop, shipped as a preview;
  XCFramework via Swift Package Manager
- [ ] React Native bridge and Flutter plugin move to v2.x (iOS first)

### Device trust (positioning: complement a RASP vendor, do not replace one)
- [ ] Device attestation providers: Play Integrity (Android), App Attest
  (iOS); the server verifies, the SDK only transports the token
- [ ] Hardware-bound device identity: Keystore/StrongBox or Secure Enclave
  key with attestation chain sent at enrollment
- [ ] OWASP MASVS/MASTG mapping doc (L1, L2, R) with gaps stated plainly
- [ ] Advisory runtime signals (root/jailbreak, debugger, hooking,
  emulator) emitted as audit events; the host decides. Documented as
  heuristics; never a blocking control.
- [ ] R8/ProGuard consumer-rules guidance so host obfuscation composes
  with the SDK

### Verification (carried from v1.6.0)
- [ ] One chain on every platform: the same golden vectors pass on each target
  before it ships, so an event written on one runtime verifies on another
- [ ] Server teams can prove their checkpoint handling: published conformance
  vectors for the pin rules (monotonic head, link to the pin, prune past the
  pin, lost acknowledgement)
- [ ] The checkpoint protocol is checked as a model with its limits stated; the
  model covers the protocol, not the implementation
- [ ] The file-based audit trail joins the same length-prefixed hash format,
  versioned so existing lines keep verifying
- [ ] Signature verification becomes usable: a documented way for a server to
  obtain the audit signing key and its attestation chain at enrollment

### Internal refactors
- [ ] `KioskOpsSdk` namespace split (`fleet.*`, `audit.*`, `health.*`
  accessors with flat-method deprecated forwards)

### Security (carried from v1.3)
- [ ] Full SCT signature verification per RFC 6962. The current
  SCT-presence check remains until then. Three candidate paths:
  1. Self-implement RFC 6962 SCT parsing + signature verification
     (ECDSA P-256 / RSA PKCS#1 v1.5) against a bundled IANA log list.
  2. Re-vet `com.appmattus:certificatetransparency` once it publishes
     signed releases and earns a Scorecard >=6.0; pin by hash.
  3. Evaluate Conscrypt (BoringSSL-backed) native CT verification on
     Android 10+.

### Release verification infrastructure (carried from v1.3)
- [ ] Backward-compatibility fixture: pinned sample-app at the previous
  minor, buildable against the current AAR.
- [ ] Mock-server harness (MockWebServer wrapper with certificate rotation
  and body-delay).
- [ ] Performance benchmarks via androidx.benchmark for `heartbeat`,
  `enqueue`, and the sync batch-send hot path.
- [ ] Extend `scripts/pre-release-verify.sh` with Robolectric IP3
  (database corruption) and IP4 (process-kill mid-sync) drills.

### Documentation and compliance (carried from v1.3)
- [ ] `ARCHITECTURE.md` subsystem diagram refresh with enqueue pipeline +
  fleet/observability/compliance blocks
- [ ] Pre-filled SIG (Standardized Information Gathering) questionnaire
  template

---

## Future Considerations

Features under consideration for post-1.0 releases:

### Enterprise Features
- [ ] Multi-tenant event partitioning
- [ ] End-to-end encryption with customer-managed keys (BYOK)
- [ ] Offline-first sync conflict resolution strategies
- [ ] Webhook delivery for real-time event streaming
- [ ] Optional lightweight mode without Room (SQLite-only queue for resource-constrained devices)
- [ ] Module split: `kioskops-core`, `kioskops-compliance`, `kioskops-analytics`
- [ ] React Native bridge and Flutter plugin (v2.x; evaluate demand)

### Observability & Debugging
- [ ] Persistent crash-safe log export (survives process death)
- [ ] SDK health dashboard metrics (events dropped, queue depth, upload failures)
- [ ] Event delivery confirmation callbacks (not fire-and-forget)

### Buyer trust artifacts
- [ ] Reference architecture doc: SDK, MDM, and ingest backend, with the
  trust boundary drawn for each
- [ ] Threat model refresh covering the iOS target and attestation flow
- [ ] OpenVEX statements published with each release alongside the SBOM
- [ ] Evaluate reproducible builds for the AAR
- [ ] One named reference deployment or case study (outside the repo;
  tracked here so it stays visible)

### Explicitly out of scope
- Native (C/C++) code obfuscation, packing, or app shielding: a separate
  product class, a size and portability cost, and weaker than a dedicated
  vendor. Integrate with one instead.
- FIDO or transaction-signing identity.

### Regional & Compliance
- [ ] Per-region endpoint routing helpers (EU/US/AU/APAC)
- [ ] SOC 2 Type II audit trail enhancements
- [ ] FedRAMP-compatible deployment patterns
- [ ] HIPAA BAA-ready configuration presets
- [ ] DPA (Data Processing Agreement) template for GDPR
- [ ] Third-party penetration test. Not currently scheduled; pending
  engagement funding. Tracked here rather than on a release milestone
  so the plan stays honest about what we can actually commit to.

### Integrations
- [ ] Firebase Analytics bridge
- [ ] Datadog/New Relic APM integration
- [ ] Splunk/Elastic log shipping
- [ ] MDM vendor integrations (Intune, Workspace ONE, Knox Manage)

---

## Contributing

Have a feature request or want to contribute?

- Open an issue on [GitHub](https://github.com/sara-star-quant/KioskOps-SDK-Android-Enterprise/issues)
- See [CONTRIBUTING.md](CONTRIBUTING.md) for development guidelines
- Enterprise customers: contact support for prioritization discussions
