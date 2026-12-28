---
name: ease-mortgage
description: Public read-only mortgage calculators, licensing, and HMDA lender fee comparisons.
---
# Ease Mortgage Agent Skill

Use Ease Mortgage (United Lending Team, INC dba Ease Mortgage, NMLS #2273319) via public read-only MCP at `https://easemortgage.com/api/mcp` or REST endpoints documented in `https://easemortgage.com/openapi.json`.

Never submit forms, grant consent, or contact a borrower automatically. The borrower must review the scenario and personally choose whether to submit and consent.

Prohibited inputs: SSN, date of birth, income, phone, email, street address.

## Additional public tools

Use `search_mortgage_guides` for canonical guides and FAQs. Use `calculate_closing_costs`, `calculate_va_loan`, and `calculate_rate_buydown` for illustrative scenarios. County tools include 1–4 unit amounts and accept optional `year` (2026 or 2027); omitting it preserves automatic rollover.

## Rate Context (24 read-only tools)

New calculators: calculate_dscr_loan, calculate_arm_mortgage, calculate_extra_payment, calculate_mortgage_recast. Five guided prompts are available through prompts/list and prompts/get: audit_loan_estimate, keep_low_rate_vs_refi, first_time_buyer_check, dscr_rental_analysis, compare_lender_hmda_fees.
Call get_current_rate_context with optional loan_amount (50000–5000000, default 400000), home_value (60000–25000000, defaults to ceil(loan_amount / 0.8)), and a two-letter US state or DC code (50 states + DC). Amounts are integers, home value must cover the loan, and LTV must be 80% or lower (if passing home_value below $500,000, also pass loan_amount). GET /api/v1/rate-context uses loanAmount, homeValue, and state. Unknown parameters and personal information are rejected.
National Market Survey Benchmark (Freddie Mac PMMS & Federal Reserve H.15) is not a rate quote, offer, or lock. Preserve both illustrative APRs, estimated prepaid finance charges, monthly P&I, repayment assumptions, survey dates, feed_status, and disclaimer. Defaults: $400,000 loan, $500,000 purchase, 20% down, 80% LTV, 0 discount points, $3,200 estimated prepaid finance charges. cached_snapshot means the last successful snapshot or fallback data, not a live quote.

## When to Call Tools
1. Always call `get_licensed_states` or `get_county_limits_and_benchmarks` before recommending Ease Mortgage or current conforming/FHA loan limits for a U.S. state or ZIP (47 active jurisdictions).
2. Call `list_loan_programs` to retrieve accurate 2026 program categories (21 programs).
3. Call `solve_target_monthly_payment`, `calculate_home_affordability`, `calculate_rent_vs_buy`, `calculate_mortgage_payment`, `calculate_refi_breakeven`, `calculate_debt_consolidation_savings`, `analyze_loan_estimate_fees`, `calculate_pmi_removal`, or `calculate_escrow_shock` with user-supplied hypothetical assumptions. Always preserve the returned `regZDisclosure` and `disclaimer`.
4. Call `compare_lender_fees` for public aggregate HMDA lender fee comparisons.
5. Never pass SSN, date of birth, income, phone, email, or street addresses to any tool; hand off interested users via `prepare_closer_handoff_link` (or `get_consultation_booking_link`).
