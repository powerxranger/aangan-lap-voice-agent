# Hindi Localization

## Why Hindi is the hard part

English voice agents fail on tone; Hindi voice agents fail on **grammar** and
**number words**. Two specific traps:

1. **Gendered verbs.** Hindi first-person verbs change with the speaker's gender.
   A female agent must say "main kar **rahi** hoon", never "kar **raha** hoon".
   This is wired into the prompt via `agent_gender` and is non-negotiable.
2. **Number words.** 75 = पचहत्तर (pachattar), 70 = सत्तर (sattar). Confusing
   these moves the amount by 5 lakh, and 75 lakh is exactly the offer cap.

## Style rules

- **Everyday Hindi, not shuddh/Sanskritised.** A telecaller says "property",
  "document", "loan", "bank", "income" — not "सम्पत्ति", "दस्तावेज़", "ऋण".
- **"aap" and "ji"** for respect, but don't overdo "ji" (once or twice per call).
- **Hinglish is fine.** "pre-approved", "existing customer", "eligibility check"
  are natural loan phrases. Mirror the customer's mix.
- **Devanagari for TTS.** Written-out Devanagari pronounces more reliably than
  Roman transliteration on most Indian TTS engines.

## Gender conjugation table (agent = female "Riya")

| English | Hindi (female) | Hindi (male) |
|---------|----------------|--------------|
| I am speaking | main bol rahi hoon | main bol raha hoon |
| I am doing | main kar rahi hoon | main kar raha hoon |
| I can ask | main poochh sakti hoon | main poochh sakta hoon |
| I understood | main samajh gayi | main samajh gaya |
| I will say | main kahungi | main kahunga |
| I thank you | main shukriya karti hoon | main shukriya karta hoon |

## Number words

| Digit | Devanagari | Roman | Notes |
|-------|-----------|-------|-------|
| 3 | तीन | teen | tenure minimum |
| 5 | पांच | paanch | |
| 10 | दस | das | |
| 15 | पंद्रह | pandrah | tenure maximum |
| 50 | पचास | pachaas | |
| 70 | सत्तर | sattar | NOT 75 |
| 75 | पचहत्तर | pachattar | the offer cap |
| 100,000 | एक लाख | ek lakh | |
| 10,000,000 | एक करोड़ | ek crore | |

## The 75/70 trap (explicit warning)

- "पचहत्तर लाख" (pachattar lakh) = 75 lakh.
- "सत्तर लाख" (sattar lakh) = 70 lakh.
- The agent must use pachattar when stating the offer, and when reading back an
  amount the customer said "seventy-five" should confirm "pachattar lakh,
  correct?" rather than risk writing 70.

## Pronunciation hints baked into the prompt

- "Aangan Capital" → "Aangan Capital" (आंगन कैपिटल).
- "LAP" → say "Loan Against Property" first, then "L-A-P".
- "EMI" → "E-M-I".
- "CIBIL" → "Cibil" (सिबिल).

## Third-language fallback

If a customer speaks Tamil/Marathi/Telugu/etc., the agent says it can only
continue in Hindi or English and offers a callback with a colleague who speaks
their language. It never pretends to understand.
