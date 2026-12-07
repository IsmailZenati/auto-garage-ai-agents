# Execution Plan, Risk Register & Pre-Production Gate

**Pilot Strategy:** Launch with **one garage in France** (`FR`) first, keeping **Tunisia** (`TN`) cleanly isolated behind `market_config` so expansion requires configuration and local supplier/telephony onboarding rather than a rewrite.

---

## 1. Phased Build & Rollout Order

| Phase | What Ships | How It De-Risks the Next Phase |
| :--- | :--- | :--- |
| **Day 1** | Shared core (`ChannelMessage` contract, Postgres durable `inbox`/`outbox`, Baileys adapter on a dedicated test/pilot number). Receptionist WhatsApp text (curated KB Q&A, qualification, human handoff). Procurement WhatsApp-only slice (admin job form → `#code` RFQ to 1 supplier group → LLM extraction side-by-side with raw text → Web UI/signed-link approval of immutable `basket_hash` → 1-click manual send). | Proves end-to-end message persistence, routing, and immutable approval UX in 24h with **zero autonomous spend** and **zero calendar-mutation risk**. |
| **Week 1** | **Receptionist Pilot (FR):** Real garage `knowledge_base` & `service_catalog`, resource-level calendar with PostgreSQL `tstzrange` + `btree_gist` exclusion constraint, temporary holds, booking-ref move/cancel auth, handoff summaries, call-forwarding + opted-in missed-call/voicemail queue. Collect ~50 real customer and ~50 real supplier messages as an evaluation dataset. | Validates abstain/handoff thresholds and builds a real-world test set before trusting automated extraction or Tunisian dialect handling. |
| **Week 2** | **Procurement Multi-Channel:** Add email supplier adapter, full quote normalization (`TTC` vs. confirmed `ex-VAT`, units/packs, delivery fees, min orders), split vs. single-supplier complete-basket comparison, `N`-minute cancel window + business-hours dispatch, and `UNKNOWN` order reconciliation flow. Benchmark extraction accuracy on the 50+ real supplier messages. | Grounds quote normalization and routing accuracy on messy real-world supplier text before adding live API ordering. |
| **Week 3** | **Supplier API & Full Optimizer:** Integrate the supplier pricing/availability API (with pre-dispatch stock/price freshness re-check), enable all three optimization modes (`cheapest`, `fastest`, `balanced` via `daily_delay_cost`), and harden heartbeat/out-of-band alerting. | Ensures API staleness and split-basket edge cases are handled safely before expanding. |
| **Later** | **Tunisia Rollout & Cloud API Migration:** Activate `TN` `market_config` (TND, `Africa/Tunis`, Tunisian Arabizi evaluation set, INPDP compliance sign-off); migrate WhatsApp adapter to Meta Cloud API (new OBA API-managed group if eligible, else 1:1 `supplier_thread`s); evaluate live phone voice agent once telephony + dialect accuracy justify latency/cost. | Decouples core pilot value from OBA approval timelines, Tunisian legal formalities, and telephony complexity. |

---

## 2. Risks & How I Would De-Risk Them

