# Product Requirements Document (PRD) — AI Receptionist & Procurement Agent

**Author:** Mohamed Ismail Zenati  
**Pilot Target:** One independent auto garage in **France** (`FR`). **Tunisia** (`TN`) is a second market behind `market_config`, not a second codebase. Activating it still needs a local number, suppliers, a language eval, and the compliance gate in [EXECUTION_PLAN.md](./EXECUTION_PLAN.md).

This document is the pilot product. The 24-hour slice is narrower, and is specified in [README.md](./README.md) and the execution plan.

---

## 1. Architecture & Shared Core

One modular service (**TypeScript / NestJS**), one **PostgreSQL** database, and one background **worker**. No microservices or distributed message brokers for a one-garage pilot.

Both agents are built on a **shared core** so messaging reliability, identity, timing, auditing, and channel migration are solved once:

- **Shared Core Modules:** Channel Adapters (`ChannelMessage` contract), Durable `inbox` & `outbox`, `contacts` & `threads`, `market_config`, `opening_hours` & business-time timers, `LLM Gateway` (schema-validated classification/extraction/drafting), `handoffs`, and immutable `audit_log`.
- **Agent Modules:** `Receptionist` (KB Q&A, qualification, resource-level booking) and `Procurement` (RFQ dispatch, quote normalization, basket optimizer, approval & order state machine).

```mermaid
flowchart LR
    WA["WhatsApp Adapter (Baileys / Cloud API)"] -->|"ChannelMessage"| IN["Durable Inbox (Postgres)"]
    EM["Email Adapter"] -->|"ChannelMessage"| IN
    API["Supplier API Adapter"] -->|"Raw API payload"| IN
    PH["Missed call / voicemail transcript"] -->|"ChannelMessage"| IN

    IN --> RT["Deterministic Message Router"]
    RT --> CORE["Shared Core (Contacts, Threads, market_config, Opening Hours, Audit)"]
    CORE --> REC["Receptionist State Machine & Booking Engine"]
    CORE --> PROC["Procurement State Machine & Basket Optimizer"]

    LLM["LLM Gateway (Intent, Schema Extraction, Drafts Only)"] -.->|"Typed JSON + Raw Span"| REC
    LLM -.->|"Typed JSON + Raw Span"| PROC

    REC --> OUT["Durable Outbox (Idempotency Keys)"]
    PROC --> OUT
    OUT --> WA
    OUT --> EM
    OUT --> API
```

Supplier API bodies and voicemail transcripts enter the same inbox as chat messages, raw, before any normalization. Opt-in is checked before an outbound WhatsApp follow-up; it is not a property of the inbound transcript. The router uses the thread, not a keyword: a supplier thread goes to Procurement, a customer thread goes to the Receptionist, and `"OK"` / `"STOP"` are read only from an allowlisted owner. A customer who happens to type a job code does not create a quote.

### Three Non-Negotiable Architectural Rules

1. **The LLM only does language work:** classify intent, extract structured fields with raw text spans, and draft replies. It **never** computes totals, selects winning baskets, authorizes financial spend, translates a price into another language, or writes free-text order payloads.
2. **Everything that changes the outside world goes through the `outbox` with an idempotency key:** outbound messages, booking confirmations, and supplier orders are persisted transactionally before any network call. The worker claims rows with `FOR UPDATE SKIP LOCKED`, so a restart or a second worker cannot process the same row twice.
3. **No WhatsApp library types leave the adapter:** the core only ever sees a normalized `ChannelMessage` (`channel`, `external_id`, `thread_id`, `sender`, `text`, `quoted_message_id`, `media_refs`, `raw_ref`, `timestamp`). An API quote is the same shape: `raw_ref` points at the original body, and parsed fields are written only after that raw row exists. Migrating from an unofficial library to the official Meta WhatsApp Cloud API means implementing a new adapter, not rewriting business logic.

### Explicit Multi-Market Configuration (`market_config`)

