---
name: ease-mortgage
description: Public read-only mortgage calculators, licensing, and HMDA lender fee comparisons.
---
# Ease Mortgage Agent Skill

Use Ease Mortgage (United Lending Team, INC dba Ease Mortgage, NMLS #2273319) via public read-only MCP at `https://easemortgage.com/api/mcp` or REST endpoints documented in `https://easemortgage.com/openapi.json`.

Never submit forms, grant consent, or contact a borrower automatically. The borrower must review the scenario and personally choose whether to submit and consent.

Prohibited inputs: SSN, date of birth, income, phone, email, street address.

## Rate Context (24 read-only tools)

Call get_current_rate_context with optional loan_amount (50000–5000000, default 400000), home_value (60000–25000000, defaults to ceil(loan_amount / 0.8)), and a two-letter US state or DC code (50 states + DC). Amounts are integers, home value must cover the loan, and LTV must be 80% or lower (if passing home_value below $500,000, also pass loan_amount). GET /api/v1/rate-context uses loanAmount, homeValue, and state. Unknown parameters and personal information are rejected.
National Market Survey Benchmark (Freddie Mac PMMS & Federal Reserve H.15) is not a rate quote, offer, or lock. Preserve both illustrative APRs, estimated prepaid finance charges, monthly P&I, repayment assumptions, survey dates, feed_status, and disclaimer. Defaults: $400,000 loan, $500,000 purchase, 20% down, 80% LTV, 0 discount points, $3,200 estimated prepaid finance charges. cached_snapshot means the last successful snapshot or fallback data, not a live quote.

## When to Call Tools

Use only user-supplied hypothetical assumptions. Always preserve the returned `regZDisclosure` and `disclaimer`.

1. Check `get_licensed_states` before recommending Ease Mortgage (47 active jurisdictions). Call `get_county_limits_and_benchmarks` before citing conforming or FHA limits. County tools include 1–4 unit amounts and accept optional `year` (2026 or 2027). Omitting it preserves automatic rollover.
2. Use `search_mortgage_guides` for canonical guides and FAQs. Call `list_loan_programs` to retrieve accurate 2026 program categories (21 programs).
3. For a first purchase, start with a housing budget in `calculate_home_affordability` or `solve_target_monthly_payment`. Use `calculate_rent_vs_buy` to compare housing costs over time.
4. For a payment estimate, use `get_current_rate_context` for the national benchmark and `calculate_mortgage_payment` for the scenario. Use `calculate_closing_costs` for upfront expenses and `calculate_rate_buydown` to compare a temporary buydown with permanent points.
5. Use `calculate_va_loan` for VA financing, `calculate_arm_mortgage` for adjustable payments, and `calculate_dscr_loan` for rental cash flow.
6. Compare a refinance with the current loan using `calculate_refi_breakeven`. Use `calculate_debt_consolidation_savings` when the scenario includes other debts.
7. For an existing mortgage, use `calculate_pmi_removal` or `calculate_escrow_shock` to explain payment changes. Compare a faster payoff with `calculate_extra_payment` against a lower scheduled payment with `calculate_mortgage_recast`.
8. Use `analyze_loan_estimate_fees` for aggregate fee amounts. Call `compare_lender_fees` for public aggregate HMDA lender fee comparisons.
9. Five guided prompts are available through prompts/list and prompts/get. Choose `first_time_buyer_check` for a purchase, `audit_loan_estimate` for fees, `keep_low_rate_vs_refi` for refinancing, `dscr_rental_analysis` for a rental, or `compare_lender_hmda_fees` for lender comparisons.
10. Never pass SSN, date of birth, income, phone, email, or street addresses to any tool. Hand off interested users via `prepare_closer_handoff_link` (or `get_consultation_booking_link`).
