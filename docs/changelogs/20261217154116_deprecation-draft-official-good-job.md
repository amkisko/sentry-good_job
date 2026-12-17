# Deprecation draft for official Good Job support

## Participants

- Andrei Makarov

## Decisions

- Draft README Deprecation + Migrate sections and CHANGELOG Unreleased now; do not bump VERSION or run `make release` until a published `sentry-rails` includes #3281 and #3284.
- Point hosts at official `:good_job_cron`, `GOOD_JOB_IGNORE_DEFAULT`, and `GoodJobExtension` metadata under `contexts.active_job`.
- Keep legacy install/usage sections in README for hosts still on this gem as a bridge before that cut.

## Effects

- README opens with Deprecation and a numbered migrate path (Gemfile, patches, cron, context, slugs, dual-enable warning).
- CHANGELOG Unreleased lists deprecation and migration bullets; version heading left for the cut (replace Unreleased with `## X.Y.Z (YYYY-MM-DD)` and set `lib/sentry/good_job/version.rb` then).
- Placeholder for the required sentry-rails version stays explicit until RubyGems publishes post-7.3.0 with #3281/#3284.

## Next

- When sentry-rails ships the cut: fill the version number in README and CHANGELOG, bump gem version (likely 8.0.0 or 7.3.0 deprecation minor; choose at cut time), commit, `make release`.
- After migration window: archive or mark the repo read-only; stop feature work.
- Optional: comment on getsentry/sentry-ruby#2594 that the community gem is deprecated.

## Source

- Live work: `docs/issues/20261117191749_official-good-job-cron-overlap.md`
- Plan: `docs/plans/20261117192715_upstream-unique-good-job-features.md`
- Upstream: https://github.com/getsentry/sentry-ruby/pull/3200 , https://github.com/getsentry/sentry-ruby/pull/3281 , https://github.com/getsentry/sentry-ruby/pull/3284 , https://github.com/getsentry/sentry-ruby/pull/2750
