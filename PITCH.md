# KhataVoice — Hackathon pitch

## Opening (20 seconds)
A kirana owner is weighing rice, answering customers and trying to remember who owes what. Every missed entry costs money and trust. KhataVoice makes bookkeeping as simple as speaking one sentence in the language the owner already uses.

## Product demo (90 seconds)
Show the main mic. Say the Hindi example, confirm, and show Ramesh's balance move from ₹1,250 to ₹1,450. Switch to Telugu or Tamil and query the same balance. Show the daily totals. Demonstrate the flagged synthetic payment case and emphasize bank verification. Turn off the network, record via touch, and reconnect to demonstrate the queue. Use the labelled demo mode if the venue microphone or internet fails.

## What makes it different (30 seconds)
Our focus is a trustworthy voice transaction, not merely speech transcription. We separate AI extraction from deterministic accounting. Ambiguous details are clarified, large amounts are read back digit by digit, and no model can directly mutate the ledger. Our payment-risk tool helps the owner decide when to verify in the bank app instead of promising impossible screenshot-only authentication.

## Impact and pilot (20 seconds)
We propose a 90-day pilot targeting 1,000 kirana owners and approximately 100,000 customers, with 70% weekly retention, 85% first-attempt voice accuracy, 30% fewer missing/disputed entries and 80% precision among fraud flags. These are goals, not measured outcomes.

## Ask / closing
We are seeking pilot shops and payment-provider partners to validate regional speech accuracy and add authorized settlement verification. KhataVoice: one voice, one reliable khata.

## Judge Q&A
- **Why not just use an LLM?** It can extract fields, but a deterministic validator, explicit confirmation, and idempotent database writes protect balances.
- **What about weak internet?** Cached shell, local records and a sync queue. Offline voice requires a supported language pack; touch works without it.
- **Can you detect every fake UPI screenshot?** No. We detect risk indicators, not settlement. Actual provider or bank records are the source of truth.
- **How will you scale?** Move from a local single-shop prototype to authenticated multi-tenant storage, a durable audit log, managed speech services, consented evaluation, and an approved WhatsApp Business integration.
- **How will you validate the AI?** Use field-exact match and monetary error rates against human-verified transcripts; segment by language, code-switching and noise. Track false positives and false negatives against real bank confirmation.
