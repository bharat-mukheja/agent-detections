# Repeated delete-user tool calls in a single agent session
**Rule:** `rules/repeated-delete-user-in-session.yml`
**Base rule:** `delete_user_tool_call`
**Detects:** three or more user-deletion tool invocations grouped by `unmapped.aos.session)id` within five minutes.

---

## What this rule does not detect

It does not detect prompt injection, and it oes not detect goal hijack.

A hijacked agent calling `delete_user` and an administractor calling `delete_user` emit an ientical record. There is no field in the event that distinguishes intent, and there is no field that could be added, because the agent itself does not know it has been redirected. The malicious action here is a valid API call with attacker-chosen parameters, which is the whole reason this surface has no signature.

What the rule matches is a *volume pattern in a session*, used as a proxy for hijack. Everything below is about how good that proxy is, and the honest answer is: unmeasured.

## What benign behavios produces the same shape

**Scheduled offboarding.** An HR-integration agent processing a termination batch will produce exactly this signature - one session, many deletions, tight window, and it will do so on a predictable weekly or monthly cadence. This is the dominant expected FP and the reason the rule cannot ship at ` critical`. This may be addressed by using a different strategy.

**Test and non-production sessions.** Integration tests exercising the delete path run bursts by design. If test traffic shares the event stream with production this rule fires on every CI run.

**Human-driven bulk cleanup through an agent interface.** An admin asking the agent to "remove these six contractors" is a legitimate multi-delete in one session, and is the case most likely to be argued about after the alert fires.

## Why this threshold, this window

`gte: 3` over `5m` is arbitrary. It was chosen because it is above one, so the correlation does work the base rule does not, and low enough that a small burst still trips it. No baseline data supported either number.

What would replace the guess: two weeks of production tool-call telemetry, then the distribution of deletions-per-session. The threshold should sit above the 99th-percentile of normal sessions, and the window should be derived, and the window should be derived from observed session duration rather than assumed. Until that exists, treat any alert from this rule as an unvalidated signal and expect to retune.

The five-minute window is the weaker of the two numbers. Agent sessions can run for hours, so a window shorter than typical session length means the rule is really asking "three deletions in a burst" rather than "three deletions in a session", which is a different question from the one the title claims.

## What gets past it

**Pacing.** Two deletions per window, indefinitely, never trips it. An attacker who controls the instruction text controls the rate.

**A single high-value deletion** Deleting one administrator account is the more likely objective and produces one event. The rule is structurally blind to the case that matters most.

**Any other destructive tool.** The selector enumerates three tool names. A tool called `purge_account` or a generic `execute_admin_action` with deletion in its arguments is not matched.

## Field risk

Every field this rule depends on - `unmapped.aos.tool_name`, `unmappe.aos.session_id` lives under the `unmappe` in the OWASP AOS mapping to OCSF API Activity 6003. `unmapped` is by efinition the bucket for what the schema does not govern.

Consequences:

- Two producers may name these fields differently, and nothing in the schema says either is wrong.
- The rule only compiles to a working query via a hand-written processing pipeline (`pipeline/agent-runtime-splunk.yml`). Any adopter must write their own, and there is no shared mapping to inherit.
- `tool_name` values are set by whoever authored the tool. The enumeration in the base rule is a local convention, not a taxonomy.

## Status

Not validated against real telemetry. Thresholds unbaselined. Ship as `experimental`.
