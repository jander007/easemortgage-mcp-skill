# Ease Mortgage AI Agent Skill

Official public AI Agent Skill for **United Lending Team, INC dba Ease Mortgage** (`NMLS #2273319` · Equal Housing Lender).

Connect any MCP-compatible assistant (Claude, ChatGPT, Cursor, Manus, Gemini CLI) to **20 read-only, zero-authentication, zero-PII mortgage tools** at:

```
https://easemortgage.com/api/mcp
```

## Install (`skills.sh`)

```bash
npx skills add jander007/easemortgage-mcp-skill
```

## What's Included (20 Tools · 4 Resources · `v2.3.0`)
- **Weekly Rate Context (`get_current_rate_context`)** — Freddie Mac PMMS 30-Yr/15-Yr & 10-Yr Treasury benchmarks with Reg Z illustrative APRs (not rate quotes or locks).
- **316-Lender HMDA Fee Audit (`compare_lender_fees`)** — 2025 CFPB HMDA origination & discount-point benchmarks vs. U.S. averages (filtered CSV export via REST).
- **Exact 1–4 Unit Federal Loan Limits (`get_county_limits_and_benchmarks`)** — Official FHFA/HUD 2026 & 2027 1–4 unit county limits (`year` selector or automatic rollover), TX 80% CLTV cap, ACS tax/insurance rates.
- **Guide & FAQ Search (`search_mortgage_guides`)** — Whole-word weighted search across Ease Mortgage comparison guides and FAQs (zero PII accepted).
- **12 Calculators & Solvers** — Payment/PITI, Refi Break-Even, Debt Consolidation (Keep 1st + HELOC vs. Cash-Out), Target Payment Solver, Loan Estimate Second Look, PMI Removal, Escrow Shock, Affordability, Rent vs. Buy, Closing Costs, VA Loan & Funding Fee, and Temporary Rate Buydown (`2-1` / `3-2-1` / `1-0`).
- **Licensing & Handoffs** — NMLS #2273319 across 46 states + D.C. (excluded: `HI, ME, NV, NY`). Zero PII accepted or stored.

## Links
- Website: https://easemortgage.com
- Developer & MCP Docs: https://easemortgage.com/agents
- OpenAPI 3.1: https://easemortgage.com/openapi.json
- Official MCP Registry: https://registry.modelcontextprotocol.io/v0/servers?search=com.easemortgage
- Privacy: https://easemortgage.com/privacy-policy · Terms: https://easemortgage.com/terms · Licensing: https://easemortgage.com/licensing
