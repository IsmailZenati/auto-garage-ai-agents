# Otospex Systems-Design Trial — AI Receptionist & Procurement Agent

**Author:** Mohamed Ismail Zenati  
**Scope:** One-garage pilot in **France** (initial launch market). **Tunisia** is a second market behind `market_config`, not a second codebase. Turning it on still needs a local number, suppliers, a language eval, and the Tunisia compliance gate.

---

## Documents in This Repository

| Document | Purpose |
| :--- | :--- |
| [PRD.md](./PRD.md) | System architecture (shared core + two agents), Receptionist & Procurement specs, data model, state machines, and **critical design choices ("The Hard Parts")** |
| [EXECUTION_PLAN.md](./EXECUTION_PLAN.md) | Delivery sequence (24-hour slice, then the pilot, then later), risk register, pilot success metrics, pre-production compliance gate, and open questions |

---

## 1. "If I Had to Deliver This Tomorrow"

> *Question from brief: "If you were asked to deliver this tomorrow, how would you do it? What would you be able to deliver, and what would you compromise?"*

In 24 hours, I would ship a **thin, controlled single-garage demonstrator in France** on a dedicated test number, with a **human in the loop** on every irreversible action (not a production-hardened launch). I would not attempt to fake full autonomy across two countries and four channels in one day.

### What Ships Tomorrow vs. What Is Intentionally Deferred

| Deliver Tomorrow (Day-1 Thin Slice) | Defer Intentionally |
| :--- | :--- |
| **Shared core:** One TypeScript/NestJS service, PostgreSQL `inbox` / `outbox`, one worker, Baileys on a dedicated test number. Every inbound message is stored before it is handled. | Multi-tenancy, and any Tunisia traffic |
| **Receptionist (French WhatsApp text):** Answers hours, services, price ranges, and directions from a curated French knowledge base; runs the qualification questions; sends the owner a structured handoff. A voice note is stored and handed to a human, not transcribed. An English message gets a canned French/English handoff. A fact template (hours, address) is used only when that string has been entered. Prices are never translated. | Live phone agent, voice-note transcription, and any calendar write |
| **Procurement (one WhatsApp supplier):** Authenticated admin page. Record VIN, parts, and goal; post an RFQ with `#code` to one supplier group; store the reply raw and show it beside the extraction. The owner ticks the lines that will be ordered. | Email suppliers, supplier APIs, and automatic basket ranking |
| **Explicit send:** Those lines are frozen as a `basket_hash`. The owner clicks **Send** once, in that same logged-in page. If delivery is not acknowledged, the order is marked `UNKNOWN` and is not retried. | Signed view-links, the timed cancel window, and unattended dispatch |
| **Fail-safe guardrails:** Unrouted queue, abstain/handoff, and no spend from a WhatsApp keyword | Arabic and Arabizi replies (handoff until an eval set exists), an automatic FX feed, and Balanced mode |

Automatic ranking and approval links are out of the 24-hour slice on purpose. A ranking over quotes whose tax or pack size is still unknown picks a false "cheapest", and a link that approves when opened can spend money if a chat client prefetches the URL. Day 1 proves persistence, routing, and an explicit human send.

### What I Would Never Compromise On (Even on Day 1)

1. **Never ordering anything the owner did not explicitly approve** (bound to an immutable basket hash). Opening a URL or replying `"OK"` is not approval.
2. **Never sending an order twice** (outbox idempotency; an `UNKNOWN` outcome is not retried). Until the owner-facing reconciliation screen exists, the system has no second send at all. After that, a new `dispatch_attempt` requires an explicit owner authorization.
3. **Persisting every inbound message that reached the adapter, before processing it.** A crash during extraction must not drop a quote. A ban can still lose a message that never reached the process; the PRD covers reconnect and catch-up.
4. **Abstain and hand off when unsure** rather than inventing a price, guessing a job ID, translating a price into English, or misrouting a quote.

---

## 2. Core Architectural Bet

One modular monolith (**TypeScript / NestJS**), one **PostgreSQL** database, and one background **worker**. Both agents sit on top of a **shared core** (`ChannelMessage` adapters, durable `inbox`/`outbox`, `contacts`/`threads`, `market_config`, `opening_hours`, `audit_log`, and LLM extraction/classification boundaries). No unofficial WhatsApp library types ever leak past the adapter boundary, so migrating later to the official Meta WhatsApp Cloud API requires swapping an adapter, not rewriting business logic.
