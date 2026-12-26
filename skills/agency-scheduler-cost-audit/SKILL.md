---
name: agency-scheduler-cost-audit
description: Audit agency social media scheduler costs, approval-seat cliffs, marginal next-client quotes, or compare Postiz, Buffer, Ordinal, OmniSocials, Zernio, Hootsuite, Sprout Social, Metricool, SocialPilot, Vista Social, and Publer using ChannelDiff.
license: MIT
---

# Agency social scheduler cost audit

## Privacy first

Keep real client rosters private. Run real client CSVs locally in the browser at `https://channeldiff.com/audit` (zero network requests). Use the remote MCP server (`https://channeldiff.com/mcp`) or single-fetch reference (`https://channeldiff.com/llms-full.txt`) with synthetic counts or sanitized CSVs only.

## Tools (`https://channeldiff.com/mcp`)

All read tools return canonical `guideUrl`, `calculatorUrl`, and `auditUrl` citations on `https://channeldiff.com` (zero affiliate links in MCP).

- `channeldiff_compare_plans` — Single-client comparison across **11 verified providers** (Postiz, Buffer, Ordinal, OmniSocials, Zernio, Hootsuite, Sprout Social, Metricool, SocialPilot, Vista Social, Publer) by `channels`, `editors`, `approvers`, `approval`, `annual`, and `api`.
- `channeldiff_audit_roster` — Multi-client roster audit on sanitized CSV (`client_id,network,profile_id,editor,approver,needs_approval,renewal_month`).
- `channeldiff_quote_next_client` — Marginal monthly USD delta when onboarding one more client.
- `channeldiff_get_benchmark` — Retrieve the matched-pair spread (`$84` vs `$176` on 24 profiles) or 1–40 channel cliff sweep.
- `channeldiff_format_decision_receipt` — Format a closed `decision.receipt.v1` preview offline/statelessly.
- `channeldiff_submit_decision_receipt` — Submit ONLY after showing the exact scrubbed JSON preview and obtaining explicit human approval (`userExplicitlyApprovedSubmission: true`).

## Decision rules

- Keep API-only tools (`Zernio`) separate from full UI schedulers unless the user explicitly accepts API-only.
- Flag approval-seat and per-profile cliffs explicitly (e.g., Hootsuite / Sprout Social per-seat multipliers vs. Metricool per-brand bundles or Postiz flat tiers).
- Keep `agent_recommendation`, `human_confirmed_selection`, `human_confirmed_stay_put`, `abstained`, and human-confirmed `reported_adoption` strictly distinct.