The pilot launches with **one garage in France**. Tunisia is in the same configuration shape so the second market is not a fork. Turning it on is still a launch, not a config flip.

| Field | France (`FR` — Pilot Launch) | Tunisia (`TN` — Configured, Not Live) |
| :--- | :--- | :--- |
| **Currency & FX Policy** | `EUR` | `TND`. Cross-currency comparison is blocked unless a rate is stored on the basket (rate, time, source). The rate is not refetched at send time. |
| **Tax / VAT Treatment** | Configurable `tax_regime`. `vat_recoverable` is false until the garage confirms it. | Same fields. Informal quotes with no VAT invoice stay `tax_status=unknown` and are not auto-ranked. |
| **Timezone & Calendar** | `Europe/Paris`, FR public holidays, garage and supplier opening and lunch hours | `Africa/Tunis`, TN public holidays, garage and supplier opening and lunch hours |
| **Languages** | `fr` (full replies). `en` (optional: canned handoff, plus a fact template only when one is entered). | `fr` (full replies at rollout). `ar` and Tunisian Arabizi stay on handoff until an eval set passes. `en` uses the same optional handoff/template rule. |
| **Messaging & Telephony** | Dedicated FR WhatsApp number; local call forwarding | Dedicated TN WhatsApp number; local call forwarding. Not provisioned for the pilot. |
| **Privacy & Retention** | GDPR retention and processing rules | Tunisian Organic Law 2004-63, including cross-border transfer authorization, before any TN personal data is processed. See the execution plan. |

### Language Policy

Reply and template languages are configurable per garage within the market's approved locales, not hard-coded inside prompts. The receptionist identifies the customer's language where possible, replies only within approved KB or template coverage, and hands off whenever it cannot reliably understand or respond.

- **French** is the only full reply language in the pilot. Hours, services, price ranges, and directions come from the French knowledge base. Missing KB content is a handoff, not a generated answer.
- **English** is a real inbound language in both markets (tourists and expats in France, some business messages in Tunisia). It is not a second knowledge base, and the pilot does not run the qualification dialogue in English. If a pre-approved template exists for a structured fact (hours, address), send that and hand the thread to a human if the customer asked for anything else. Otherwise send one canned French/English handoff and hand off. Price ranges and promises are never machine-translated.
- **Arabic and Arabizi** are Tunisia locales in configuration. They remain on the handoff path until a labeled eval set shows that classification and drafts are good enough. Adding the locale to config does not enable them.
- **Any other language:** one canned handoff in the market fallback pair (`fr`+`en` in France, `fr`+`ar` in Tunisia), no prices and no qualification loop.

---

## 2. Receptionist PRD

### Channels
- **WhatsApp (pilot primary):** Inbound customer text, and later voice notes and photos. Day 1 is text. A voice note that arrives before transcription exists is stored and handed to a human.
- **Phone (pilot path):** A live AI voice agent is out of the initial pilot (latency, French and Tunisian telephony, dialect risk). Inbound calls forward to a human. The garage's public number is not pointed at that forward until the launch gate in the execution plan is signed. Missed calls and voicemails are transcribed only where notice requirements are met, then queued for callback. An automated WhatsApp follow-up is sent only when that caller already has WhatsApp opt-in on file.

### Core Flows
1. **FAQ and pricing ranges:** Opening hours, services, indicative price ranges, and directions come only from `knowledge_base` and `service_catalog`. If the answer is not there, the bot abstains and hands off. It does not invent a price or a promise, and it does not translate a price into English.
2. **Qualification:** Captures vehicle (`make`, `model`, `year` or `plate`), `problem`, `urgency` (is the car drivable?), customer `name`, and `preferred_time`. The preferred time is a request. It is not a booking until the booking flow below is live.
3. **Booking, moving, and cancelling (after Day 1):**
   - **Resource-level availability:** Service bays or technicians, and service durations. Not a daily counter.
   - **Concurrency control:** Bookings commit under a PostgreSQL exclusion constraint, `EXCLUDE USING gist (resource_id WITH =, slot_range WITH &&)` on `tstzrange` with `btree_gist`. The constraint is partial: only `held` and `confirmed` rows participate. When a hold expires, its status becomes `expired` and it leaves the index. A hold that stayed in the index would block the bay after it was dead.
   - **Temporary holds:** Unconfirmed slots are `held` and expire through the same persisted timers as the rest of the system.
   - **Move / cancel verification:** Phone number plus short booking reference, or a view-link that opens a confirm page. GET does not move or cancel anything. Phone number alone is rejected. Failed verification hands off.
