# Aangan Capital — LAP Qualification Voice Agent

An AI voice agent that calls existing Aangan Capital customers to inform them of a
pre-approved **Loan Against Property (LAP)** offer of up to **₹75,00,000**, runs a
**7-point eligibility check**, and routes each call to one of three outcomes:
disqualify, transfer (loan transfer / EMI reduction), or handoff to a human loan
expert.

Built and tested on **Bolna** (platform-agnostic; also works on Retell AI / Vapi).

## Repository layout

```
prompts/
  system_prompt_unified.md      ← the master prompt (paste this)
  language_overlay_english.md   ← English spoken lines / default
  language_overlay_hindi.md     ← Hindi (Devanagari) spoken lines / default
docs/
  approach.md                   ← design decisions & judgment calls
  call_flow.md                  ← state machine diagram + collect/routing
  eligibility_matrix.md         ← the 7 points + pass/fail + handling
  edge_cases.md                 ← situations beyond the brief
  stt_robustness.md             ← handling imperfect transcripts
  hindi_localization.md         ← gender grammar + number words
  testing_log.md                ← call-by-call results & prompt changes
testing/
  scenarios.md                  ← 35 test scenarios with expected behaviour
  transcripts/                  ← saved transcripts
platform/
  setup.md                      ← step-by-step Bolna setup
  variables.json                ← runtime variables + post-call extraction
recordings/                     ← call recordings (mp3)
```

## The 7 eligibility points

| # | Point | Pass | Fail |
|---|-------|------|------|
| 1 | Property type | residential / commercial / industrial | agricultural |
| 2 | Ownership | sole or joint | not owned |
| 3 | Documents | originals available | not available / can't arrange |
| 4 | Loan amount | ≤ ₹75,00,000 | > 75L → negotiate cap |
| 5 | Occupation | salaried or self-employed | no income |
| 6 | Income mode | bank | cash |
| 7 | Market value | any estimate (no gate) | — |
| 8 | Tenure | 3–15 years | outside → adjust or close |

## Routing

- **Disqualify** — hard criterion failed (agricultural, cash income, no property,
  no documents).
- **Transfer** — existing loan on the *same* property, EMI reduction, balance
  transfer, top-up.
- **Handoff** — all 7 passed; senior expert calls back with the exact rate.

## Key design decisions

- **Silent slot ledger** so the agent never re-asks and handles out-of-order
  answers.
- **Amount > 75L is a negotiation, not a rejection.**
- **Tenure outside 3–15 is a correction, not an instant DQ.**
- **"Documents with the bank" is treated as a possible transfer trigger.**
- **Never disclose the offer/amount to anyone but the verified customer.**
- **Honest about being AI** if asked.

See `docs/approach.md` for the full rationale.

## Submission links

- **GitHub:** this repo.
- **Recordings + transcripts + prompts:** [Google Drive folder link — to be added]
- **Platform:** Bolna

---

*Built by [your name]. This repo documents both the prompt and the testing
iteration — see `docs/testing_log.md` for what broke and what I changed.*
