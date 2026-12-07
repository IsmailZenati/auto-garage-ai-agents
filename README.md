# Otospex Systems-Design Trial — AI Receptionist & Procurement Agent

**Author:** Mohamed Ismail Zenati  
**Scope:** One-garage pilot in **France** (initial launch market), with **Tunisia** supported by design via `market_config`.

---

## Documents in This Repository

| Document | Purpose |
| :--- | :--- |
| [PRD.md](./PRD.md) | System architecture (shared core + two agents), Receptionist & Procurement specs, data model, state machines, and **critical design choices ("The Hard Parts")** |
| [EXECUTION_PLAN.md](./EXECUTION_PLAN.md) | Phased delivery roadmap (Day 1 → Week 3 → Later), risk register, pilot success metrics, pre-production compliance gate, and open questions |

---

## 1. "If I Had to Deliver This Tomorrow"

> *Question from brief: "If you were asked to deliver this tomorrow, how would you do it? What would you be able to deliver, and what would you compromise?"*

In 24 hours, I would ship a **thin, reliable, single-garage slice in France** with a **human in the loop** on every irreversible action (financial spend and final calendar commitment). I would not attempt to fake full autonomy across two countries and four channels in one day.

### What Ships Tomorrow vs. What Is Intentionally Deferred

| Deliver Tomorrow (Day-1 Thin Slice) | Defer Intentionally |
| :--- | :--- |
| **Shared core:** Single TypeScript/NestJS service + PostgreSQL durable `inbox` / `outbox` + Baileys WhatsApp adapter on a dedicated test/pilot number | Multi-tenancy (one garage only) and second-market rollout (Tunisia via `market_config` in later rollout) |
| **Receptionist (WhatsApp text):** Answers from a curated knowledge base (hours, services, price ranges, directions), runs qualification questions, collects preferred slot, and hands off to a human with a structured summary | Live phone voice agent (telephony + STT/TTS) and automated calendar booking/conflict execution |
| **Procurement (WhatsApp-only):** Small admin UI to enter VIN, parts, and optimization goal -> posts job with `#code` to the key supplier WhatsApp group -> persists replies -> extracts quote lines with an LLM alongside raw text | Email supplier channel and supplier API integration (unless one API has trivial, documented auth/endpoints, still capped at read-only quote fetch) |
| **Quote comparison (basic):** Exact Cheapest and Fastest (for complete quotes), flagging missing/unknown tax or unit fields | Multi-supplier split optimization, cost-of-delay Balanced scoring, and automated FX conversion |
| **Approval & 1-click manual send:** Owner approves an immutable `basket_hash` in the Web UI (or signed link); system renders order template from approved data and owner clicks **Send** | Timed cancel window + automatic background order dispatch |
| **Fail-safe guardrails:** Unrouted message queue, abstain/handoff rules, and at-most-once order tracking | Full Tunisian Arabizi/dialect tuning (hand off when unsure until a real test set is collected) |

### What I Would Never Compromise On (Even on Day 1)

1. **Never ordering anything the owner did not explicitly approve** (bound to an immutable basket hash).
2. **Never sending an order twice** (outbox idempotency key + `UNKNOWN` reconciliation state instead of blind retries).
3. **Persisting every inbound message before processing it** (no lost customer messages or supplier quotes if extraction or a worker crashes).
4. **Abstain and hand off when unsure** rather than inventing a price, guessing a job ID, or misrouting a quote.

---

## 2. Core Architectural Bet

One modular monolith (**TypeScript / NestJS**), one **PostgreSQL** database, and one background **worker**. Both agents sit on top of a **shared core** (`ChannelMessage` adapters, durable `inbox`/`outbox`, `contacts`/`threads`, `market_config`, `opening_hours`, `audit_log`, and LLM extraction/classification boundaries). No unofficial WhatsApp library types ever leak past the adapter boundary, so migrating later to the official Meta WhatsApp Cloud API requires swapping an adapter, not rewriting business logic.
