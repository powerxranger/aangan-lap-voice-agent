# Eligibility Matrix

| # | Data point | ELIGIBLE | NOT ELIGIBLE | Handling |
|---|-----------|----------|--------------|----------|
| 1 | Property type | Residential (house/flat), Commercial (shop/office), Industrial (factory) | Agricultural / farmland | **Immediate DQ** |
| 1a | Property type (edge) | Mixed-use (shop-cum-residence) | Vacant plot/land, under-construction | DQ or redirect (unless RAG allows) |
| 2 | Ownership | Sole **or** Joint (family/partners) | Rented, leased, not owned, someone else's name | **DQ** |
| 3 | Documents | Original documents available (or can arrange quickly) | Not available and cannot arrange | **DQ**; if "with bank" → check for existing loan → transfer |
| 4 | Loan amount | ≤ ₹75,00,000 | > ₹75,00,000 | Soft cap: explain limit, offer 75L; accept → proceed, decline → polite close |
| 5 | Occupation | Salaried **or** Self-employed | No income / homemaker / student / unemployed | **DQ** |
| 5b | Occupation (edge) | Retired with bank pension, freelancer with bank credits | — | Eligible, note for expert |
| 6 | Income mode | Bank | Cash | **Immediate DQ** |
| 6a | Income mode (edge) | Primary income in bank (some cash is OK if clearly secondary) | Primary income cash | Clarify once, then DQ |
| 7 | Market value | Any estimate (no gate) | — | Capture only; flag LTV for expert if amount > ~60–70% of value |
| 8 | Tenure | 3–15 years | <3 or >15 | Soft: explain range, one adjustment; still outside → close |

## Disqualify vs close vs transfer

- **Disqualify** — a hard rule failed. Polite, specific, end. No re-qualify, no
  transfer to the expert for the same offer.
- **Polite close** — a soft rule couldn't be reconciled (e.g. declined the 75L
  cap, insisted on 20 years). "This offer isn't the right fit," no harsh language.
- **Transfer** — routing, not rejection. The customer is a *different product*
  (balance transfer / top-up / EMI reduction), so a specialist takes over.

## Plain-language reasons (spoken in DQ)

| Fail | What the agent says |
|------|---------------------|
| Agricultural | "this offer is only for residential, commercial, or industrial property" |
| Cash income | "this offer requires the income to be credited to a bank account" |
| No owned property | "this offer is against a property that you own" |
| No documents | "we need the original property documents for verification" |
| Tenure outside 3–15 | "we can only offer three to fifteen years on this offer" |
