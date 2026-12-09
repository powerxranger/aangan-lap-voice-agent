# Platform Setup — Bolna

## 1. Sign up and credits

1. Go to https://www.bolna.dev and sign up (free trial includes credits).
2. Create a new **Agent**.

## 2. Agent configuration

| Setting | Value |
|---------|-------|
| Name | `aangan-lap-qualifier` |
| Provider / Model | GPT-4o or your best available chat model |
| Voice | Warm female Indian English/Hindi bilingual (sample 2–3, see below) |
| Language | Set `language_to_speak` variable; the prompt mirrors the customer |
| Interruption sensitivity | High (allow barge-in) |
| Responsiveness / speed | Medium (natural pacing, not robotic) |
| Post-call extraction | 7 slots + outcome + callback time (see `variables.json`) |

## 3. Paste the prompt

1. Copy the **entire** `prompts/system_prompt_unified.md`.
2. Paste it into the agent **instructions/system prompt** box.
3. Append the language overlay you want as default:
   - English-primary → `prompts/language_overlay_english.md`
   - Hindi-primary → `prompts/language_overlay_hindi.md`
4. Map the variables (see `variables.json`) using Bolna's variable syntax. In
   Bolna, dynamic values are typically passed via the call API/webhook; confirm
   whether it uses `{{var}}` or `{var}` and adjust the prompt accordingly.

## 4. First message / greeting

If Bolna has a separate "begin message" field, set a short greeting there (do NOT
put the full prompt there):

> "Good morning, this is Riya calling from Aangan Capital."

(If Bolna has no separate field, the prompt's OPENING state handles it.)

## 5. Variables (runtime)

Set these on each call via the API or test dashboard:

- `company_name` = "Aangan Capital"
- `customer_name` = <the customer's name>
- `agent_name` = "Riya"
- `agent_gender` = "female"
- `current_date`, `current_day`, `current_time` = auto-filled
- `language_to_speak` = "English" or "Hindi"
- `additional_context_from_rag` = product facts (optional; empty is fine)

## 6. Voice selection checklist

- Warm, not monotone; a 30s–40s Indian female voice.
- Test pronunciation of: "Aangan Capital", "pachattar lakh", "Loan Against
  Property", "E-M-I", "Cibil".
- If the voice reads "75,00,000" as digits, that's expected — the prompt forces
  the agent to speak amounts as words instead.

## 7. Run a test call

1. Use the test dashboard or API to dial your number.
2. Act out scenarios from `testing/scenarios.md`.
3. Save the recording + transcript.
4. Log results in `docs/testing_log.md`.

## 8. Export for submission

- Download recordings (mp3) and transcripts.
- Put them in the Google Drive folder `Aangan_LAP_Submission/`.
- Set the folder to "Anyone with the link can view".
- Link them from the repo README.

## Retell AI / Vapi fallback

The prompt is platform-agnostic. On Retell AI, paste into the **General Prompt**
or a custom agent, use the same variables, and set an ElevenLabs multilingual v2
Hindi voice if the built-in voice is weak. Variable syntax is `{{var}}`.
