# Official sentry-rails Good Job support vs sentry-good_job

## Participants

- Andrei Makarov

## Decisions

- Official sentry-rails is the long-term path for Good Job: ActiveJob reporting/tracing, `:good_job_cron`, concurrency/throttle IGNORE, and labels/concurrency metadata.
- As of 2026-12-17, upstream `master` has feature parity with this gem's durable gaps. Do not keep publishing `sentry-good_job` for those gaps.
- Deprecate and retire this gem after the next published sentry-rails that includes #3281 and #3284 (post-7.3.0). Until that Rubygems cut, this gem remains a bridge for hosts already on it.
- Do not run this gem's `:good_job` patch together with official `:good_job_cron` without an explicit dual-run audit.
- Residual differences (context key name, queues gate, cron activation model, good_job 3.x) are not enough to keep a parallel gem.
- Custom `amkisko` forks of sentry-ruby are deleted (2026-12-17). Further SDK work goes only through getsentry/sentry-ruby; no maintained amkisko sentry-ruby remote.

## Effects

- Upstream `master` (fetched 2026-12-17; tip includes `958867fc`):
  - Cron: `:good_job_cron` (#3200), in published 7.3.0.
  - ActiveJob + GoodJob adapter tests/tracing (#3199), in 7.3.0.
  - IGNORE: `GOOD_JOB_IGNORE_DEFAULT` for concurrency/throttle exceeded (#3281, closes #3216). On master, not in 7.3.0.
  - Metadata: `GoodJobExtension` attaches `labels` / `concurrency_key` under `contexts.active_job` when `data_collection.queues` is on (#3284, closes #3217). On master, not in 7.3.0.
  - Slugs: monitor slug underscore format with mashed default (#2750, closes #3215). On master, not in 7.3.0.
- Published Rubygems still latest `sentry-ruby` / `sentry-rails` 7.3.0; this gem latest 7.2.0.
- `amkisko/sentry-ruby` (and related custom forks under amkisko) removed from hosting; local checkouts if any are no longer backed by an amkisko remote.
- This gem vs official after master parity (not reasons to keep the gem):
  - Context nest: this gem uses `contexts.good_job`; official uses `contexts.active_job` fields.
  - Official metadata gated by `config.data_collection.queues`; concurrency_key only when concurrency config is present.
  - Cron: this gem default-on boot-time `MonitorCheckIns` from `config.good_job.cron`; official opt-in event subscriber, good_job >= 4.0.
  - This gem also lists ActiveJob ser/deser errors in its IGNORE list (separate from Good Job concurrency).

## Next

- Deprecation draft ready on branch `patch/deprecation-draft-official-good-job` (README + CHANGELOG Unreleased + `docs/changelogs/20261217154116_deprecation-draft-official-good-job.md`). Do not cut until Rubygems has #3281 and #3284.
- When that sentry-rails version publishes: fill the version in README/CHANGELOG, bump gem VERSION, `make release`.
- After a short migration window: stop new features, mark repo read-only or archive, yank guidance to remove the gem.
- Optional: comment on #2594 that community gem is deprecated once the cut ships.

## Source

- Plan: `docs/plans/20261117192715_upstream-unique-good-job-features.md`
- Slug PR (merged): https://github.com/getsentry/sentry-ruby/pull/2750
- IGNORE PR (merged): https://github.com/getsentry/sentry-ruby/pull/3281
- Metadata PR (merged): https://github.com/getsentry/sentry-ruby/pull/3284
- Cron PR: https://github.com/getsentry/sentry-ruby/pull/3200
- Issues closed: https://github.com/getsentry/sentry-ruby/issues/3215 , https://github.com/getsentry/sentry-ruby/issues/3216 , https://github.com/getsentry/sentry-ruby/issues/3217
- Upstream files: `sentry-rails/lib/sentry/rails/good_job_cron.rb`, `sentry-rails/lib/sentry/rails/good_job_extension.rb`, `sentry-rails/lib/sentry/rails/configuration.rb` (`GOOD_JOB_IGNORE_DEFAULT`)
