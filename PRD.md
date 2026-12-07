# Product Requirements Document (PRD) — AI Receptionist & Procurement Agent

**Author:** Mohamed Ismail Zenati  
**Pilot Target:** Single independent auto garage in **France** (`FR`), architected from day one to support **Tunisia** (`TN`) via explicit market configuration.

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
    API["Supplier API Adapter"] -->|"Normalized Quote"| IN
    PH["Phone / Voicemail (Call Forward + STT)"] -->|"Opt-in Check / Callback Queue"| IN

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

### Three Non-Negotiable Architectural Rules

1. **The LLM only does language work:** classify intent, extract structured fields with raw text spans, and draft replies. It **never** computes totals, selects winning baskets, authorizes financial spend, or writes free-text order payloads.
2. **Everything that changes the outside world goes through the `outbox` with an idempotency key:** outbound messages, booking confirmations, and supplier orders are persisted transactionally before any network call.
3. **No WhatsApp library types leave the adapter:** the core only ever sees a normalized `ChannelMessage` (`channel`, `external_id`, `thread_id`, `sender`, `text`, `quoted_message_id`, `media_refs`, `timestamp`). Migrating from an unofficial library to the official Meta WhatsApp Cloud API means implementing a new adapter—not rewriting business logic.

### Explicit Multi-Market Configuration (`market_config`)

Although the pilot launches with **one garage in France**, supporting the owner's **Tunisia** market is designed into `market_config` from day one so adding Tunisia requires configuration, not a rewrite:

| Field | France (`FR` — Pilot Launch) | Tunisia (`TN` — Supported by Config) |
| :--- | :--- | :--- |
| **Currency & FX Policy** | `EUR` | `TND` (cross-currency comparison blocked unless explicit garage FX rule is configured) |
| **Tax / VAT Treatment** | Configurable `tax_regime` + confirmed `vat_recoverable` flag (never assumed) | Configurable `tax_regime` + confirmed `vat_recoverable` flag (handles TTC vs. HT / informal quotes) |
| **Timezone & Calendar** | `Europe/Paris`, FR public holidays, garage & supplier opening/lunch hours | `Africa/Tunis`, TN public holidays, garage & supplier opening/lunch hours |
| **Languages** | French (`fr`) | French (`fr`), Arabic (`ar`), Tunisian dialect in Latin script (Arabizi) |
| **Messaging & Telephony** | Dedicated FR WhatsApp number; local call forwarding | Dedicated TN WhatsApp number; local call forwarding |
| **Privacy & Retention** | GDPR retention & processing rules | Tunisian Organic Law 2004-63 retention & INPDP formality gate |

---

## 2. Receptionist PRD

### Channels
- **WhatsApp (Pilot Primary):** Handles inbound customer text, voice notes, and photos.
- **Phone (Pilot Pragmatic Path):** Live AI voice agents are **excluded from the initial pilot** due to latency, French/Tunisian telephony provisioning, and mixed-dialect risk. In the pilot, inbound phone calls forward to a human; missed calls and voicemails are transcribed (only where legally permitted and with notice) and queued for human callback. An automated WhatsApp follow-up is sent **only** if the caller has provided explicit WhatsApp opt-in.

### Core Flows
1. **FAQ & Pricing Ranges:** Answers opening hours, services offered, indicative price ranges, and directions strictly from a curated `knowledge_base` and `service_catalog`. If the answer is not in the KB, the bot abstains and hands off—it never invents a price or promise.
2. **Qualification:** Captures vehicle (`make`, `model`, `year` or `plate`), `problem` description, `urgency` (is the car drivable?), customer `name`, and `preferred_time`.
3. **Booking, Moving & Cancelling (Post-Day-1 / Week 1):**
   - **Resource-level availability:** Models concrete shop resources (service bays / technicians) and service durations rather than a naive daily counter.
   - **Concurrency control:** Bookings are created transactionally using a PostgreSQL range exclusion constraint (`EXCLUDE USING gist (resource_id WITH =, slot_range WITH &&)` with `tstzrange` and `btree_gist`) so overlapping appointments on the same resource are impossible at the database level.
   - **Temporary holds:** Unconfirmed slots enter a short-lived `pending_confirmation` hold that expires automatically if the customer does not confirm.
   - **Move / cancel verification:** Requires **phone number + short booking reference** (or a signed verification link)—never phone number alone. Failed verification hands off to a human.
4. **Voice Notes & Photos:** WhatsApp voice notes are transcribed, processed as text, and **repeated back to the customer for confirmation** before creating or modifying any booking. Car photos are persisted to the thread for the mechanic; the bot does not diagnose visual damage.

