<!-- markdownlint-disable MD024 -->
# Changelog

## [1.2.1]

### Added

- **Generated/code rmdir failure fixture** — the Magento CLI stub in `benchmark/run_benchmark_test.php` now accepts `FAIL_DI_COMPILE_RMDIR_TIMES`, so tests can simulate more than one consecutive `Warning!rmdir` failure. Adds the `di-compile-rmdir-retry-twice` fixture covering two consecutive rmdir failures.

### Changed

- **README run instructions** — `README.md` now states that the main benchmark is run after generating targets.
- **Changelog lint directive** — `CHANGELOG.md` starts with `<!-- markdownlint-disable MD024 -->`, allowing repeated release headings.

### Fixed

- **Concurrent `setup:di:compile` failures during generated/code cleanup** — a compile that fails with a `Warning!rmdir` from a concurrent Magento process is retried up to two more times (three attempts in total) with a two-second delay between attempts instead of failing after the first retry. `benchmark/run_benchmark.php` gains the `GENERATED_CODE_RMDIR_ATTEMPTS` and `GENERATED_CODE_RMDIR_RETRY_DELAY_MICROSECONDS` constants, and the persistent-failure test now expects six compile invocations (three per transition and recovery).

### Full Changelog

[https://github.com/EnergeticSQL/m2-energetic-benchmark/compare/1.2.0...1.2.1](https://github.com/EnergeticSQL/m2-energetic-benchmark/compare/1.2.0...1.2.1)

## [1.2.0]

### Added

- **Scheduler lifecycle management during benchmarks** — the benchmark now initializes the Energetic scheduler, acquires the `var/energetic/scheduler/cron.lock`, verifies the scheduler process (PID file, process lock, TCP listener) and performs controlled start/stop transitions so measured runs do not conflict with scheduler cron activity. Adds `initializeScheduler()`, `acquireSchedulerCronLock()`, `startScheduler()`, `stopScheduler()` and the related readiness helpers in `benchmark/run_benchmark.php`.
- **Scheduler-aware recovery** — the recovery marker now stores `scheduler_running`, so the scheduler is stopped before module-state restoration and started again afterwards when it was running before the benchmark. Covered by new fixtures in `benchmark/run_benchmark_test.php`.
- **Retry of module-state transitions** — `module:enable` / `module:disable` is verified with repeated `module:status` reads and retried once when the observed state does not match the requested one; the Magento CLI exit code and output are included in the failure message. Adds the `FLAKY_MODULE_TOGGLE_ONCE` and `PERSISTENT_MODULE_TOGGLE_NOOP` test fixtures.

### Changed

- **Package description** — `composer.json` description now explains the SQL-level preloader optimization instead of the short "Magento 2 Energetic Benchmark" label.

### Fixed

- **Flaky fixture scheduler PID read** — the fixture worker now writes `process.pid` atomically (temporary file + `rename`), and the harness treats a missing or incomplete PID file as "not ready yet" instead of throwing `Benchmark fixture scheduler PID is invalid.`.
- **Module state mismatch after concurrent Magento CLI activity** — the benchmark waits for Magento cron groups (`CRON_<group>` locks via `Magento\Framework\Lock\LockManagerInterface`) to be idle before toggling modules and retries the transition once before failing.

### Full Changelog

[https://github.com/EnergeticSQL/m2-energetic-benchmark/compare/1.1.0...1.2.0](https://github.com/EnergeticSQL/m2-energetic-benchmark/compare/1.1.0...1.2.0)
