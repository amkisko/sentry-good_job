---
name: engineering-audit
description: >-
  Audit application reliability after connectivity or lifecycle interruptions.
  Use when a flow stalls, loses work, or stays stale after airplane mode,
  reconnect, resume, or restart. Also use for engineering audits, systems
  reviews, hot-path and Big-O analysis, pipeline inspection, resource and
  budget, trace and identification, product-surface,
  privacy, performance, observability, security, contract, learned-systems,
  and lineage reviews. Also use after dependency dispositions when a hardening
  episode needs ranked candidates before pressure-benchmarking, or when asked
  to audit then fix iteratively. Audit passes stay read-only. Start
  remediation when the person explicitly requests fixes. Skip modes when
  they do not apply. Language- and framework-agnostic.
---

# Engineering audit

Use when asked for an engineering audit, systems review, hot-path analysis, Big-O review, pipeline-style inspection, resource and budget review, trace and identification review, a product-health pass, or ranked candidates after dependency dispositions in a hardening episode (before pressure-benchmarking).

Read `engineering-audit.md` in this skill directory for scope, stage checks, mode selection, finding format, and ranking. For a request about recovery from an interruption, also read `application-reliability.md` and follow the focused scope in the core.

Apply boundary and control, resource and budget, trace and identification, and optional modes as directed by the core. When security mode runs, also read every applicable companion named in `security.md`. Use the consumer's available tools.

When the system has a cache or rebuildable derived state, use `durable-cache` when that skill is available. This skill owns cross-stage evidence, findings, and ranking; `durable-cache` owns the cache contract and lifecycle. Continue with the cache stage checks here when `durable-cache` is unavailable.

## Quick reference

Pipeline:

```text
ingress -> app logic -> cache -> database -> queue -> worker -> external API -> egress
```

Rank findings by danger, certainty, impact, then fix cost. Record supported findings as each pass closes and continue until the scoped stages and modes are accounted for. Lead with replicated findings and report high-impact hypotheses as inference or `needs_validation`.

When fixes are requested, follow the remediation loop in `engineering-audit.md`: fail the executable check, fix, rerun it, then check affected paths and update the findings. In a hardening episode, write ranked candidates to the live-work note for `pressure-benchmarking`. Use `writing-prose` for prose findings and keep evidence of executable behavior in this audit.
