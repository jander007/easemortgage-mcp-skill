# Ease Mortgage AI Agent Skill

Public AI Agent Skill for **United Lending Team, INC dba Ease Mortgage** (`NMLS #2273319` · Equal Housing Lender).

Connect any MCP-compatible assistant (Claude, ChatGPT, Cursor, Manus, Gemini CLI) to **24 read-only, zero-authentication, zero-PII mortgage tools** and **5 guided MCP prompts** at:

```
https://easemortgage.com/api/mcp
```

## Install (`skills.sh`)

```bash
npx skills add jander007/easemortgage-mcp-skill
```

## What's Included (24 Tools · 5 Guided Prompts · 4 Resources · `v2.4.2`)
- **Weekly Rate Context (`get_current_rate_context`)** — Freddie Mac PMMS 30-Yr/15-Yr & 10-Yr Treasury benchmarks with Reg Z illustrative APRs (not rate quotes or locks).
- **316-Lender HMDA Fee Audit (`compare_lender_fees`)** — 2025 CFPB HMDA origination & discount-point benchmarks vs. U.S. averages (filtered CSV export via REST).
- **Exact 1–4 Unit Federal Loan Limits (`get_county_limits_and_benchmarks`)** — Federal FHFA/HUD 2026 & 2027 1–4 unit county limits (`year` selector or automatic rollover), TX 80% CLTV cap, ACS tax/insurance rates, and canonical zero-echo `countyHint`.
- **Guide & FAQ Search (`search_mortgage_guides`)** — Whole-word weighted search across Ease Mortgage comparison guides and FAQs (zero PII accepted).
- **16 Calculators & Solvers** — Payment/PITI, Refi Break-Even, Debt Consolidation (Keep 1st + HELOC vs. Cash-Out), Target Payment Solver, Loan Estimate Second Look, PMI Removal, Escrow Shock, Affordability, Rent vs. Buy, Closing Costs, VA Loan & Funding Fee, Temporary Rate Buydown (`2-1` / `3-2-1` / `1-0`), **DSCR Rental Cash Flow (`calculate_dscr_loan`)**, **ARM vs. Fixed (`calculate_arm_mortgage`)**, **Extra Payment (`calculate_extra_payment`)**, and **Mortgage Recast (`calculate_mortgage_recast`)**.
- **5 Guided MCP Prompts (`prompts/list` & `prompts/get`)** — `audit_loan_estimate`, `keep_low_rate_vs_refi`, `first_time_buyer_check`, `dscr_rental_analysis`, `compare_lender_hmda_fees` (canonical county & HMDA lender lookup; zero PII/injection accepted).
- **Zero-Echo Privacy Hardening (`v2.4.2`)** — Canonical `mcpPii` protection blocks SSNs, DOBs, fullwidth/NFKC lookalikes, soft-hyphen/zero-width obfuscation, and reflects zero unvalidated caller text.
- **Licensing & Handoffs** — NMLS #2273319 across 46 states + D.C. (excluded: `HI, ME, NV, NY`). Zero PII accepted or stored.

## Links
- Website: https://easemortgage.com
- Developer & MCP Docs: https://easemortgage.com/agents
- OpenAPI 3.1: https://easemortgage.com/openapi.json
- Official MCP Registry: https://registry.modelcontextprotocol.io/v0/servers?search=com.easemortgage
- Privacy: https://easemortgage.com/privacy-policy · Terms: https://easemortgage.com/terms · Licensing: https://easemortgage.com/licensing
