# Talkie Neki ledger

Talkie's project ledger: Neki earned for work on Talkie (voice.topc.social). A person's share of Talkie = their Neki here / all Neki here. Rules: TOPC's NEKI.md. Tasks: the issues in this repo; an accepted task becomes a row here.

Units: 1 Neki = 1 rupee of work at today's market price, priced from TOPC's rate card (`ecosystem/RATE_CARD.md` in the topc repo). Work from 2025 on uses the with-AI prices. Rows are only ever added, never edited; corrections are new rows. Status is `provisional` until an outside judge reviews it, then `final`.

| # | Date | Who | What | Neki | Status | Link |
|---|---|---|---|---|---|---|
| 1 | 2026-10-11 | Kamal Khatwani | Building Talkie to date, at rebuild cost on rate card v2 (breakdown below) | 75,500 | provisional | |
| 2 | 2026-11-29 | Kamal Khatwani | Idea (1%) for #8: Let a voice link remember earlier calls and end before it drops | 27 | provisional | https://github.com/topc-social/talkie-tasks/issues/8 |
| 3 | 2026-11-29 | Kamal Khatwani (via Claude) | Work (99%) on #8: Let a voice link remember earlier calls and end before it drops | 2,673 | provisional | https://github.com/kamal0808/talkie/pull/3 |

## Row 1 breakdown (rebuild cost, rate card v2, 2026-10-11)

What exists and runs today (built Oct 2026, running on Kamal's Mac mini behind a Cloudflare tunnel, with real calls on record), priced at what it would cost to get it made now by a competent person working with AI. Not hours.

| Item | Anchors | Neki |
|---|---|---|
| Voice core: phone calls (Plivo, Twilio) bridged to Gemini Live or OpenAI/Azure Realtime, inbound and outbound, hold and hang-up | C4 | 32,000 |
| Receptionist tools: clinic calendar, free slots, bookings, notifying the business, calendar links | C3 | 6,500 |
| Sales agent: calls clinics with lead context and playbooks, speed-to-lead, do-not-call list, Telegram alerts | 2 × C3 | 13,000 |
| Scheduled calls, recordings and call records | C3 | 6,500 |
| Talk page: a browser call from a private link, with callback | C3 | 6,500 |
| Prompts and verticals: demo receptionist, sales playbooks and situations; clinic, real estate and generic setups | W2 | 5,000 |
| Lead list: clinics researched for the sales agent | R1 | 3,000 |
| Simulated-call tests | C2 | 1,500 |
| Hosting: Mac mini, Cloudflare named tunnel, voice.topc.social | C2 | 1,500 |
| **Total** | | **75,500** |

Not included: Kamal's 1% idea pool share as Talkie's originator.
