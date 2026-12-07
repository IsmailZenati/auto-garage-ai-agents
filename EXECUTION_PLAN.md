# Execution Plan, Risk Register & Pre-Production Gate

**Pilot Strategy:** Launch with **one garage in France** (`FR`). **Tunisia** (`TN`) stays behind `market_config` so it is not a second codebase. Activating it still means a local number, suppliers, a language eval, and the compliance gate below — configuration alone does not make it live.

Day 1 below is the only slice committed to 24 hours. The later rows are the order of work for one engineer using coding agents, assuming the garage answers content questions quickly. They slip if supplier access, historical messages, or legal sign-off are late. The order does not change when the dates do.

---

## 1. Phased Build & Rollout Order

| Phase | What Ships | How It De-Risks the Next Phase |
| :--- | :--- | :--- |
| **Day 1 (24 hours)** | One garage, French WhatsApp text, dedicated test number. Postgres `inbox` (write before handling) and `outbox`, one worker. Receptionist: French KB answers (hours, services, ranges, directions), qualification, handoff summary. Voice notes stored and handed off, not transcribed. English gets a canned French/English handoff unless a fact template has already been entered. Procurement: owner login, one supplier group, RFQ with `#code`, raw reply beside extraction, owner ticks lines, `basket_hash` frozen, one **Send** click in that session. Unacked send becomes `UNKNOWN` and is not retried. No second send on Day 1. | Controlled demonstrator on a test number: proves a message that reached us is not dropped, a job is not guessed, and money moves only on an explicit click. No ranking and no approval link, because both are easy to demo incorrectly. |
| **Week 1** | **Receptionist pilot (FR):** Garage-supplied `knowledge_base` and `service_catalog`, resource calendar with the PostgreSQL exclusion constraint, expiring holds, booking-ref move/cancel, handoff summaries. Call forwarding is implemented here; the garage's public number is not pointed at it until the launch gate is signed. Voice notes transcribed and read back before a booking change. Missed-call transcription only after the recording notice is confirmed. The eval set is an export of existing chats. | The calendar cannot double-book even if two requests race. Automatic ranking does not start until real messages have been reviewed. The test number is not the plan for collecting that volume. The chat export is customer personal data and follows the same retention rules as live threads. |
| **Week 2** | **Procurement multi-channel:** Email supplier adapter. Quote normalization and complete-basket **Cheapest** and **Fastest** (Total Payable rules in the PRD). A mixed currency stays out of the ranking unless the owner stores a rate on the basket; there is no live FX feed. Signed view-links: GET shows the basket, POST confirms, token bound to `basket_hash` and an expiry. `N`-minute cancel window and dispatch only inside supplier opening hours, re-checking `valid_until` at send time. Owner screen for `UNKNOWN`: confirm it arrived, or authorize `dispatch_attempt` 2. Benchmark extraction on the real messages before trusting it. | Ranking and unattended send start only after normalization, a side-effect-free approval URL, and a measured extraction error rate. |
| **Week 3** | **Supplier API and Balanced mode:** Pricing/availability API with a pre-dispatch stock and price re-check. **Balanced** only when `daily_delay_cost` is set in market currency. Heartbeat and out-of-band alerts hardened. | API staleness cannot change an approved basket in silence. Balanced cannot ship with a made-up delay cost. |
| **Later** | **Tunisia and Cloud API:** Activate `TN` only after the compliance gate, a TN number, and suppliers. Arabic and Arabizi replies stay on handoff until their eval set passes. Migrate WhatsApp to the Meta Cloud API (new OBA-managed group if the current Groups API limits fit the supplier, otherwise 1:1 `supplier_thread`s). Consider a live phone agent only after telephony and dialect accuracy justify it. | The France pilot does not wait on OBA approval, Tunisian transfer formalities, or a voice stack. |

---

## 2. Risks & How I Would De-Risk Them

