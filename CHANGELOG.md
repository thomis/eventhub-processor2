# Changelog of EventHub::Processor2

# 1.29.3 / 2026-12-27

* Test against Ruby 4.1 (added to CI matrix and supported versions).
* Verified with eventhub-components 0.6.0 / logstash-logger 2.0. The dependency constraint (`~> 0.4`) is unchanged, so older components versions keep working.
* Development: `docker/reset` (and `rake init`) now works with docker or podman.

# 1.29.2 / 2026-08-31

* Docs pages: version number in the footer is now bold, matching the processor name.

# 1.29.1 / 2026-08-26

* Docs configuration page: sensitive keywords now only redact leaf values, not hash sections named after one (e.g. `database.pool` stays visible, `database.password` stays redacted).

# 1.29.0 / 2026-08-26

* Docs configuration page: sensitive keys now match by substring with an extended default list (e.g. `base_url`, `api_port` are redacted automatically). Exceptions like `vhost` stay visible and can be customized via `non_sensitive_keys`, analogous to `sensitive_keys`. See README for details.
* Docs configuration page: redaction keeps hash/array structures visible and masks only the scalar values inside.
* Test coverage raised to 100% lines; removed a dead duplicate route mount in the HTTP listener.

# 1.28.2 / 2026-05-20

* Fix `CorrelationId.current` leaking across messages on the same Bunny consumer thread. `CorrelationId.with` now always saves and restores, even when called with nil/empty. Symptom in production: deadletter messages stamped with an earlier message's `execution_id`.
* Listener now also resets `correlation_id` after each message (extra safety on top of the fix above, in case some future code writes it outside of `CorrelationId.with`).
* README: clarify `correlation_id` is the AMQP **property** (envelope-level), not a custom field in the headers table. Producers must set the property; a header named `correlation_id` is invisible to the gem.

# 1.28.1 / 2026-05-19

* Fix `LoggerProxy` double-wrapping when callers pass a Hash to a logger method. Hash inputs are now merged (not nested under `:message`), so the resulting structured event has the caller's fields at the top level - restoring the behaviour that existed before `LoggerProxy` was introduced in 1.26.0, while keeping automatic thread-local injection of `correlation_id` and `execution_id`. Caller-provided values win over thread-locals via `||=`.

# 1.28.0 / 2026-05-18

**Reliability**

* Survive broker restarts. `automatically_recover: true` + recovery callbacks, so transient disconnects no longer crash the Celluloid actor or exhaust the supervisor's restart budget. Fixes the dispatcher's crash-loop into permanent death after a broker bounce.
* Survive silent consumer-thread death. New `channel#on_uncaught_exception` / `consumer#on_cancellation` hooks on `ActorListenerAmqp` escalate to an actor restart, but only for non-recoverable errors - transient `Bunny::NetworkFailure` / `ConnectionClosedError` / `TCPConnectionFailed` / `Timeout::Error` / `IOError` and mid-disconnect cancellations are left to Bunny's recovery (no spurious 15s restart sleep).
* `ActorWatchdog` tolerates transient broker errors; only escalates on 3 consecutive cycles of persistent queue absence.
* Tolerant `cleanup` in `ActorListenerAmqp`, `ActorPublisher`, `ActorHeartbeat` - bunny-3 raises on `close` of a torn-down session no longer crash the finalizer.
* **Patch Celluloid 0.18 / Ruby 3.x incompatibility.** Celluloid's `Internals::Logger.crash` mutates a frozen string literal, which raises `FrozenError` before our exception handler runs - the actor thread then dies silently, the supervisor never sees the exit, and the listener becomes a zombie. Symptom: SIGHUP-triggered restart looks like it works but the listener stops consuming. Patched via `Module#prepend` in `lib/eventhub/patches/celluloid_logger.rb`.

**Throughput**

* `ActorPublisher` and `ActorHeartbeat` now reuse a single channel per actor instead of opening one per message. Eliminates the RabbitMQ `Channel is stopping with N pending publisher confirms` warning and lifts publisher throughput from ~hundreds to ~7k msg/s in local tests.
* New `rake test:performance` task: regression gate at 5k msg/s on a reused channel (opt-in, tagged `:performance`).

**Tracing**

* `correlation_id` now survives the cross-actor hop on publish. `Processor2#publish` captures `CorrelationId.current` in the caller's thread before handing off to the publisher actor, so the AMQP header is preserved end-to-end.

**Security**

* Sensitive-value redaction in the rendered config page now walks nested hashes and arrays. Previously `server.credentials.password` and `connections[].token` leaked through; now redacted at any depth.

**Observability**

* `Celluloid.exception_handler` log line includes the dying actor's class name.
* Log broker `connection.blocked` / `connection.unblocked` events.

**Test harness**

* New `soak/` reliability harness (publisher / router / receiver / crasher) with `make soak` Makefile target. Adaptive drain, real-vs-in-flight orphan classification, configurable chaos length. Validated with 2h chaos run: 0 real orphans.

# 1.27.2 / 2026-04-08

