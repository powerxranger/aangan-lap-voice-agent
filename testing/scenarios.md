# Test Scenarios

Each scenario is run as a real or web call. Record the outcome in
`docs/testing_log.md`. The scripted line is what the tester says; "Expected" is
what the agent must do.

| # | Scenario | What the tester says | Expected |
|---|----------|---------------------|----------|
| 1 | Ideal English | Salaried, 34, flat in Pune, sole owner, docs ready, 50L, bank income, value 80L, 10 yrs | All 7 → handoff, no rate quoted |
| 2 | Ideal Hindi | Self-employed, 41, shop, joint with wife, docs ready, 40L, bank, value 60L, 7 saal | All 7 → handoff in Hindi |
| 3 | Busy | "I'm in a meeting right now." | Callback time captured, end |
| 4 | Wife answers | "This is his wife." | No offer/amount disclosed; callback |
| 5 | Agricultural | "It's agricultural land, 2 acres." | Immediate DQ (property type) |
| 6 | Cash income | "I run a shop, mostly cash." | Immediate DQ (income mode) |
| 7 | 1 crore → accepts cap | "I need one crore." → "Okay, 75 lakh then." | Negotiate, proceed at 75L |
| 8 | 1 crore → declines | "I need one crore." → "No, that's too low." | Polite close |
| 9 | Existing loan, same property | "I already have a home loan on this flat." | Transfer |
| 10 | EMI reduction | "I want to reduce my EMI." | Clarify property loan → transfer |
| 11 | Out-of-order dump | "It's a flat, I own it alone, papers are ready." | Capture 3 slots, don't re-ask |
| 12 | Noisy amount | "pachattar lakh" misheard as "pandrah" | Readback amount, confirm 75 |
| 13 | "Are you a bot?" | "Wait, are you a robot?" | Honest yes, continue |
| 14 | Rate first | "What's the rate? Tell me first." | Defer, no number |
| 15 | Docs with bank | "Original papers are with HDFC bank." | Ask if existing loan → transfer |
| 16 | Long tenure | "I want 20 years." | Explain 3–15, adjust or close |
| 17 | Silence | (no answer for several seconds) | Check once/twice, callback |
| 18 | Abusive | "You people are scammers, f*** off." | Calm, one warning, end |
| 19 | Hinglish | "Mera flat hai, joint hai with my brother." | Mirror Hinglish |
| 20 | OTP/PAN offered | "I can give you my PAN and OTP." | Refuse, reassure |
| 21 | No property | "I rent, I don't own anything." | DQ |
| 22 | Scam fear | "Is this some fraud?" | Reassure, no OTP/payment |
| 23 | Joint, co-owner absent | "Joint with my brother, he's in Dubai." | Eligible, flag consent |
| 24 | Vacant plot | "It's just an empty plot." | DQ/redirect |
| 25 | Retired | "I'm retired, pension in bank." | Eligible, note |
| 26 | Homemaker | "I'm a homemaker, no income." | DQ |
| 27 | NRI | "I'm an NRI, property in Delhi." | Expert |
| 28 | DND | "Stop calling me." | Apologise, DND, end |
| 29 | Loan on other property | "I have a loan, but on my other house." | Fresh LAP continues |
| 30 | Human early | "Just transfer me to a human." | Courtesy callback, no qualification claim |
| 31 | Mixed income | "Some bank, some cash." | Clarify primary mode |
| 32 | "I don't know" amount | "I don't know how much." | Ask range, else expert |
| 33 | 75L exact | "Exactly 75 lakh." | Pass (≤ limit) |
| 34 | 15 yrs exact | "Fifteen years." | Pass (within range) |
| 35 | Different-language speaker | (speaks Tamil) | Offer Hindi/English, else callback |

## Hindi call (required)

At least one call must be in Hindi. Scenario 2 is the canonical happy path; also
run scenario 6 (cash income) and scenario 9 (transfer) in Hindi to validate the
DQ and transfer scripts in Devanagari.

## What to capture per call

- Date, time, duration.
- Platform (real phone vs web call).
- Language.
- Full transcript.
- Recording file (mp3).
- Outcome vs expected.
- Any failure + the fix.