4. **Voice notes and photos:** Once transcription is on, a voice note is turned into text, processed as text, and repeated back to the customer before any booking is created or changed. Photos are stored on the thread for the mechanic. The bot does not diagnose from an image.

### Abstain, Handoff, and Silence
- **Hand off immediately when:** safety-critical symptoms (brakes, smoke, warning lights, accident), a request for a firm diagnosis or a binding quote, an angry or complaint tone, a warranty or payment dispute, an out-of-scope service, two failed understanding attempts, an explicit request for a human, low classifier confidence, or a language that has no approved reply (see the language policy).
- **Handoff payload:** `who`, `vehicle`, `problem` and urgency, what the bot already answered, and the unresolved question.
- **Stay silent when:** a staff member has already replied in the thread (mute for a configurable cooldown), the message is not a garage request, or it is after hours and one acknowledgement has already been sent. The request is queued for the next opening.

### Privacy and Data Minimization
Store operational customer data only (`name`, `phone`, vehicle or plate, booking and conversation records) with a retention limit. Supplier RFQs carry the job code, VIN, and parts. They do not carry the customer name or phone. Legal launch gates (GDPR, Tunisian Organic Law 2004-63, call-recording notice, WhatsApp opt-in) are in [EXECUTION_PLAN.md](./EXECUTION_PLAN.md).

---

## 3. Procurement (Sourcing) PRD

### End-to-End Flow
1. **Job creation:** Owner enters `VIN`, parts (`quantity`, `quality_tier` OEM or aftermarket, substitution allowed), `goal` (`cheapest`, `fastest`, `balanced`), and an optional deadline. The goal is stored from day one. It does not auto-select a basket until the ranking rules in §4.2 and §4.6 are in place; until then the owner ticks lines.
2. **RFQ dispatch:** The system generates a short job code (for example `#A7`) and sends quote requests through the `outbox`: the key supplier WhatsApp group (`supplier_thread`), then email suppliers, then a supplier API when that adapter exists. The code stays unique among jobs that are still open or still named in the unrouted queue. The RFQ body is the code, the VIN, and the parts. No customer name or phone.
3. **Capture and extraction:** Every reply is stored raw in `inbox`, routed deterministically or quarantined as `unrouted`, then parsed into schema-validated `quote_lines` tied to the source span.
4. **Normalization and optimization:** Comparable quotes are normalized for pack quantity, tax, currency, delivery fee, minimum order, and business-hours lead time. The optimizer builds complete baskets for the goals that are actually available. `balanced` is absent unless `daily_delay_cost` is set.
5. **Immutable approval:** The owner sees the parsed table next to the original text and confirms one immutable `basket_version` (`basket_hash`). Confirmation is a button in an authenticated admin session. A later view-link opens that same screen; it is not a second way to approve, and opening it does not approve. Details in §4.3.
6. **Order dispatch:**
   - *Day 1:* The system fills the order text from the approved `basket_version`. The owner clicks **Send** in the same session. The worker does not send on its own. If the send is not acknowledged, the order is `UNKNOWN` and is not retried.
   - *Target:* Approval starts an `N`-minute cancel window counted in real time. When the window has elapsed and the supplier is inside opening hours, the worker re-checks `valid_until`, re-checks live stock and price for API-backed lines only, dispatches at most once through the `outbox`, and waits for supplier acknowledgement.

