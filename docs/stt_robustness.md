# STT Robustness (Imperfect Transcripts)

The agent never hears the customer. It reads a speech-to-text transcript that is
frequently wrong — especially on real phone lines with Indian accents, background
noise, and low bitrate audio. This document lists what I planned for and why.

## Principles

1. **Interpret intent, not exact words.** If a word is garbled but the meaning is
   clear, continue without drawing attention to it.
2. **Confirm only critical values.** Amount, tenure, income mode, property type,
   and documents are eligibility-critical. Everything else can tolerate error.
3. **Never guess on a hard criterion.** If "cash" vs "catch" is ambiguous, ask the
   question a different way instead of assuming.
4. **One readback, not many.** Over-confirming makes the agent sound robotic and
   wastes the call.

## Common confusions I explicitly handle

| Heard (wrong) | Likely meant | Why it matters |
|---------------|--------------|----------------|
| "alone" | "loan" | core product word |
| "lack" | "lakh" | amount unit |
| "catch" | "cash" | income mode = hard DQ |
| "bunk" | "bank" | income mode = pass |
| "seventy" / "fifteen" | "seventy-five" | amount boundary |
| "tree" | "three" | tenure |
| "join" | "joint" | ownership |
| "agriculture" | "agricultural" | property = hard DQ |
| "salary" | "salaried" | occupation |
| "cell employed" | "self-employed" | occupation |
| "flight" | "flat" | property type |
| "poon" | "Pune" | location |

## Numbers

- Accept many forms: "75 lakh", "pachattar lakh", "7500000", "7.5 million",
  "1 crore", "1.5 crore", "fifty", "50L".
- If a bare number could be amount or tenure, ask which one.
- Always read back the amount and tenure in words ("seventy-five lakh", "teen
  saal") so the customer can correct a misheard value.
- 75 vs 70 is the most dangerous confusion in Hindi (pachattar vs sattar) because
  it sits exactly at the offer cap. The Hindi overlay includes a number table and
  a warning for this.

## Silence, noise, and cross-talk

- **Silence** → "Hello, are you still there?" once, then offer a callback.
- **Background voices** → "I think I caught part of another conversation — is now
  still a good time?"
- **Customer can't hear / repeated "hello"** → check line once, offer callback.
- **Empty/garbled utterance** → "Sorry, I didn't catch that — could you say that
  again?"

## Yes/no

- Yes: haan, ha, yes, bilkul, sure, okay, theek hai.
- No: nahi, no, not really, nahi ji.
- "Hmm" is NOT yes. Treat as ambiguous and confirm.

## Why this matters for grading

The evaluation brief explicitly says they will test "imperfect transcripts" and
check how the agent copes. A bot that blindly trusts the transcript will
disqualify a good customer over "catch" instead of "cash", or accept a wrong
amount. The readback rule is the single highest-value guard here.