### Abstain, Handoff & Silence Policy
- **Hand off immediately when:** safety-critical symptoms (brakes, smoke, warning lights, accident), request for a firm diagnosis or binding quote, angry/complaint tone, warranty or payment dispute, out-of-scope service, two consecutive failed understanding attempts, explicit request for a human, or low classifier confidence.
- **Handoff payload:** Always includes a structured summary (`who`, `vehicle`, `problem/urgency`, `what the bot already answered`, `unresolved question`).
- **Stay silent when:** a human staff member has already replied in the thread (bot mutes itself for a configurable cooldown window), the message is non-garage chatter/spam, or it is after hours and the system has already sent one concise acknowledgement + queued the request for morning.

### Privacy & Data Minimization
Store only operational customer data (`name`, `phone`, `vehicle/plate`, booking & conversation records) with configurable retention limits. Full legal/regulatory launch dependencies (GDPR, Tunisian Organic Law 2004-63 / INPDP, call recording notices, WhatsApp opt-in) are tracked as mandatory pre-production gates in [EXECUTION_PLAN.md](./EXECUTION_PLAN.md).

---

## 3. Procurement (Sourcing) PRD

### End-to-End Flow
1. **Job Creation:** Owner enters `VIN`, requested parts (`quantity`, `quality_tier`: OEM or aftermarket, substitution allowed flag), `goal` (`cheapest`, `fastest`, `balanced`), and optional `deadline`.
2. **Multi-Channel RFQ Dispatch:** System generates a short job code (e.g., `#A7`) and sends quote requests via `outbox` across configured channels: key supplier WhatsApp group (`supplier_thread`), email suppliers, and supplier pricing/availability APIs.
3. **Capture & Extraction:** Every reply is stored raw in `inbox`, deterministically routed to a job (or quarantined to `unrouted`), and parsed into schema-validated `quote_lines` linked to the exact source text span.
4. **Normalization & Optimization:** Quotes are normalized for pack quantity, tax basis, currency, delivery fee, minimum order, and business-hours lead time. The optimizer constructs candidate complete baskets for `cheapest`, `fastest`, and `balanced`.
5. **Immutable Approval:** Owner inspects the side-by-side comparison (parsed table next to original supplier text) and approves one immutable `basket_version` (`basket_hash`) via the **Web UI or a signed, basket-specific approval link**.
6. **Order Dispatch & Confirmation:**
   - *Day-1 slice:* System drafts the deterministic order template from the approved `basket_version`; owner sends with one click.
   - *Target flow:* Approval starts an `N`-minute cancel window. Once the window expires *and* the supplier is within opening hours, the worker re-validates any API supplier's live stock/price, dispatches the order at-most-once via `outbox`, and tracks supplier acknowledgement.

### Procurement Job State Machine

Transitions are enforced at the database/service boundary—illegal state jumps are rejected.

```mermaid
stateDiagram-v2
    [*] --> draft
    draft --> requesting: Owner submits RFQ
    requesting --> collecting: RFQs queued in outbox
    collecting --> comparing: Quotes arrive or wait timer fires
    comparing --> awaiting_approval: Candidate baskets built
    awaiting_approval --> approved: Owner approves basket_hash via UI or signed link
    awaiting_approval --> comparing: Late quote creates draft n+1
    approved --> ordering: Cancel window expires inside supplier hours
    approved --> cancelled: Owner cancels or STOP command
    ordering --> confirmed: Supplier acknowledges order
    ordering --> needs_human: API stock or price changed or order UNKNOWN
    collecting --> needs_human: Zero usable quotes or unrouted ambiguity
    awaiting_approval --> needs_human: Quote validity expired
    confirmed --> [*]
    cancelled --> [*]
```

### Core Data Model

- **Shared & Configuration:** `garages`, `market_config`, `opening_hours_and_holidays`, `service_catalog`, `knowledge_base`, `contacts` (customers, suppliers, `is_verified_owner`, `whatsapp_opt_in`), `threads`, `messages` (`inbox` / `outbox` with unique `external_id` and `idempotency_key`), `timers` (Postgres-backed), `audit_log`.
- **Receptionist:** `booking_resources` (service bays / technicians), `vehicles`, `bookings` (`tstzrange` exclusion constraint, `booking_ref`, status including `pending_confirmation`), `handoffs`.
- **Procurement:** `jobs`, `job_lines`, `quote_requests`, `quotes` & `quote_lines` (raw text span, parsed fields, `tax_status`, schema validation status), `basket_versions` (immutable JSON + SHA-256 `basket_hash`), `approvals` (bound to `basket_hash`), `orders` (including `UNKNOWN` delivery state and `order_idempotency_key`).

---

## 4. "The Hard Parts": Critical Choices & Reasoning