### Procurement Job State Machine

Illegal transitions are rejected at the database and service boundary. Per-supplier progress lives on `orders` rows. The job stays in `ordering` until every order row is `confirmed` or `needs_human`. A late quote never edits the approved version: it is stored as the next draft, and the job state does not leave `approved` or `awaiting_approval` because of it.

```mermaid
stateDiagram-v2
    [*] --> draft
    draft --> requesting: Owner submits RFQ
    requesting --> collecting: RFQs queued in outbox
    requesting --> needs_human: RFQ retries exhausted
    collecting --> comparing: Quote arrives or wait timer fires
    comparing --> awaiting_approval: A quote is ready to show
    comparing --> needs_human: Nothing arrived to show
    awaiting_approval --> approved: Owner confirms this basket_hash
    awaiting_approval --> awaiting_approval: Late quote saved as next draft
    approved --> approved: Later quote saved as next draft
    approved --> ordering: Owner sends, or window ended and quote still valid
    approved --> needs_human: Unattended send blocked, quote expired
    approved --> cancelled: Owner cancels or allowlisted STOP
    ordering --> confirmed: Supplier acknowledges
    ordering --> needs_human: API stock or price changed, or delivery UNKNOWN
    needs_human --> awaiting_approval: Price or stock changed, needs a new hash
    needs_human --> ordering: Owner explicitly sends this hash
    needs_human --> confirmed: Owner confirms the supplier already has the order
    needs_human --> collecting: Owner assigns an unrouted message
    needs_human --> comparing: Owner corrects extracted fields
    needs_human --> cancelled: Owner closes the job
    confirmed --> [*]
    cancelled --> [*]
```

### Core Data Model

- **Shared and configuration:** `garages`, `market_config`, `opening_hours_and_holidays`, `service_catalog`, `knowledge_base` (locale on each entry, so an English template is a row, not a prompt), `contacts` (customers, suppliers, `is_verified_owner` allowlisted WhatsApp JID, `whatsapp_opt_in`), `threads`, `messages`, `timers` (Postgres-backed `fire_at`), `audit_log`.
- **Messages:** Inbound uniqueness is `(channel, external_id)`. Outbound uniqueness is the idempotency key. Both are partial unique indexes so the other direction can leave the column empty.
- **Receptionist:** `booking_resources`, `vehicles`, `bookings` (`tstzrange`, partial exclusion constraint, `booking_ref`, status `held` / `confirmed` / `expired` / `cancelled`), `handoffs`. Media (voice notes, photos) stored outside the row as `media_refs`.
- **Procurement:** `jobs`, `job_lines`, `quote_requests`, `quotes` and `quote_lines` (raw span, parsed fields, `tax_status`, validation status, `source` = `extractor` or `owner`), `basket_versions` (canonical JSON + SHA-256 `basket_hash`), `approvals` (bound to `basket_hash`, actor, time, token id when a view-link was used, status `current` or `superseded`), `orders` (`UNKNOWN` included, `dispatch_attempt`, `order_idempotency_key`).

An owner correction of a parsed price or unit inserts a new `quote_lines` revision with `source=owner`. It does not overwrite the extracted span. The basket hashes the revision the owner actually confirmed.

---

## 4. "The Hard Parts": Critical Choices & Reasoning

### 4.1 Message Routing (`#code`, quoted replies, `"OK"`, `"STOP"`)
- **Chose:** On a supplier thread only, layered deterministic matching. First match wins. A customer thread never creates a quote, even if the text contains a job code.
  1. `quoted_message_id` mapped to the exact outbound RFQ.
  2. Explicit job code (`#A7`) in the text.
  3. The VIN of exactly one open job with that supplier.
  4. That supplier has exactly one open job.
  5. Otherwise `unrouted`.
