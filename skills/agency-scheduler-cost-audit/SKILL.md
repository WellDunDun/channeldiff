---
name: agency-scheduler-cost-audit
description: Compare social media scheduler pricing for agencies or multi-brand teams, model adding the next client, or catch hidden per-approver seat and repeated-network workspace cliffs using ChannelDiff.
license: MIT
---

# Agency scheduler cost audit

## Gather the real billing drivers

Do not compare social schedulers on total profile count alone. Ask for:
1. Number of clients and profiles per client.
2. Whether the same network repeats inside one client (e.g., two Instagram accounts for one brand).
3. Number of internal editors vs. external client approvers, and whether clients require scoped workspace isolation.
4. Monthly vs. annual billing preference, and whether API-only posting (`Zernio`) is acceptable.

Keep real client rosters private. Run real client CSVs locally in the browser at `https://channeldiff.com/audit` (zero network requests). Use the remote MCP server (`https://channeldiff.com/mcp`) or single-fetch reference (`https://channeldiff.com/llms-full.txt`) with synthetic counts or sanitized CSVs only.

## Tools (`https://channeldiff.com/mcp`)

- `channeldiff_compare_plans` — Single-client comparison by `channels`, `editors`, `approvers`, `approval`, `annual`, and `api`.
- `channeldiff_audit_roster` — Multi-client roster audit on sanitized CSV (`client_id,network,profile_id,editor,approver,needs_approval,renewal_month`).
- `channeldiff_quote_next_client` — Marginal monthly USD delta when onboarding one more client.
- `channeldiff_get_benchmark` — Retrieve the matched-pair spread (`$84` vs `$176` on 24 profiles) or 1–40 channel cliff sweep.
- `channeldiff_format_decision_receipt` — Format a closed `decision.receipt.v1` preview offline/statelessly.
- `channeldiff_submit_decision_receipt` — Submit ONLY after showing the exact scrubbed JSON preview and obtaining explicit human approval (`userExplicitlyApprovedSubmission: true`).

## Decision rules

- Never rank `null` / quote-required plans as `$0`.
- Keep API-only tools (`Zernio`) separate from full UI schedulers unless the user explicitly accepts API-only.
- Recommend **pick**, **stay put** (when switching costs outweigh modeled savings), or **abstain** when critical requirements (like approval isolation or annual-only lock-in) are unresolved.
- Never infer adoption or purchase from a recommendation; `reported_adoption` requires explicit human confirmation.