### 4.1 Message Routing (`#code`, quoted replies, `"OK"`, `"STOP"`)
- **Chose:** Layered deterministic matching (first match wins):
  1. `quoted_message_id` mapped to the exact outbound RFQ message.
  2. Explicit job code (`#A7`) in message text.
  3. Exact single-candidate match on `(supplier_id, VIN or part_name)` across open jobs.
  4. Otherwise quarantine as `unrouted`.
- **When ambiguous:** Never guess and never mutate a quote or job state. Unrouted messages go to an inbox queue and send the owner one notification with explicit candidate job buttons. At pilot onboarding, we also ask the key WhatsApp supplier to use WhatsApp's quote-reply feature—one tiny workflow habit eliminates most routing ambiguity.
- **Owner `"OK"` and `"STOP"` semantics:**
  - **Financial approval fails closed:** WhatsApp `"OK"` **never** authorizes spending or orders. If the owner texts `"OK"`, the system resolves the job (if unambiguous) and replies with the **signed, basket-specific approval link**—or asks `"Which job: #A7 or #B3?"` if multiple approvals are pending.
  - **Emergency pause fails safe:** Only **authenticated/verified owner accounts** can trigger `"STOP"`. If one order is in its cancel window or unsent, `"STOP"` pauses it immediately. If multiple orders are live or the target is ambiguous, `"STOP"` pauses **all** unsent/in-window orders and asks the owner which one to cancel.
- **Rejected:** Asking an LLM to guess which job a free-text message belongs to. LLMs always produce a plausible answer, and a single misrouted quote silently corrupts pricing.

### 4.2 Comparing Quotes Fairly
- **Chose:** Strict schema extraction into `quote_lines`: `part`, `brand`, `quality_tier`, `quantity_basis` (`unit` / `pair` / `set` + `units_per_pack`), `unit_price`, `currency`, `tax_status` (`included` / `excluded` / `unknown` + `tax_rate`), `delivery_fee`, `minimum_order`, `lead_time`, `valid_until`, and `raw_text_span`.
- **VAT & Currency rules:**
  - Never silently assume VAT is recoverable across France and Tunisia. Compute and display two figures: **Total Payable (TTC / cash out)** and **Net Economic Cost (ex-VAT)**—computing Net Economic Cost only when the garage's tax treatment is explicitly confirmed in `market_config`.
  - If `tax_status` or `quantity_basis` is `unknown`, flag it explicitly instead of guessing: send one short clarification or ask the owner to confirm a supplier default alongside the original quote text.
  - Block silent cross-currency (`EUR` vs `TND`) comparison unless an explicit FX policy/rate is set.
- **Confidence & Validation:** Never trust an LLM's self-reported confidence score alone. Enforce strict schema validation (rejecting malformed prices/units), always render the original supplier text span next to every parsed number, and require human review on any ambiguous price, unit, tax, or availability field.
- **Quality tiers:** Never mix OEM and aftermarket tiers in the same ranking unless substitutions are explicitly enabled on the job line.
- **Rejected:** Letting an LLM declare a "cheapest" winner or comparing raw un-normalized numbers.

### 4.3 Approval Integrity & Supplier API Freshness
- **Chose:** Every candidate basket is saved as an immutable `basket_version` identified by `basket_hash` (SHA-256 over supplier IDs, SKUs/lines, quantities, unit prices, tax basis, delivery fees, and quote `valid_until`).
  - Authorization is valid **only** via the Web UI or a signed link bound to that exact `basket_hash`.
  - The order payload is rendered deterministically from the approved `basket_version` template—zero LLM generation at order time.
  - If a cheaper or late quote arrives after approval, it creates **draft version `n+1`** and notifies the owner of the price/time delta; it **never** modifies or replaces the approved version.
  - **Supplier API freshness:** Because API inventory and prices change between quote time and dispatch time, the worker re-queries any API-backed supplier right before dispatch (after the cancel window). If stock is unavailable or price moved past tolerance, dispatch aborts, the job transitions to `needs_human`, and the owner is alerted.
  - **Idempotency:** `order_idempotency_key = (basket_hash, supplier_id)`. This follows the same idempotency principle used in financial/wallet-transfer systems: retries must not result in duplicate state changes or duplicate financial operations.
- **Rejected:** Mutable baskets ("latest quote wins"), auto-switching to unapproved cheaper quotes, or free-text WhatsApp spending approval.