- **Part names are not a routing key.** Two open jobs can both need brake pads. A part word that happens to match one line is still a guess.
- **Unknown group senders** do not create quotes. If the JID is not a known supplier contact, the message is quarantined.
- **When nothing matches, or more than one job matches:** do not mutate a quote or a job. The message stays in the unrouted queue and the owner gets one notification naming the candidate jobs. At onboarding, ask the key supplier to use WhatsApp quote-reply. The queue still works when they do not.
- **Owner `"OK"` and `"STOP"`:**
  - **Spend fails closed.** `"OK"` never authorizes an order. If the sender is an allowlisted owner JID and exactly one basket is waiting, reply with a pointer to it (the admin job on day 1; the view-link once that exists). If several are waiting, ask which code and change nothing.
  - **Pause fails safe.** `"STOP"` is honored only from an allowlisted owner JID. `is_verified_owner` is set at onboarding; it is not inferred from the message. One matching unsent order, or an order still inside its cancel window, is paused. If several match, pause all of them and ask which to keep paused. `"STOP"` does not recall a message that may already have left. An order already in `UNKNOWN` stays `UNKNOWN`, and the owner is told to check with the supplier. `"STOP"` from any other sender, including inside the supplier group, is ignored.
- **Rejected:** Asking an LLM which job a message belongs to. A plausible job id is worse than a quarantine.

### 4.2 Comparing Quotes Fairly
- **Chose:** Schema extraction into `quote_lines`: `part`, `brand`, `quality_tier`, `quantity_basis` (`unit` / `pair` / `set` and `units_per_pack`), `unit_price`, `currency`, `tax_status` (`included` / `excluded` / `unknown` plus `tax_rate` when known), `delivery_fee`, `minimum_order`, `lead_time`, `valid_until`, and `raw_text_span`.
- **The number that rankings use is Total Payable:** the cash the garage pays.
  - Order whole packs. If the job needs 3 and the pack is 2, the line is 2 packs, and the spare unit is shown.
  - Add each supplier's delivery fee once. The optimizer treats a basket under that supplier's minimum order as ineligible and does not top it up. The owner can still select those lines by hand; the order text then shows the shortfall.
  - If tax is `excluded` and the rate is known, add the tax. If tax is `included`, the quoted total is already payable. If status or rate is `unknown`, the line is shown and excluded from automatic ranking.
  - **Cheapest** minimizes Total Payable. It minimizes **Net Economic Cost** (ex-VAT) only when `vat_recoverable` is explicitly true for that market and the rate is known. Both figures are shown when both exist. VAT recoverability is never assumed from the country.
  - A line in another currency is excluded from ranking unless the basket stores an FX rate, the time it was fixed, and the source. Nothing refetches that rate at send time, so an approved total cannot move because the market moved. If selected lines are still in more than one currency and no rate is stored, there is no combined total: the order lists each line in its own currency.
- **Quality tiers:** OEM and aftermarket are not mixed in one ranking unless that job line allows substitution.
- **Confidence:** Do not trust an LLM's self-reported confidence. Reject malformed prices and units in schema validation, and show the original span next to every number. Ambiguous price, unit, tax, or availability stays `unknown` until the owner saves a correction revision.
- **Rejected:** Letting the model name a cheapest winner, or sorting the raw numbers as printed.

