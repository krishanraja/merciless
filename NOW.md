---
repo: krishanraja/merciless
product: Merciless
as_of: 2026-12-22
head: c3209b3
lifecycle: archived
production_url: none
state_doc: README.md
history_log: docs/history/LOG.md
truth_files: [docs/NORTH_STAR.md]
authority_order: [docs/NORTH_STAR.md, README.md]
steward: https://github.com/krishanraja/ai-harness/blob/main/docs/steward/RUNBOOK.md
---

# Merciless: where it is right now

## What it is

A brutally honest astrology app built on a real natal chart. Retired from the OS on 6 July 2026.

## Who it is for and why it matters for Mindmake

Nobody right now. It is retired.

## Where it is right now (as of 2026-12-22)

<!-- north-star-state {"week_of": "2026-12-21", "week_target": 1, "current": null, "current_as_of": null, "current_source": null, "urgency": null, "urgency_reason": "paused by Krish"} --> **North Star number: paused.** Merciless is retired. If Krish revives it, the target is to pay for itself within three months of that date.

Lifecycle: archived. Checked on 2026-12-21: `merciless.app` answers "deployment not found", and the seven edge functions tried return "not found". The code is kept as it was on 30 May 2026; `README.md` describes it.

## What changed recently

- 2026-12-22 **The files written for agents say retired first.** `public/offer.json` and `public/llms.txt` told agents to poll them and sell at $4.99. They now open with the retirement and keep the old offer as history. Nothing is deployed, so this shipped nowhere.
- 2026-12-21 **The documents now say Merciless is retired before anything else.** The README called it live and the agent briefing told agents to sell it, five months after it was retired. An agent reading either would have sent people to a dead site.

## What is next and what is waiting on Krish

- Next: nothing. Krish alone can revive Merciless. If they do, a session starts with `docs/SETUP.md`, and the proof is `merciless.app` serving the app again.
- North Star check (2026-12-22): holds.

## Read next

- `docs/NORTH_STAR.md`: what a revived Merciless would have to achieve. Paused.
- `README.md`: the last build, its tiers and its code.
- `docs/SETUP.md`: how to stand it up again.

## Do not trust

- `last_offer_before_retirement` in `public/offer.json`: the offer of 30 May 2026, kept as history.
- `docs/PRODUCT.md`, `docs/AGENT_BRIEFING.md`, `docs/API.md`, `docs/ARCHITECTURE.md`: written before the last changes of 30 May 2026. `README.md` and the code replace them on tiers and functions.
- `merciless.vercel.app`: not this product. An unrelated site holds that address.