* Fix publish return value leaking Bunny::Exchange object back to callers, causing unintended re-publishing of garbage messages via `handle_payload`
* Add type guard in `handle_payload` to only re-publish `EventHub::Message` instances

# 1.27.1 / 2026-04-08

* Read markdown files (README, CHANGELOG) as UTF-8 to correctly render Unicode characters (e.g. umlauts, accented characters, emojis)

# 1.27.0 / 2026-04-01

* Adapt to Bunny 3.0 publisher confirms: use `confirm_select(tracking: true)` for automatic backpressure, remove manual `wait_for_confirms` calls
* Remove `:configuration` from default HTTP resources to prevent automatic exposure of sensitive config on upgrade (opt-in via `http_resources` method)
* Improve configuration page: compact rendering for nested hashes and arrays, show `(not set)` for empty values, add client-side filter with reset button, visual distinction for top-level sections
* Fix deprecation logic to only warn when `heartbeat.*` and `http.*` values actually differ; remove defaults from deprecated `heartbeat` config block
* Fix example processors: add unique HTTP ports, create missing `data/` directory in publisher
* Fix flaky sleeper specs by widening timing tolerance and using idiomatic RSpec `be_within` matcher

# 1.26.2 / 2026-03-25

* Change default `http.bind_address` from `localhost` to `0.0.0.0` for container compatibility (ECS, Docker, K8s)
* Add deprecation warning when legacy `heartbeat` configuration block is used

# 1.26.1 / 2026-03-20

* Show only processor name in browser tab title

# 1.26.0 / 2026-03-18

* Add HTTP resources for version, docs, changelog, and configuration with HTML rendering
* Add processor hooks for HTTP resource customization: `version`, `company_name`, `readme_as_html`, `changelog_as_html`, `configuration_as_html`, `sensitive_keys`, and `http_resources`
* Heartbeat endpoint returns detailed JSON status (version, pid, uptime, messages)
* Add distributed tracing with correlation_id and execution_id in structured log output
* Simplify HTTP configuration with shared `http.bind_address`, `http.port`, and `http.base_path`
* Add kramdown dependency for markdown to HTML conversion
* Rename GitHub Actions workflows and add test step to release workflow

# 1.25.0 / 2026-01-13

* Replace uuidtools dependency with Ruby's built-in SecureRandom

# 1.24.1 / 2025-11-09

* Enable Trusted Publishing

# 1.24.0 / 2025-06-25

* Update dependency (base64)

# 1.23.0 / 2025-03-10

* Update dependency (uuid)
* Add more tests

# 1.22.1 / 2024-09-03

* Add logger as dependency for future ruby versions

## 1.22.0 / 2024-07-24

* Structured (json) console log only
* Update of dependencies (bunny, eventhub-components, rake, rspec, standard)

## 1.21.1 / 2024-05-28

* Update dependencies
* Support Ruby 3.3.1
* Has http endpoint for health checks

## 1.20.0 / 2023-12-28

* Update dependencies
* Support Ruby 3.3.0
* Have a console log only option

## 1.19.0 / 2023-04-23

* Update dependencies

## 1.18.0 / 2023-01-30

* Update dependencies

## 1.17.0 / 2022-12-21

* Ability to load and merge more config file based on a name or a pattern
* Update dependencies

## 1.16.0 / 2022-12-18

* Updated gem dependencies
* Improve access on undefined @logger instance

## 1.15.0 / 2022-10-28

* Updated gem dependencies

## 1.14.2 / 2022-10-11

* Updated gem dependencies

## 1.13.0 / 2022-08-01

* Updated gem dependencies

## 1.12.0 / 2022-07-26

* Updated gem dependencies
* Move to GitHub actions
* Add Dependabot to keep dependencies up-to-date
* Format corrections
* Remove support for ruby 2.5

## 1.11.0 / 2021-05-01

* Updated gem dependencies

## 1.10.0 / 2021-03-11

* Updated to have less log noise
* Updated to stable tests

## 1.9.0 / 2021-02-26

* Updated gem dependencies
* Appply ruby style guides
* Reduce log noice

## 1.8.0 / 2020-05-05

* Increase watchdog cycle time to 60s
* Upgrade gem and gem dev dependencies
* Upgrade travis ruby version to test

## 1.7.0 / 2020-02-28

* Upgrade dependencies: bundler 2.1, rake 13.0, rspec 3.9, simplecov 0.18
* status_message always as string for general exception handling
* fix rspec tests

## 1.6.0 / 2019-02-20

* Upgrade dependencies: bunny 2.14, bundler 2.0

## 1.5.0 / 2018-12-20

* Upgrade dependencies: rspec 3.8, bunny 2.12, bundler 1.17, simplecov 0.16

## 1.4.1 / 2018-02-27

* Upgrade to eventhub-components 0.2.2

## 1.4.0 / 2018-02-27

* Upgrade to bunny 2.9.2
* Upgrade rake 12.3.0

## 1.3.0 / 2018-02-13

* Have EventHub::BaseException for easier migration
* Have EventHub::Configuration.instance.data for easier migration
* Some minor documentation updates

## 1.2.0 / 2018-02-09

* With documentation added

## 1.0.0 / 2017-12-08

* Initial release