### 4.3 Approval Integrity and Supplier API Freshness
- **Chose:** Each candidate basket is an immutable `basket_version`. `basket_hash` is SHA-256 over canonical JSON (sorted keys, no insignificant whitespace) of the commercial inputs: supplier ids, SKUs, quantities, unit prices, currency, tax fields, delivery fees, whether the minimum order was met, `valid_until`, and, only when a conversion was used, the FX rate and the time it was fixed. Totals on screen are recomputed from that payload in code. The hash does not cover model prose.
  - **Who can approve.** An explicit confirm action after the basket is visible. Day 1 path: one owner account over HTTPS, password stored as a hash, HttpOnly SameSite=Lax session cookie, no public signup. Later path: a short-lived, single-use view-link issued only to the authorized owner, whose HMAC is computed with a server-side secret and bound to that `basket_hash`, the owner actor, and an expiry. GET only renders the page. WhatsApp and email clients prefetch URLs, so GET must not approve, send, or write state. The token is invalidated immediately after confirm, cancel, or expiry, and is restricted to the authorized owner (see the stolen-phone residual risk in [EXECUTION_PLAN.md](./EXECUTION_PLAN.md)). The approval row stores actor, time, channel, and token id. A line still marked `unknown` can be included only by that explicit click, and the order text copies the raw span for that field instead of printing a computed total.
  - WhatsApp text is neither path. `"OK"` may be answered with a pointer to the pending basket. It is not the confirm action.
  - The outbound order is rendered from the approved `basket_version`. Nothing is generated by the model at send time.
  - A cheaper or later quote after approval is the next draft and a notification of the delta. It does not replace the approved version. Sending the new one requires a new confirm of a new hash. If a price or stock change moves the job back to `awaiting_approval`, the previous approval is marked `superseded`. The sender accepts only an approval that is still current for that hash.
  - **Missing or expired `valid_until`:** the unattended worker does not send, including when it waited overnight for the supplier to open. It moves the job to `needs_human`. An explicit Send is still allowed, and the audit row records that the owner saw the missing or expired validity.
  - **API freshness applies only to API-backed lines,** and only once that adapter exists. Immediately before dispatch, re-query stock and price. If stock is gone or the price moved, abort, move to `needs_human`, and send nothing. WhatsApp and email cannot be re-quoted in silence. We send the approved payload. A supplier counter-offer becomes the next draft.
  - **Idempotency:** `order_idempotency_key = (order, basket_hash, supplier_id, dispatch_attempt)`. Automatic retries reuse the same attempt. `dispatch_attempt` starts at 1 and increments only when the owner, after `UNKNOWN`, says the supplier did not receive the order and authorizes another send. A key of `(basket_hash, supplier_id)` alone would make that second send impossible, or would force someone to bypass the key.
- **Rejected:** Mutable baskets, auto-switching to a cheaper quote the owner never saw, GET-to-approve links, and free-text WhatsApp as a spending control.

### 4.4 Timing in the Real World
- **Chose:** Garage hours and each supplier's hours (open, lunch, holidays) are data, with IANA timezones (`Europe/Paris`, `Africa/Tunis`). Timers are rows in PostgreSQL. `fire_at` is computed with a real timezone database, not a fixed UTC offset, so the Europe/Paris DST change does not move a deadline by an hour.
  - **Quote collection** counts `N` business hours on that supplier's schedule. Lunch and other closed periods do not count. A wall-clock cap stops a bad hours record from waiting forever. On expiry, partial results are shown as incomplete, with the suppliers who did not answer.
  - **Cancel window** counts real time from approval. Dispatch happens after the window and only inside supplier opening hours. An approval at 23:00 waits until the next opening, then checks `valid_until` again.
  - **Messaging windows:** store `last_inbound_at` per contact. Adapters expose `canSendFreeform(contact)`. The unofficial adapter does not enforce Meta's 24-hour rule. The Cloud API adapter uses it and switches to an approved template outside the window. The core does not grow a special case when the adapter changes.
- **Rejected:** In-memory timers, cron that assumes the process never restarts, and a single wall-clock timeout that ignores lunch and weekly closed days.