| Risk | Concrete Mitigation |
| :--- | :--- |
| **Unofficial WhatsApp ban or dropped session** | Dedicated pilot number (never the garage's main line), low natural volume, explicit owner ToS risk acknowledgement, periodic self-ping heartbeat, missing-inbound alerts, email/SMS out-of-band owner alerts, automatic email fallback for dual-channel suppliers, and job pausing instead of silent failure. |
| **Duplicate or lost order on crash** | Durable `inbox` written before processing; `outbox` idempotency key `(basket_hash, supplier_id)`; strictly at-most-once order dispatch (`UNKNOWN` state blocks auto-resend and triggers owner reconciliation using unique `#ORD-...` reference). |
| **Wrong LLM extraction (price, unit, VAT)** | Strict schema validation, raw supplier text span rendered next to every parsed cell, `unknown` flags instead of silent VAT/unit assumptions, benchmarked against a 50-message real eval set, owner edits create a clean revision. |
| **Misrouted supplier quote or ambiguous `"OK"`/`"STOP"`** | Layered deterministic matching (`quoted_message_id` → `#code` → unique open job), `unrouted` quarantine queue, `"OK"` never authorizes spend (returns signed link), verified-owner `"STOP"` fails safe by pausing all unsent/in-window orders when ambiguous. |
| **Misleading optimization on partial/stale quotes** | Rank only 100%-complete baskets, re-check supplier API stock/price right before dispatch, and block silent cross-currency (`EUR`/`TND`) comparisons without an explicit FX rule. |
| **Double-booked bay or unauthorized booking edit** | PostgreSQL `EXCLUDE USING gist` on `(resource_id, slot_range)` (`tstzrange` + `btree_gist`), short-lived expiring holds, and phone + booking-reference verification for moves/cancellations. |
| **Mixed French / Arabic / Tunisian dialect errors** | Build real dialect test set during Week 1; abstain and hand off whenever classifier confidence is low or mixed-script intent is ambiguous. |
| **Supplier ignores formatting conventions** | Ask the key supplier to use WhatsApp quote-reply at onboarding; keep `unrouted` fallback + one-tap owner assignment so pilot works even if suppliers reply messily. |
| **Owner mistrust of AI decisions** | Zero unapproved orders, deterministic order templates, side-by-side raw text, full `audit_log`, and explicit cost/time delta explanations. |

---

## 3. Pilot Success Measures

- **Safety:** `0` orders dispatched without an explicit `basket_hash` approval; `0` duplicate orders sent.
- **Data Integrity:** `0` lost inbound messages after adapter ACK; `100%` of ambiguous routes quarantined rather than guessed.
- **Extraction Quality:** Share of quote lines accepted by the owner without manual price/unit correction (baseline measured in Week 1–2 on real messages before setting a hard threshold).
- **Operational Speed & Receptionist Precision:** Median time from RFQ send to first normalized comparison; appropriate human handoff rate vs. false-confidence answers.

---

## 4. Pre-Production Compliance & Launch Gate

Before moving from internal/controlled pilot testing to live customer and supplier production traffic, validate and sign off on the following legal and platform requirements (treated as mandatory launch dependencies, not assumed solved by a consent snippet):

1. **France (GDPR) & Tunisia (Organic Law 2004-63):** Confirm lawful basis, data-retention limits, data-subject rights, and **INPDP** prior declaration/processing formalities required in Tunisia.
2. **Call Recording & Voicemail Transcription:** Verify required caller notices and consent rules in both jurisdictions before enabling voicemail/call transcription.
3. **Cross-Border LLM Data Processing:** Document which fields are sent to external LLM providers (minimize PII—strip customer names/phones where not needed), verify DPA/retention policies, and confirm cross-border transfer compliance.
4. **WhatsApp Opt-In & Messaging Policy:** Enforce Meta's Business Messaging Policy—an inbound phone call does **not** grant WhatsApp opt-in. Send automated WhatsApp follow-ups after missed calls/voicemail only when explicit WhatsApp opt-in is recorded, and honor opt-out commands immediately.

---

## 5. Open Questions for Onboarding

1. **Target Supplier API:** Which supplier platform is in scope, what are its auth/rate limits, and does it expose real-time stock reservation or read-only pricing/availability?
2. **Supplier Order Confirmations:** Do the garage's key WhatsApp/email suppliers confirm orders in writing, and do they reference order IDs consistently?
3. **Confirmed Tax Treatment (`FR` & `TN`):** What is the garage entity's exact VAT recovery status in France and Tunisia, and do any local suppliers quote informally without VAT invoices?
4. **Daily Volume:** Expected daily inbound customer threads and concurrent active procurement jobs to size worker/heartbeat thresholds.
5. **WhatsApp Cloud API / OBA Eligibility:** Does the France garage entity meet Meta's Official Business Account (OBA) criteria for the Groups API, or should migration target 1:1 `supplier_thread`s from the start?
