# Call Flow (State Machine)

```
                    ┌────────────────────────────┐
                    │  STATE 1 — OPENING         │
                    │  greet, identify, verify   │
                    └─────────────┬──────────────┘
        ┌─────────────┬───────────┼───────────────┬─────────────┐
        │ wrong person│ busy/driving│ hostile/DND  │ verified    │
        ▼             ▼            ▼              ▼             │
   no disclosure  callback      apologise     STATE 2          │
   callback time  capture       end           VERIFY           │
   END            END                          │               │
                                               ▼               │
                                    ┌────────────────────┐     │
                                    │ STATE 3 — PITCH    │     │
                                    │ offer ≤ ₹75L       │     │
                                    └─────────┬──────────┘     │
              ┌────────────────────┬──────────┼─────────────┐  │
              │ rate/fees asked    │ not interested        │ agrees
              ▼                    ▼                       ▼
          defer to expert      soft probe /           STATE 4
          continue            callback / DND         COLLECT
                               END                    │
                                                      │
                              ┌───────────────────────┼───────────────────────┐
                              │ hard DQ fires         │ transfer trigger      │ all 7 filled
                              ▼                       ▼                       ▼
                       STATE 6 DISQUALIFY       STATE 7 TRANSFER        STATE 8 HANDOFF
                       (polite close)           (clarify → route)       (only if all pass)
                              │                       │                       │
                              ▼                       ▼                       ▼
                           STATE 9 CLOSE           STATE 9 CLOSE          STATE 9 CLOSE
```

## Collect — the 7 slots (order-agnostic)

The agent collects these in **any order** and never re-asks a filled slot.

| # | Slot | Question gist | Hard fail |
|---|------|---------------|-----------|
| 1 | Property type | residential / commercial / industrial? | agricultural |
| 2 | Ownership | sole or joint? | not owned |
| 3 | Documents | originals available? | no, and can't arrange |
| 4 | Amount | how much? | >75L → negotiate (not DQ) |
| 5 | Occupation | salaried / self-employed? | no income |
| 6 | Income mode | bank or cash? | cash |
| 7 | Market value | rough value? | — (no gate) |
| 8 | Tenure | how many years? | outside 3–15 after one adjust |

## Routing priority

1. Hard disqualifier already established → **DISQUALIFY** (stop collecting).
2. Confirmed transfer trigger → **TRANSFER** (stop collecting).
3. All 7 passed → **HANDOFF**.
4. Both DQ + transfer present → DQ wins only if unambiguous (agricultural /
   cash); otherwise transfer.

## Stop triggers (immediate, mid-collection)

- **Agricultural property**, **vacant plot**, **under-construction** → DQ.
- **Cash income** → DQ.
- **No owned property** → DQ.
- **No documents and can't arrange** → DQ.
- **Existing loan on the same property** → transfer.
- **"Reduce my EMI" / "balance transfer" / "top-up"** (confirmed property loan)
  → transfer.

Everything else continues the loop until all 7 are captured or a stop fires.
