# Changelog

All notable changes to HelixRouter are documented here.

Format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).
Versions follow [Semantic Versioning](https://semver.org/).

---

## [1.4.2] - 2026-12-14

### Fixed
- **`cargo binstall helixrouter` downloads the prebuilt binary again.** The binstall metadata pointed at GitLab-style `/-/releases/...` URLs that do not exist on GitHub, so every binstall fell back to compiling from source. It now points at the GitHub release archives the release workflow publishes (`helixrouter-v<version>-<target>.tar.gz`, `.zip` on Windows; checked: both return 200 for v1.4.1 and the archive holds `helixrouter-v<version>-<target>/helixrouter`).
- The `helixrouter` binary links the library instead of re-declaring 35 of its modules (about 24,000 lines) with `mod`, which compiled them a second time and produced 192 dead-code warnings.
- `cargo clippy --all-targets -- -D warnings` passes, and CI now runs it. Library code no longer panics on a poisoned lock in `RateLimiter`, `RequestDeduplicator` (idempotency and fingerprint stores), `RequestValidator` and `RetryMiddleware`: it recovers the guard instead of calling `unwrap()`. `DeadlineScheduler` no longer uses `expect` after `peek`, and its overdue slack no longer wraps on huge durations. `needless_pass_by_value` is allowed in `Cargo.toml` because changing those public signatures would break callers.
- Removed the redundant `homepage` (same URL as `repository`) and the placeholder author e-mail from the package metadata.

## [1.4.1] - 2026-11-16

- Package metadata only: `repository` points at https://github.com/Mattbusel/HelixRouter-adaptive-async-compute-router- (the GitHub repository, where issues, releases and the dependents graph are), no code change from 1.4.0.

## [1.4.0] - 2026-11-14

### Added
- **`HelixRouter::route(job)`: a small, stable API for routing your own closures** (`helixrouter::HelixRouter`, module `helixrouter::helix`). `Job::cpu(cost, f)` runs inline, on its own task, or on a bounded CPU pool by cost; `Job::blocking_io(f)` runs in a separate bounded lane that never takes a CPU slot. Pool jobs wait asynchronously in a bounded queue when every slot is busy; a full queue or blocking lane sheds with `RouteError::Overloaded { lane }` instead of piling up. Panics are caught in every lane (`RouteError::Panicked { lane }`) and give their capacity back; a task the runtime cancels at shutdown before it runs is `RouteError::Cancelled { lane }`, not a panic. Dropping a waiting `route` future takes it out of the queue; dropping it after the job started lets the job finish, and its outcome is still counted, because `completed` and `panicked` are recorded where the work runs (the `RouteStats` docs spell out what is counted when). `Limits` is built with `with_*` methods; `RouteStats`, `RouteError`, `Lane` and `Load` are `#[non_exhaustive]`, and per-lane counts are read through `RouteStats::routed(lane)` and `total()` rather than a public array, so lanes, load kinds and settings can be added without breaking callers. Rustdoc examples on the module, `route`, and the crate root; new example `route` (`cargo run --example route`).
- **Loom-checked admission core.** All shared state behind `HelixRouter` (pool slots, wait queue, blocking lane, per-lane counters) is lock-free atomics in `src/route_core.rs`, which switches to loom's atomics under `--cfg helixrouter_loom`. The `loom/` package compiles that same file and model-checks it (`cd loom && RUSTFLAGS="--cfg helixrouter_loom" cargo test --release`, about 30 s): the pool never runs more than `pool_slots` jobs, the queue never holds more than `max_queued`, the blocking lane never exceeds `max_blocking`, releasing a slot happens-before the next job that takes it (two jobs write one non-atomic cell under a single slot and loom finds no race), a cancelled waiter frees its place, every admission is counted once, and every counter drains to zero. The two three-thread models use a preemption bound of 3 (`LOOM_MAX_PREEMPTIONS` overrides it); the others are exhaustive. Checked that the models catch real bugs: weakening the slot's `Acquire`/`Release` to `Relaxed` fails with a loom causality violation, and an off-by-one in the bound check fails five of six models. The cfg has a crate-specific name (`helixrouter_loom`, not plain `loom`) so it never switches Tokio or a downstream crate's own loom mode on; the harness is a separate package so loom never enters this crate's dependency graph.
- **Benchmark `mixed_cpu_io`** (`cargo bench --bench mixed_cpu_io`): 200 jobs (70% sub-microsecond CPU, 20% ~hundreds of microseconds CPU, 10% 1 ms blocking I/O) through `HelixRouter::route`, through plain `spawn_blocking` for every job, and through a `rayon::scope` with one thread per CPU. On a 24-thread Windows 11 desktop: HelixRouter 2.81 ms per batch (median), rayon 4.94 ms, `spawn_blocking` 6.00 ms. Tiny jobs skip the thread hop, and I/O sleeps do not occupy CPU workers. Run it on your own hardware before relying on the numbers.

## [1.3.0] - 2026-10-04

### Added
- **Route your own work: `Router::run(WorkHint, closure)`.** Until now the router could only execute its three built-in demo kernels, so a service could not route its own jobs through it. `run` applies the same strategy decision (inline, spawned task, bounded CPU pool, or shed under pressure) to any `FnOnce() -> T`, with `Rejected::{Overloaded, DeadlineExceeded, Panicked}` instead of `None`. Tested: 8 heavy jobs with `cpu_parallelism = 2` never ran more than 2 at once; a saturated pool sheds; a passed deadline never runs the work; a panic is reported, not propagated. New example `own_work`.
- `HealthCheckRunner::probe` / `run_all`: real TCP connects and HTTP status checks with timeouts and measured latency; `record_custom` for checks the application runs itself.

### Fixed (security)
- **Request signing replay protection actually blocks replays.** The docs promised replay protection but `verify` only checked the timestamp window, so a captured signed request could be resent any number of times for 5 minutes. Accepted `(key_id, nonce)` pairs are now remembered until they leave the window; replays fail. Nonces are recorded only after the signature checks out, and a full cache fails closed.
- **Expired keys no longer verify.** `verify` ignored `SigningKey::expires_at`, so rotated-out keys kept authenticating.
- SHA-256 and HMAC now come from the RustCrypto `sha2` and `hmac` crates instead of a hand-written implementation (RFC 4231 test vector added).

### Deprecated
- `HealthCheckRunner::run_check` / `run_all_once`: they never contacted the target and reported every HTTP and TCP check as healthy with made-up latencies. Use `probe` / `run_all`.

### Fixed
- `cargo binstall helixrouter` used GitHub-style URLs that redirect to a sign-in page on GitLab; it now downloads the GitLab release assets.
- `rust-version` is 1.85: the declared 1.81 no longer built with the locked dependencies (`getrandom` 0.4 needs edition 2024).

## [1.2.2] - 2026-09-30

- Links point at GitLab and the Vercel site.
- Linux x86_64 release builds from GitLab CI; downloads and links now point at GitLab.

## [Unreleased]

---

## [1.2.1] - 2026-09-25

### Added

- One-line installs: `install.sh` (Linux, macOS) and `install.ps1` (Windows) download the release, verify it against `SHA256SUMS.txt` and put `helixrouter` on your PATH. Also Homebrew (`mattbusel/tap`), Scoop (`mattbusel` bucket) and `cargo binstall` metadata.
- Dashboard: **Run 200 jobs** and **Overload** buttons, backed by a new `POST /api/simulate?jobs=N&rate=R` endpoint (feature `simulation`); a live/reconnecting status pill; empty and loading states; a light theme that follows the system setting; tables that scroll instead of overflowing on phones; a short explanation of the five strategies.
- `--help` has an Examples section. Unknown options and bad values now stop with a clear message instead of being ignored.
- CI runs the unit, integration and doc tests, not only `cargo check`.

### Changed

- The binary prints a short start-up box with the dashboard URL. The terminal log is quiet by default (startup and summary lines, no warning per shed job); `RUST_LOG` still overrides it. Colors are off when output is not a terminal or `NO_COLOR` is set.
- A port that is already in use now exits with a message saying how to pick another one, instead of keeping the process alive with no server.

### Fixed

- 22 failing and 2 hanging unit tests. Code bugs fixed along the way: the retry executor made one call more than `max_attempts`; sliding-window rate limiters expired requests made at time 0; the LZ77 compressor emitted a spurious trailing byte; percentile math in three modules now uses nearest-rank; the load tester generated no requests below 1000 requests per second; the circuit-breaker registry under-counted the half-open probe; the response cache did not count misses for unknown keys; the autoscaler did not record requests refused during cooldown; a bulkhead with `max_queue_size: 0` rejected every request even when idle; the request coalescer could lose a broadcast to a late joiner.

## [1.2.0] - 2026-09-25

### Added

- Prebuilt `helixrouter` binaries for Windows, macOS (Apple Silicon and Intel) and Linux attached to every GitHub Release, with `SHA256SUMS.txt`.
- `--help` and `--version` flags on the binary.

### Fixed

- Library tests compile again (`protocol_adapter` test compared a `Result` whose Ok type has no `PartialEq`).

### Notes

- 1.1.0 (the module rounds after 1.0.2) was never published to crates.io; 1.2.0 includes it.

---

## [1.0.2] — 2026-03-18

### Summary

Second production-readiness hardening pass. No breaking API changes.

### Added

- **`tests/coverage_gaps.rs`** — 39 new targeted tests covering gaps identified in the
  production-readiness audit:
  - *Router*: `choose_strategy` returns `Drop` at exactly `backpressure_busy_threshold`
    (both low-scaling and high-scaling variants), one-below-threshold routes normally,
    load-limit saturation test verifying `completed + dropped == submitted`.
  - *Autoscaler*: pressure at exactly the high-water mark (`ScaleUp`), exactly the
    low-water mark (`ScaleDown`), between marks (`Hold`), and hysteresis after a
    pressure drop (no immediate re-oscillation to `ScaleUp`).
  - *Config*: all individual invalid-value paths (`ema_alpha=0`, `cpu_parallelism=0`,
    `inline_threshold=0`, `spawn_threshold=0`, `batch_max_size=0`,
    `inline_threshold==spawn_threshold`, `cpu_queue_cap < cpu_parallelism`,
    `adaptive_step > 1.0`); missing required field deserialization failure; valid
    boundary values (`ema_alpha=1.0`, `adaptive_step=1.0`).
  - *Config hot-reload*: `patch_config` rejects invalid patches atomically (live config
    unchanged), accepts valid patches and returns merged config.
  - *Neural router*: all-zero job (zero cost, zero inputs) produces valid strategy and
    a feature vector fully within `[0, 1]`; saturated inputs (`u64::MAX`) remain finite;
    `pressure=0.0` maps to feature `0.0`, `pressure=1.0` maps to `1.0`; `record_outcome`
    with zero-cost job and zero budget never panics; `choose()` at exactly the
    `drop_pressure_threshold` returns a valid strategy.
  - *Strategies*: explicit assertions that all five variants (`Inline`, `Spawn`,
    `CpuPool`, `Batch`, `Drop`) are reachable from `choose_strategy` with documented
    input ranges; one test per variant.
  - *Web*: `neural_snapshot` serialises all EOT-required fields; zero-state
    `stats_snapshot` has sensible values; `patch_config` with invalid body leaves config
    unchanged; valid body updates only the specified field.

### Changed

- **`src/neural_router.rs`** — Added `#[allow(dead_code)]` with explanatory doc comment
  to `NeuralRouter::feature_vector`. The function is a stable public API used in tests
  and by external callers; internal call-sites use the private `feature_vector_normalized`
  variant. The suppression avoids a misleading compiler warning while preserving the
  public contract.

- **`src/metrics.rs`** — Added `#[allow(dead_code)]` with explanatory doc comments to
  `calc_percentile`, `calc_p95`, and `prometheus_text`. All three are stable public
  utilities; internal code uses `LatencyAgg` (rolling accumulator) and
  `prometheus_text_with_neural` (production handler). Suppressions keep the public API
  clean without removing useful helpers.

- **`src/autoscaler.rs`** — Removed spurious `mut` from a test variable (`let mut a`
  that was never mutated after construction) to silence a compiler warning.

---

## [1.0.1] — 2026-03-18

### Summary

Production-readiness hardening pass. No breaking API changes.

### Changed

- **CI** (`ci.yml`) — All test steps now pass `--all-features`. Added explicit
  `cargo build --release` step to the primary `test` job so release-profile
  compilation errors are caught in CI. Consolidated duplicate `audit` / `security`
  jobs into a single `audit` job. Coverage job now passes `--all-features` to
  `cargo tarpaulin`.

- **Error propagation in `router.rs`** — Replaced all `.unwrap_or_default()` calls
  on `JoinHandle::await` and `oneshot::Receiver::await` with explicit `match` arms
  that emit `tracing::error!` when a task panics or a channel is dropped unexpectedly.
  The recovery behaviour (return empty `Vec`) is unchanged; the difference is that
  these events are now logged rather than silently discarded.

- **Tracing instrumentation** — Added `#[tracing::instrument]` to `Router::submit`,
  `Router::autoscale_tick`, and `choose_strategy`. Added `warn!` to the `Drop`
  strategy arm in `Router::submit` so every dropped job appears in structured logs
  with `job_id`, `kind`, `cpu_busy`, and `pressure` fields. Fixed duplicate comment
  block on `Router::update_config_field` (removed stale `/// Hot-patch a single
  config field…` line that was shadowed by the authoritative doc comment below it).

- **`Cargo.toml`** — `[profile.release]` now sets `opt-level = 3`, `strip =
  "symbols"`, and `panic = "abort"`. Added `[profile.bench]` with `debug = true`
  so Criterion can attribute samples to source lines. Extended `[lints.clippy]`
  with `large_futures`, `redundant_closure_for_method_calls`, `needless_pass_by_value`,
  and `semicolon_if_nothing_returned` at `warn` level.

### Added

- **Doc comment** on `montecarlo_risk` (private function in `strategies.rs`) describing
  the xorshift64 PRNG, simulation count formula, and return semantics.

- **Doc comment** on `pressure_burst` (public function in `simulator.rs`) with full
  parameter documentation for `seed`, `warm_count`, and `burst_count`.

- **New test file** `tests/router_api_tests.rs` — covers public API paths that had no
  dedicated external tests:
  - `Router::routing_log` — empty on fresh router, populated after submit, capped at 50.
  - `Router::ema_latency` — empty on fresh router, populated after inline submit.
  - `Router::update_config_field` — all six recognized field names, unknown field returns false.
  - `Router::restore_neural_weights` — weights change after restore, submit succeeds after restore.
  - `Router::pressure` — zero on idle, increases with EOT signal.
  - `choose_strategy` external call — Inline, Drop, and Batch under backpressure.
  - `pressure_burst` — count, ID monotonicity, burst-phase heaviness.
  - `Simulator` edge cases — zero `total_jobs`.

- **README.md** fully rewritten — what adaptive async compute routing is (concept section),
  updated ASCII architecture diagram showing full data flow from `submit` through all five
  strategy arms plus background tasks and HTTP server, quickstart for both binary and library
  usage, configuration table with validation rules, hot-reload and HTTP PATCH examples,
  environment variables reference table, full HTTP endpoint table, benchmarks table, module
  map, contributing guide with step-by-step instructions for adding a new strategy.

---

## [1.0.0] — 2026-03-17

### Summary

First stable release of HelixRouter. All public APIs are considered stable under
Semantic Versioning from this point forward.

### Highlights

- **NeuralRouter** — Online-learning per-job-kind routing quality model.
  Epsilon-greedy exploration with gradient-ascent weight updates. Pre-seeded via
  `warm_start_from_heuristics` to eliminate cold-start lag. Exposes learned weight
  snapshot at `GET /api/neural` and Prometheus gauges
  (`helix_neural_sample_count`, `helix_neural_avg_reward`, `helix_neural_epsilon`).

- **PredictiveAutoscaler** — Rolling OLS linear-trend demand forecast over a
  configurable ring buffer. Emits `AutoscaleRecommendation` (direction, parallelism,
  queue-cap) with a human-readable reason string. Dynamic prediction horizon shortens
  under volatile load (high rate variance).

- **Config hot-reload** — `watch_config_with_callback` polls a JSON file and pushes
  validated updates into the router without a restart. Set `HELIX_CONFIG_PATH` to
  enable. Invalid configs are silently skipped; the live config is never partially
  updated.

- **Prometheus metrics** — Full Prometheus text-format export at `/metrics`:
  `helix_completed`, `helix_dropped`, `helix_routed{strategy}`,
  `helix_latency_{p50,p95,p99,ema,min,max}_ms{strategy}`, and neural learning gauges.

- **Adaptive threshold** — `maybe_adapt_threshold` raises `spawn_threshold` by
  `adaptive_step` when CpuPool P95 exceeds `cpu_p95_budget_ms ×
  adaptive_p95_threshold_factor`, shifting pressure away from the blocking pool
  automatically.

### Added

- `deny.toml` — `cargo-deny` policy: MIT/Apache-2.0/ISC/BSD-2-Clause/BSD-3-Clause/
  Unicode-DFS-2016 license allow-list; vulnerability policy `deny`; unmaintained
  crates policy `warn`.
- Windows CI job (`test-windows`) — runs `cargo build --all-targets` and
  `cargo test --all-targets` on `windows-latest` to catch cross-platform regressions.
- `/// ` doc comments on all previously undocumented public items: `default_*`
  serde helpers in `config.rs`, `RouterConfig::validate`, `ConfigReloader::new`,
  `watch_config`, `INDEX_HTML` in `web.rs`.
- Module-level `//!` doc comments on all integration test files.

### Changed

- Version bumped from `0.3.0` to `1.0.0`.
- All test files converted to `//!` module-level doc comments (from `///` or bare
  `//` comments) for consistency and correct rustdoc rendering.

### Changed (production-readiness pass -- 2026-03-17)
- Replaced all `println!` and `eprintln!` calls in `src/main.rs` with structured `tracing::info!` / `tracing::warn!` / `tracing::error!` calls.
- Added `///` doc comments to `RoutingDecision` and `PressureSnapshot` structs and all their fields in `types.rs`.
- CI workflow (`ci.yml`) rewritten to add `cargo fmt --check` as a fast first gate, split into `fmt`, `test`, `msrv`, `audit`, and `bench-smoke` jobs, added cargo cache to bench job, added `RUST_BACKTRACE=1`.
- README rewritten: project description, CI and license badges, ASCII architecture diagram showing routing components and async task flow, quickstart code example, API overview table, performance notes referencing bench results, contributing section, license section.
- CHANGELOG updated with this production-readiness pass entry.
- Added `///` doc comments to `RouterStats` struct and all fields (completed, dropped, routed, adaptive_spawn_threshold, pressure_score) in `router.rs`.
- Added `///` field-level doc comments to the internal `RoutingDecision` type in `router.rs` (job_id, strategy, compute_cost, cpu_busy, pressure).
- Added `///` doc comment to `web::serve()` with parameters, returns, and errors sections.
- Added `///` doc comment to `web::metrics_prom()` listing all emitted Prometheus metric families.
- Fixed incorrectly merged doc comment on `Router::autoscale_tick()` and `Router::shutdown()` in `router.rs`.
- Added `Router::autoscale_tick()` doc comment explaining the periodic observation/recommendation cycle.

### Added (production-readiness pass -- 2026-03-17)
- **Release workflow** (`.github/workflows/release.yml`) -- Triggers on `v*.*.*` version tags; verifies tag matches Cargo.toml version, runs full CI (fmt + clippy + test + docs), publishes to crates.io, and creates a GitHub Release with the relevant CHANGELOG section as release notes.

### Added (prior entries)
- **CONTRIBUTING.md** — Development setup, environment variables, test/bench commands, code style rules, step-by-step guide for adding a new routing strategy, and PR checklist.
- **docs/ARCHITECTURE.md** — ASCII request-flow diagram, per-module responsibility descriptions, and the full NeuralRouter learning-cycle data flow.
- Comprehensive `///` doc comments on all public functions, structs, enums, and fields across `router.rs`, `neural_router.rs`, `autoscaler.rs`, `config.rs`, `metrics.rs`, `strategies.rs`, `types.rs`, and `web.rs`.
- Module-level `//!` documentation on `config.rs` and `metrics.rs` with Responsibility / Guarantees / NOT Responsible For sections.
- Field-level docs on `RouterConfig` explaining each threshold, its units, validation constraint, and default value.
- Field-level docs on `LatencyAgg`, `LatencySummary`, `NeuralMetrics`, `MetricsStore`, and `PressureTracker`.
- `Router::new()` doc explaining the two background tasks started at construction time.
- `Router::submit()` doc with full `# Parameters`, `# Returns`, `# Errors`, and `# Panics` sections.
- `Router::set_config()` doc clarifying the no-validation contract vs `patch_config`.
- `Router::stats_snapshot()` doc explaining EOT pressure blending.
- `Router::latency_report()` doc clarifying which strategies appear.
- `Router::update_config_field()` doc flagging the no-validation escape-hatch contract.
- `choose_strategy()` doc with a complete decision-tree listing all five branches.
- `NeuralRouter::record_outcome()` doc explaining the online gradient-ascent algorithm with the reward table and weight-update formula.
- `pressure_score()` doc with weight breakdown and parameter descriptions.
- `prometheus_text_with_neural()` doc listing all emitted metric families.
- Bumped version to 0.3.0; `rust-version = "1.75"` declared in Cargo.toml.
- README rewritten: badges (CI, crates.io, docs.rs, license, MSRV), one-paragraph pitch, feature table, architecture ASCII diagram, full quickstart with library and binary usage, performance table with Criterion numbers, module map, test-coverage table, environment variables reference, contributing guide.
- CI pipeline split into parallel jobs: `fmt`, `test`, `msrv` (Rust 1.75), `audit`, `bench-smoke`. MSRV now gated in CI. `RUST_BACKTRACE=1` added globally.
- `///` doc comments on all public items in `types.rs` (enums, structs, and variants) and `simulator.rs` (config fields, struct, and methods).
- `CHANGELOG.md` — this file.
- Crate-level `///` documentation in `src/lib.rs` with module map and quickstart example.
- Crate-level `///` documentation in `src/lib.rs` with module map and quickstart example.
- `///` doc comments on all public `strategies` functions (`execute_job`, `hashmix`, `primecount`).
- CI: `cargo clippy`, `cargo doc --no-deps` (deny warnings), `cargo audit`, and benchmark regression smoke step.
- Cargo.toml metadata: `description`, `repository`, `license`, `keywords`, `categories`, `authors`.
- Tests: `test_hot_reload_while_jobs_in_flight_no_deadlock`, `test_hot_reload_invalid_config_rejected_and_live_config_unchanged` in `config_tests.rs`.
- Tests: cold-start behavior suite in `neural_router_tests.rs` — validates that a brand-new router returns valid strategies and reports `is_warmed_up() == false` before reaching `min_samples_before_learning`.
- Tests: drift detection suite in `neural_router_tests.rs` — verifies `avg_reward` falls after a quality reversal and weights adapt.
- Tests: max/min bound tests in `autoscaler_tests.rs` — `recommended_parallelism` and `recommended_queue_cap` always respect configured bounds.
- Tests: correctness direction tests in `autoscaler_tests.rs` — Scale-Up never decreases parallelism, Scale-Down never increases it, `recommend` returns `None` before `min_observations`.

---

## [0.2.0] — 2026-01-03

### Added
- **NeuralRouter** — Online-learning per-job-kind routing quality model.  Uses
  epsilon-greedy exploration and gradient-ascent weight updates.  Cold-start
  falls back to heuristic warm-start from `strategies.rs` cost thresholds.
- **PredictiveAutoscaler** — Rolling OLS-based demand forecast with configurable
  lookahead; emits `AutoscaleRecommendation` with direction, parallelism, and
  queue-cap advice.
- **Config hot-reload fully wired** — `watch_config_with_callback()` polls a
  JSON config file and calls `set_config()` on valid change.  Set
  `HELIX_CONFIG_PATH` to enable.
- **PATCH /api/config** — Sparse config update endpoint; missing fields retain
  current values.  Returns merged config or 422 on validation failure.
- **POST /api/telemetry** — Accepts EOT pressure signal for cross-repo
  feedback loop.
- **GET /api/neural** — Exposes NeuralRouter weight snapshot and learning stats.
- **Prometheus neural metrics** — `helix_neural_sample_count`,
  `helix_neural_avg_reward`, `helix_neural_epsilon` added to `/metrics`.
- **AdaptiveThreshold** — Raises `spawn_threshold` by `adaptive_step` when
  CpuPool P95 exceeds `cpu_p95_budget_ms × adaptive_p95_threshold_factor`.
- **SSE backpressure tests** — Lagged-subscriber and disconnect behavior tests.
- **Stress tests** — Concurrent submit, config reload, broadcast subscribe/
  unsubscribe, and patch_config concurrency tests.
- **355 tests** — Unit, integration, and Criterion benchmarks.

### Changed
- `cpu_p95_budget_ms` and `adaptive_p95_threshold_factor` added to `RouterConfig`.
- `LatencyAgg` circular buffer capped at 512 entries with single-pass
  percentile recompute.
- Pressure formula updated to `40% queue fill + 30% drop rate EMA +
  20% latency fraction + 10% queue EMA trend`.

---

## [0.1.0] — 2025-10-01

### Added
- Initial release: adaptive async compute router with Inline / Spawn /
  CpuPool / Batch / Drop strategies.
- Axum HTTP server with dark dashboard UI, `/api/stats`, `/health`, `/metrics`.
- SSE live routing-decision feed at `/api/stream/decisions`.
- EMA latency tracking, P50 / P95 / P99 percentiles per strategy.
- `RouterConfig` validation and JSON hot-reload via `watch_config`.
- Criterion benchmarks for `choose_strategy` and execution kernels.
- `Simulator` for seeded synthetic workload generation.