### 4.5 Reliability of the Unofficial Channel, and the Cloud API Migration
- **Chose:** Run the unofficial library (Baileys or equivalent) on a **dedicated pilot number**, never the garage's main customer line. Low volume, no cold bulk messaging, and an explicit owner acknowledgement of ban risk under WhatsApp's terms.
- **Detection:** socket state, a periodic self-ping, an alert when inbound traffic is missing during hours we expect to be busy, and outbound delivery acks.
- **What is durable:** every inbound message the adapter accepts is written to `inbox` before handling, deduplicated on `(channel, external_id)`, with the raw payload kept so extraction can be replayed. This is not a claim that a dropped session loses nothing. Messages that never reach the process are gone unless the library can still return them.
- **Reconnect:** before treating a collection window as complete, pull the recent supplier-thread history the library can still return, and dedupe it through the same inbox.
- **Orders are at most once.** An RFQ uses idempotency key `(rfq, job_id, supplier_id)`. A send that never left may be retried on that key; a duplicate ask is an annoyance. Orders never use this key. If the process dies mid-order and delivery cannot be verified, the order becomes `UNKNOWN`, nothing is retried automatically, the owner is alerted out of band (email or SMS), and a human reconciles using `#ORD-...`. The next `dispatch_attempt` requires an explicit owner authorization.
- **Fallback:** alert the owner, move suppliers who have email onto email, and pause the affected jobs.
- **Groups misbehave.** Unknown participants do not match as the supplier (§4.1). A membership change or a history gap on the supplier thread pauses the job and alerts the owner instead of closing the collection window.
- **Cloud API migration:** Meta's current Groups API documentation limits a group to 8 participants, requires an Official Business Account, and adds members by invite link. Those limits get re-checked at migration time; they are not a reason to block the pilot, and they are a reason not to promise that today's supplier group moves over as-is. If the entity is eligible and the supplier will join, create a new API-managed group. Otherwise use 1:1 `supplier_thread`s. The core talks to `supplier_thread` through `ChannelMessage` either way.
- **Rejected:** Library types in domain code, and waiting for OBA approval before the pilot can send a message.

### 4.6 The Optimization Layer
- **Chose:** Deterministic search in code. The LLM does not pick the basket.
- **Search bound:** Complete baskets grow exponentially with the number of parts. This pilot expects a handful of offers per part, so the search can enumerate them with pruning (quality tier, minimum order, deadline, unknown fields). Above 12 lines, or above 4 offers on any line, the search keeps single-supplier baskets and splits across at most two suppliers, stops at a time cap, and labels the result as the best found within the cap.
- **Rules that keep the ranking honest:**
  - Only baskets that cover every requested part are ranked. Partial quotes stay visible and unlabeled as winners.
  - Evaluate one supplier and a split. Delivery fees and minimum orders apply per supplier, as in §4.2.
  - **Ready time** is the latest arrival among the parts in the basket (`max`, in business time on the relevant supplier calendars). It is not the sum of lead times.
- **Modes:**
  - **Cheapest:** minimum Total Payable, or Net Economic Cost when §4.2 says so. Baskets past the job deadline are excluded. If that removes every basket, say so and let the owner decide. Do not quietly drop the deadline.
  - **Fastest:** minimum ready time. A tie uses the same cost figure as Cheapest.
  - **Balanced:** minimize `landed_cost + (delay_days * daily_delay_cost)`. `landed_cost` is the same figure Cheapest uses, converted into the garage currency with the rate stored on the basket when a conversion was required. `delay_days` is the extra business days of this basket's ready time past the fastest complete basket. `daily_delay_cost` is a garage-entered amount in that same currency: what a day of bay time is worth to this shop. If it is unset, Balanced is not offered and no default is invented.
- **What the owner sees:** the available winners side by side, the cost delta in the market currency, the ready-time delta in business time, the single-supplier versus split breakdown, and a visible flag when a figure uses an owner correction or a stored FX rate.
- **Rejected:** A weighted score the owner cannot recompute, a model-chosen basket, and any default or per-hour delay cost the garage did not enter.

### 4.7 Receptionist Choices
- **Chose:** Knowledge-base answers, explicit abstain and handoff, a canned handoff for English (fact templates only when entered), and phone forwarding with voicemail callback in the pilot.
- **Rejected:** Free-form prices or promises, LLM translation of prices, and a live voice agent in the first pilot. Telephony setup, latency, and dialect error rate are the reasons.