| Risk | Concrete Mitigation |
| :--- | :--- |
| **Unofficial WhatsApp ban or dropped session** | Dedicated pilot number (never the garage's main line), low natural volume, explicit owner acknowledgement of ban risk, socket monitoring, self-ping heartbeat, missing-inbound alerts, email/SMS to the owner, email fallback for suppliers who have email, pause the job instead of failing silently. On reconnect, pull the recent history the library can still return before the collection timer is treated as complete. |
| **Duplicate or lost order on crash** | Durable `inbox` written before processing. Order key `(order, basket_hash, supplier_id, dispatch_attempt)`. Same attempt is never sent twice. `UNKNOWN` blocks an automatic resend. A new attempt happens only after the owner says the supplier did not receive it. Reconciliation uses the order reference (`#ORD-...`). |
| **Wrong LLM extraction (price, unit, VAT)** | Schema validation, raw text beside every parsed cell, `unknown` excluded from ranking, owner corrections stored as a new revision rather than an overwrite, benchmark on real messages before Week 2 ranking. |
| **Misrouted quote, or `"OK"` / `"STOP"`** | Match quoted reply, then `#code`, then a unique VIN, then "this supplier has only one open job". No part-name matching. `"OK"` never spends. `"STOP"` is honored only from an allowlisted owner number, and only pauses unsent work. |
| **Approval link prefetch or forward** | Not built on Day 1. When built: GET has no side effect, token is tied to one `basket_hash` and an expiry, confirm is a button, decision is audited. A stolen owner phone can still confirm until expiry; that residual risk is accepted for the pilot rather than adding a second device factor. |
| **Misleading optimization** | Rank only complete baskets, on Total Payable unless VAT recovery is explicitly confirmed. No cross-currency comparison without a rate stored on the basket. Balanced stays off until `daily_delay_cost` is set. Re-check API stock and price only for API lines, immediately before send. |
| **Double-booked bay or unauthorized booking edit** | PostgreSQL exclusion constraint on active holds and confirmed bookings only, so an expired hold does not block the bay. Move/cancel needs phone plus booking reference, or a confirm page. The link does not change the booking on GET. |
| **French customers writing in English, or TN dialect** | Canned French/English handoff. Fact templates only where a string has been entered. The model does not translate prices or run the English qualification script. Arabic and Arabizi hand off until a labeled set passes. Low confidence hands off in every language. |
| **Supplier ignores formatting** | Ask the key supplier to use quote-reply at onboarding. Unrouted queue and one-tap owner assignment still work when they don't. |
| **Owner mistrust** | No unapproved orders, deterministic order text, raw supplier text beside numbers, `audit_log`, and cost and time deltas in the market currency and in business time. |

---

## 3. Pilot Success Measures

- **Safety:** `0` orders whose payload is not the approved `basket_version`. `0` approvals caused by opening a URL. `0` duplicate sends for the same `dispatch_attempt`.
- **Data integrity:** `0` inbound messages lost after the adapter has accepted them. `100%` of ambiguous routes quarantined rather than guessed.
- **Extraction quality:** Share of quote lines the owner accepts without a price or unit correction. Measure on the real set in Weeks 1–2 before setting a numeric bar.
- **Operational:** Median time from RFQ send to a comparison a human can act on. Handoff rate reviewed against cases where the bot answered and should not have.

---

## 4. Pre-Production Compliance & Launch Gate

The France pilot can run on the dedicated number with the owner, staff, and the supplier they already buy from. Sign off the following before the receptionist is placed on the garage's real customer number, before voicemail transcription, and before any Tunisia traffic. These are launch gates, not copy on a consent screen.

1. **France (GDPR) and Tunisia (Organic Law 2004-63).** Confirm the lawful basis, retention, and data-subject rights. Organic Law 2004-63 is the Tunisian statute in force; a replacement bill is not a rule until it is enacted, so re-check at launch. Tunisian personal data sent abroad — including a France-hosted database and a foreign LLM — needs the transfer authorization that statute requires. Do not turn on Tunisia on an EU-hosted stack before that sign-off.
2. **Call recording and voicemail transcription.** Confirm caller-notice rules in the market you are about to enable. Until then, forward the call and do not transcribe it.
3. **Cross-border LLM processing.** List the fields that leave the network. Send a VIN or a plate only when the extraction task needs it. Strip customer name and phone when they are not required. Confirm the provider's DPA, retention, and transfer basis.
4. **WhatsApp opt-in.** An inbound phone call is not WhatsApp opt-in. Automated WhatsApp follow-up after a missed call goes out only when opt-in is on file. Honor opt-out immediately.
5. **Supplier RFQ content.** Quote requests carry the job code, VIN, and parts. They do not carry the customer name or phone.

---

## 5. Open Questions for Onboarding

1. **Target supplier API:** Which platform, what auth and rate limits, and does it reserve stock or only read price and availability?
2. **Order confirmations:** Do the key WhatsApp and email suppliers confirm in writing, and do they repeat our order reference?
3. **Tax treatment (`FR` and `TN`):** Is VAT recoverable for this garage entity in each country, and which suppliers quote without a VAT invoice?
4. **Daily volume:** Expected customer threads and concurrent procurement jobs, so heartbeat and review thresholds are sized to this shop.
5. **WhatsApp Cloud API / OBA:** Does this French entity meet current Official Business Account criteria for the Groups API, or should migration plan on 1:1 threads from the start? Re-check the participant cap at that time.
6. **Languages:** What share of customer messages are English, and which facts (hours, address) should exist as approved English templates on day one? For Tunisia, what share are Arabic or Arabizi?
7. **Owner allowlist:** Which WhatsApp numbers may pause an order with `"STOP"`, and who holds the admin login?
