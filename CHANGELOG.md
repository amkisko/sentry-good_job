# Changelog

## 8.0.0 (2026-12-17)

- Deprecate this gem in favor of official `sentry-rails` Good Job support
- Document migration: remove `sentry-good_job`, enable `config.enabled_patches << :good_job_cron`, drop `config.good_job.enable_cron_monitors` and `:good_job`
- Document context move from `contexts.good_job` to official `contexts.active_job` labels / concurrency key
- Document dual-enable risk with official `:good_job_cron` and cron slug differences
- Keep this gem as a bridge until a published `sentry-rails` includes getsentry/sentry-ruby#3281 and #3284 (post-7.3.0); cron only is already in 7.3.0 via `:good_job_cron`

## 7.2.0 (2026-11-19)

- Support `sentry-ruby` / `sentry-rails` 7.3 (gate removed `SentryReporter.sentry_context`, prepend Good Job context onto ActiveJob extension)
- Pin appraisal matrix to `~> 7.3.0`

## 7.1.0 (2026-11-06)

- Add `labels` and legacy `concurrency_key` to `good_job` error context when present
- Exclude Good Job concurrency and throttle exceeded errors from reporting by default
- Allow `good_job` 5.x (`>= 3.0`, `< 6.0`)

## 7.0.3 (2026-11-03)

- Remove unwired `ActiveJobExtensions.enhance_sentry_tags` (no sentry-rails tags hook)
- Keep `ContextHelpers.add_tags` as a manual helper for host apps
- Drop the futile `skippable_job_adapters` example that never asserted production behavior
- Simplify `_sentry_set_span_data` by removing an unreachable `super` branch after Concern include on `ActiveJob::Base`
- Add `sqlite3` to the root Gemfile so `spec/integration` runs under the default bundle
- Sync appraisal lockfiles after the path-gem version bump; run `appraisal install` in release

## 7.0.2 (2026-10-30)

- Fail closed when release confirmation input reaches EOF
- Require a matching `CHANGELOG.md` version heading before `gem push`

## 7.0.1 (2026-09-09)

- Warn when Good Job cron is empty while leaving setup available for a later reload
- Attach cron monitors when Rails finishes booting and reattach them when job classes reload
- Skip callable cron schedules with a warning instead of failing initialization
- Read string or symbol keys on cron job config
- Warn when Good Job cron is off, or when CLI options prevent confirming it during Rails boot
- Document that monitors are created or updated on the first check-in

## 7.0.0 (2026-09-07)

- BREAKING: Require sentry-ruby 7 (`>= 7.0`, `< 8.0`)
- Skip nested enqueue span when sentry-rails already records it
- Collect job arguments through `config.data_collection.queues`

## 6.2.1

- Relax dependencies to allow all current versions of sentry-ruby and good_job

## 6.2.0

- Initial Good Job integration for Sentry Ruby
- Error capture for ActiveJob workers using Good Job
- Job execution spans and cron monitor setup for scheduled jobs
- Context and trace propagation via sentry-rails
- Configurable error reporting through sentry-rails ActiveJob options
