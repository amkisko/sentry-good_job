# Deprecation draft for official Good Job support

## Participants

- Andrei Makarov

## Decisions

- Point hosts at official `:good_job_cron`, `GOOD_JOB_IGNORE_DEFAULT`, and `GoodJobExtension` metadata under `contexts.active_job`.
- Keep legacy install/usage sections in README for hosts still on this gem as a bridge.
- Cut as product release 8.0.0 (`docs/changelogs/20261217154300_release-8-0-0.md`) even while Rubygems sentry-rails remains 7.3.0 without #3281/#3284; full migrate waits on that cut.

## Effects

- README opens with Deprecation and a numbered migrate path (Gemfile, patches, cron, context, slugs, dual-enable warning).
- CHANGELOG 8.0.0 lists deprecation and migration bullets.

## Next

- See `docs/changelogs/20261217154300_release-8-0-0.md`.

## Source

- Live work: `docs/issues/20261117191749_official-good-job-cron-overlap.md`
- Plan: `docs/plans/20261117192715_upstream-unique-good-job-features.md`
- Upstream: https://github.com/getsentry/sentry-ruby/pull/3200 , https://github.com/getsentry/sentry-ruby/pull/3281 , https://github.com/getsentry/sentry-ruby/pull/3284 , https://github.com/getsentry/sentry-ruby/pull/2750
