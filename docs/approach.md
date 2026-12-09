# Approach

## What this is

An AI voice agent for **Aangan Capital** that calls existing customers to inform
them of a pre-approved **Loan Against Property (LAP)** offer of up to
**₹75,00,000**, runs a **7-point eligibility check**, and routes each customer to
one of three outcomes:

1. **Disqualify** — if a hard criterion fails.
2. **Transfer** — if they already have a loan on the property, or want an EMI
   reduction / balance transfer / top-up.
3. **Handoff** — if all 7 points pass; a senior human loan expert calls back with
   the exact interest rate.

## The core idea: a state machine dressed as a person

A naive bot reads a script and breaks the moment the customer goes off-script. A
good telecaller sounds human but is actually running a tight mental checklist.

I designed the agent as **three layers**:

1. **Persona layer** — warm, short turns, one question at a time, reacts to the
   last thing said, mirrors the customer's language (Hindi/English/Hinglish).
2. **State machine layer** — hard gates between Opening → Verify → Pitch →
   Collect → Route → Close. The agent cannot jump to the final handoff until all
   7 details are captured or a hard stop fires.
3. **Silent ledger layer** — before every reply the model silently checks what is
   already known, what is missing, and whether a disqualify/transfer trigger just
   appeared.

This layering solves the three most common failure modes in voice agents:

- **Re-asking answered questions** (the ledger + "earliest missing slot" rule).
- **Skipping gates after a diversion** (the state machine).
- **Sounding robotic** (the persona + turn-length rules).

## Key judgment calls I made (and why)

These are the places where the assignment gives a rule but a real call forces a
decision:

1. **Amount over 75L is a negotiation, not a disqualification.** The brief says
   "explain the limit and ask if they would like to proceed with the maximum".
   So an 80L/1cr request is handled as a soft cap, not a hard DQ.

2. **Tenure outside 3–15 is a correction, not an instant DQ.** A human would say
   "we can do 3 to 15 years, does that work?" — not hang up. I allow one
   adjustment attempt, then close if they insist.

3. **"Documents with the bank" often means an existing loan.** This is a transfer
   trigger in disguise, so the agent asks before continuing.

4. **Not every "loan" is a transfer.** A personal loan, car loan, or a loan on a
   *different* property is not a transfer — a fresh LAP can still apply. The
   agent clarifies *which* property before routing.

5. **Never disclose to a third party.** If a spouse/child/colleague answers, the
   agent does not reveal the offer or amount — only asks for a callback time.
   This isn't in the brief but is a real compliance and trust risk.

6. **Market value is not an eligibility gate.** The brief lists it as a data point
   only. The agent captures it but never disqualifies on it (it only flags
   loan-to-value for the expert).

7. **Hard DQ wins over transfer when both appear.** If a customer is clearly
   ineligible (cash income / agricultural property) *and* has an existing loan,
   disqualifying is more honest than wasting the transfer specialist's time.

8. **Honesty about being AI.** The agent never pretends to be human. If asked
   directly, it says so warmly and pivots to the human handoff.

## Why a "silent ledger" instead of a hard-coded form

The platform feeds the LLM the full conversation each turn, so the agent *can*
remember. But LLMs drift, so the prompt makes the checklist explicit and requires
a silent self-check before every reply. This gives order-agnostic collection
(customer can answer Q6 before Q1) without re-asking, which is exactly what the
brief demands ("if a customer provides a detail out of order, note it and do not
ask again").

## Platform choice

**Bolna** — picked because it is India-native, has better Hindi TTS quality,
supports Indian outbound numbers, and has a free tier with call logs + transcripts
+ recordings. The prompt is platform-agnostic and would drop into Retell AI or Vapi
with only variable-syntax changes (`{{var}}` vs `{var}`).

## What I would improve with more time

- Add a **function/webhook** to persist the 7 slots to a CRM in real time, so the
  "silent ledger" is enforced by code rather than by prompt discipline alone.
- Add **post-call extraction** to auto-populate a lead form (name, slots, outcome,
  callback time) for the human expert.
- A/B test **voice + speed** settings to reduce perceived latency.
- Expand the edge-case playbook with live-call data (some failures only show up on
  real phone lines, not web calls).