### 4.4 Timing in the Real World
- **Chose:** Shop and per-supplier schedules (opening hours, lunch breaks, national holidays) live as data in `market_config` and supplier records using real IANA timezones (`Europe/Paris`, `Africa/Tunis`). All timers are persisted in PostgreSQL so process restarts never lose deadlines.
  - **Quote collection timer:** Counts `N` business hours of the *supplier's* schedule, bounded by a wall-clock safety cap. When it expires, partial quotes are shown clearly labeled incomplete alongside the list of non-responding suppliers.
  - **Cancel window:** Counts in real time from owner approval. Actual order dispatch occurs only after the cancel window expires **and** inside the supplier's opening hours (an approval at 23:00 sits safely until morning opening).
  - **Messaging windows:** Store `last_inbound_at` per contact; adapters expose `canSendFreeform(contact)` so official Cloud API adapters switch cleanly to approved template messages outside the 24-hour customer-service window.
- **Rejected:** In-memory timers, stateless cron sweeps, and naive wall-clock timeouts.

### 4.5 Reliability of the Unofficial Channel & Cloud API / Groups API Migration
- **Chose:** Run the unofficial WhatsApp library (e.g., Baileys) on a **dedicated pilot number** (never the garage's main customer line), low natural volume, zero bulk cold messaging, and explicit owner acknowledgement of WhatsApp Terms of Service / ban risk.
- **Failure detection & Zero message loss:**
  - Monitor socket connection events, run a periodic self-ping heartbeat, alert on missing inbound activity during expected busy hours, and track outbound delivery ACKs.
  - Persist every inbound message to `inbox` *before* processing, deduplicate by `external_id`, and store raw payloads so extraction can be replayed after fixes.
- **At-most-once ordering & `UNKNOWN` state:**
  - Distinguish internal DB idempotency keys (which prevent duplicate internal *dispatch attempts*) from external WhatsApp delivery guarantees.
  - Quote requests may retry with backoff. Orders are strictly **at-most-once**: if a crash or session drop occurs mid-dispatch and delivery cannot be verified, transition the order to **`UNKNOWN`**, **never automatically resend**, alert the owner via an out-of-band channel (email/SMS), and reconcile by checking for supplier confirmation referencing the unique order reference (`#ORD-...`) or manual verification.
- **Fallback:** Alert owner out-of-band, shift email-capable suppliers to email immediately, and pause affected jobs rather than silently dropping them.
- **Migration to Meta WhatsApp Cloud API (Groups API Reality):**
  - Meta's official **Groups API** is gated by **Official Business Account (OBA)** eligibility, supports **invite-only membership**, and enforces a **maximum of 8 group participants**.
  - Consequently, we **do not assume** an existing WhatsApp Business App supplier group can be transferred in place.
  - **Migration path:** Verify OBA eligibility early. If eligible and supplier-compatible, create a **new API-managed group** and invite the supplier; otherwise fall back to **1:1 supplier threads**. Because the core interacts with an abstract `supplier_thread` over `ChannelMessage`, either path is an adapter swap with zero core rewrite.
- **Rejected:** Letting library objects leak into domain code, or blocking the pilot until OBA/Cloud API approval clears.

### 4.6 The Optimization Layer
- **Chose:** Enumerate candidate combinations deterministically in code with pruning (realistic pilot scale: ~10 parts × ~5 suppliers).
- **Rules that prevent misleading rankings:**
  - **Complete-basket ranking:** Only complete baskets covering all requested parts qualify for `Cheapest`, `Fastest`, or `Balanced`. Partial-coverage quotes are shown separately as incomplete/manual options so missing parts never make a basket look artificially cheap.
  - **Split vs. single-supplier evaluation:** Evaluate both single-supplier consolidation and multi-supplier splits, applying per-supplier delivery fees and checking each supplier's minimum-order requirement.
  - **Ready time:** Defined as the **latest arrival time across all required parts** (`max(arrival_time)` in business time)—never the sum of part lead times.
- **Three owner-readable modes:**
  - **Cheapest:** Minimum total landed cost (subject to optional hard deadline).
  - **Fastest:** Minimum ready time (ties broken by landed cost).
  - **Balanced:** Minimizes `landed_cost + (delay_days * daily_delay_cost)`, where `daily_delay_cost` is an explicit garage-configured figure (e.g., daily value of a car occupying a service bay).
- **Transparency:** Display the three winners side by side with exact Euro/hour deltas, single-vs-split breakdown, and prominent warnings whenever a winner relies on an `unknown` or unconfirmed field.
- **Rejected:** Opaque black-box weighted scores or letting an LLM choose the basket.

### 4.7 Receptionist Choices
- **Chose:** Strict KB-grounded responses + explicit abstain/handoff rules + phone call forwarding/voicemail callback in Pilot.
- **Rejected:** Free-form LLM price/promise generation, and launching a live AI voice agent in Week 1 (telephony setup, latency, and FR/TN dialect error risk are too high for an initial pilot).
