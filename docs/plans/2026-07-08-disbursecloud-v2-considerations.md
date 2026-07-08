# DisburseCloud V2 — Considerations, Updates, and Nice-to-Haves

Date: 2026-07-08
Sources: DC-Knowledge-Base wiki (Drive), Slack (#disbursecloud-team, #duplicate-disbursement-alerts, #cron-job-notifications, #v2-dc, DMs), email-import digests through 2026-06-25, recon skills + `questions.md` portal decisions, this repo (CI_Add_Account), and a live Zoho audit.
Status of V2 today: ground-up rebuild by Nav + Sean — `DCV2_Backend` (.NET, auth/identity core: MfaService/AuthService/SessionService) + `DCV2_PreUI` (Next.js). Detailed V2 scope lives in Nav's Notion workspace — **not** in Slack or Drive; reconciling this document against Notion is the first action item.

---

## 1. Invariants V2 must preserve (non-negotiable, each already caused a real failure)

- **The balance equation:** DC Balance = FBO + MMKT (ZBA only) + DDA + Outstanding + cumulative bank fees (expected reconciling item, never booked in DC). Build it into the schema, not into reports.
- **Never auto-reconcile ACH** — Tranzpay deducts fees before settlement; manual review stays.
- **Never derive the FBO balance**; read live per carrier from the bank. No default/shared account fallback.
- **Carrier isolation** — carrier-specific logic in its own module (`/Carriers/{Name}/` pattern carries forward).
- **Idempotency everywhere money moves.** `disbursement_uuid` is already the idempotency key on create; V2 must extend the same guarantee to cancel (Idempotency-Key header per SOP-API-001), fund pulls, replenishment, and every webhook consumer. The April duplicate-ACH-pull incident (four attempts for $200K, one ledger row, TPY15962706 missing) is the canonical failure.
- **Ledger append-only with real terminal-state accounting.** `to_be_paid_balance` is the anti-pattern: a running counter decremented on only one of many terminal outcomes, now overstated ~$1.25M (J&J) and ~$1.48M (Mendota). V2 must have no derived running counters in financial math — compute outstanding from status, or use double-entry.

## 2. V1 defects V2 must fix *by design* (not re-patch)

### Money movement & ledger
1. **Concurrency:** the April 2 & 10 incident (funds debited, balances never credited) was MySQL `LockTableAsync` table-level locking; the V1 fix was row locks + per-company semaphores + TransactionScope. V2: design for row-level/optimistic concurrency from day one; no table locks; cancel of N disbursements must not serialize at ~30s each (I775).
2. **ACH returns:** returned ACHs currently show Success until someone notices. Skip (2026-06-15): urgent need for a job on Tranzpay's return-report API that backs out failed ACH debits, plus **manual credit/debit entry in the DC register**. Kris's "permanent payment solution" was promised for July — V2 must make return-handling a first-class state machine (Returned status + automatic reversal entry `ACH Failed%` + webhook), not a cron patch.
3. **Auto-replenish cron:** NullReferenceException on gateway failure (`CompanyService.AddFundViaACH:1240`), chronic transport-connection failures (40s client timeout; requests never reaching Tranzpay), recurring R20/R29 returns with no carrier-facing surfacing, "$1 minimum" validation failures. V2: retry with backoff, per-company circuit breaker, NACHA return codes surfaced to ops, and alerting that distinguishes new failures from chronic ones.
4. **Wire add-funds is manual:** balance updates only when CS flips a Zoho Desk ticket to Success. V2: bank-API-driven wire detection (FLCB/First Bank feeds) with the Desk ticket as fallback, not the mechanism.

### Disbursement lifecycle
5. **Stuck-in-Pending postal checks** repeatedly reprocessed by the Direct Disburse cron; containment is Kris manually flipping to Unclaimed. Root-cause in V2's state machine: a disbursement may never be re-picked by a cron without a state transition.
6. **DISBURSEMENT.PROCESSING webhook has a known intermittent delivery issue** — acknowledged in the wiki twice. V2: durable outbox + delivery tracking per event.
7. **Webhook retry is folklore:** "SQS/EventBridge retry may exist for one carrier only"; Kris's retry feature was "90% done" with confusion over whether Kevin already built it. V2: one standardized outbound-webhook pipeline — outbox table, retries with backoff up to 24h, event_id dedupe, HMAC signing (SOP-API-001 already specifies the signature scheme — adopt it platform-wide), per-carrier delivery dashboard, replay tool (the Zoho Flow outage required manual webhook replay).
8. **Bulk cancel:** no tool in the UI; Brightcore's June run needed manual cancels with timing/collision issues. Nav already building from a UUID list — make it a V2 API + UI feature with idempotent batching.
9. **Status taxonomy cleanup:** 24 statuses with legacy quirks (`DISBURSEMENT_DOCUMENT_SIGNED` underscore rename; Stop→Unclaimed transition unconfirmed for Guidewire consumers; support-cancel-from-Success requiring receivers to accept `previous_status: "Success"`). V2: publish the canonical state machine with allowed transitions per consumer type, and version the webhook contract.

### CheckIssuing / check rail
10. **Input validation at the boundary:** the 99-char reference bug (217 rejects/day from one payment) was a byte-vs-char trim bug on `®`; V2 must normalize/truncate to the vendor's limits (with Unicode awareness) before submission and dead-letter rather than retry-loop on permanent (4xx-class) rejections.
11. **Webhook handler robustness:** 1,023/day "Sequence contains no elements" from `.SingleAsync()` on unmatched CheckIssuing callbacks; 28/day attempts to update already-Canceled payments. V2: `SingleOrDefaultAsync` + explicit unmatched-webhook queue, and terminal-state guards. (Paul attributed unmatched callbacks to missing company webhook config — resolve that disagreement with data during V2 design.)
12. **RetryPending graveyard:** 98 jobs stuck since Oct 2025 because cleanup exempts RetryPending and a field-limit change (100→45 chars on business name) broke long-name payments permanently. V2: retry states must have max-attempts + age-out to a dead-letter state that pages someone; schema changes to shared field limits need contract tests against vendor limits.
13. **Manual check-image approval at CheckIssuing** blocked Bulldog's checks silently. Either automate approval via API or surface "awaiting image approval" as a visible state.

### Bank (CSI/FLCB) integration — carry the 2026 work into V2 as a foundation
14. The direct Bank API track (posted-activity cron → auto-Success, Stop Pay submission, check-image retrieval) replaced the manual CSV upload to CheckIssuing — Skip: "one of the biggest updates we have had." V2 must treat bank feeds as a core subsystem, with these hardening items:
    - **Matching key fragility:** match is Company FBO + check number + amount; the bank has posted wrong serials (469228 vs 469328) and omitted a record on page boundaries. Keep the amount-fallback + ambiguity-alert design; push the bank for payee name in the Posted API (requested; not available).
    - **FBO config as data, not deployment:** rollout stalled for weeks on manually entering FBO account/routing numbers per company (Cameron's backlog). V2: FBO details are onboarding-required fields with validation, not post-hoc config.
    - **The manual-trigger endpoint runs for ALL companies regardless of token** (SOP-BANKAPI-001 caveat) — scope it in V2; that's a tenant-isolation defect.
    - **Daily exception report** (matched/unmatched/skipped/manual-review) — Skip's ask, partially built; make it a product feature, and split notification channels (processed vs failures) as requested.
15. **First Bank transition:** MMKT accounts move first; FBO stays at FLCB until First Bank (Jack Henry) real-time APIs land (~year-end; interim BAI2 over SFTP; ZBA sweeps become daily ACH). V2's bank layer must be **multi-bank from day one** — provider-aware feeds (the portal's `portal.bank_transactions` already models FLCB + Paynuver this way).

### Payee matching & onboarding
16. **External-ID everywhere:** email-based payee matching caused Brightcore's failed commission run (27–45 mismatches) and the World/CLM name mix-up. `payee_external_or_internal_id` is the permanent fix — in V2 make external ID the primary key for registered payees, keep email as contact info only, and finish the v1.2.1 doc gap.
17. **ACH document upload redesign — explicitly deferred to V2 by Skip:** single fixed ACH-auth template for all accounts, logo-upload-only (fixed height, graceful degradation to company name), no per-account form building, no logout/login dance. Plus Paul's **formal Company Setup Checklist** (ACH doc uploaded, webhook URL set, FBO details entered, fee schedule, sandbox test passed) — several incidents trace to missing setup steps (Brightcore had no webhook URL configured).
18. **Multi-payee semantics** confused USA Auto (each payee appeared to get the full amount). V2 API: make primary-receives-funds/auth-parties-approve explicit in schema and validation, not documentation.
19. **Vendor/unregistered-payee flow:** registration-reminder cadence (1/3/7/15/30 days) → "Pending Registration - No Response"; Skip wants direct-disburse fallback without TIN (carriers own 1099/OFAC) — Paul says not feasible today (missing address/TIN fields). Decide in V2 schema: capture address at creation so the fallback is possible; unclaimed registered funds feed the escheatment pipeline (EscheatCloud) instead of "just sitting there."

## 3. Reconciliation & treasury (converging workstreams — decide the seams)

- **Recon Portal is the engine; skills are the spec** (decided 2026-06-28). V2 platform should *emit* what recon needs (immutable ledger, terminal states, reversal entries with shared transaction_id) so the portal stops compensating for V1's gaps. The open portal items are effectively V2 requirements: direction-enforced ACH matching, transactionId-primary batch matching, net-vs-gross fee handling, leading-zero/MICR serial handling, ACH-return detection via reversal entries, Transcard UUID matching once the Power BI→DB feed exists, Paynuver API auth (blocked, undocumented scheme).
- **Transcard unload email is fully manual** (CTR flow) — no trigger, no template, no tracking; DDA stays drawn down if CS forgets. V2: automate the unload request or at minimum generate + track it; recon already flags `DDA_RETURN_PENDING`.
- **CTR fee policy is an open decision:** DC absorbs all fees on cancel-to-reissue today; whether to charge payees the fee delta is explicitly awaiting Skip. Decide before V2 fee engine is built.
- **Invoicing (priority #2)** depends on the month-end payee-fee sweep from FBO — documented only inside two skills. Make fee accrual/sweep a modeled, queryable process in V2 so invoices come from the ledger.
- **DC Treasury Portal** (Skip's `dc_treasury` Postgres app) and the recon portal overlap on bank-account/statement data; decide whether treasury is a module of the recon portal or stays separate before both grow schemas. (`csi_account_number` never to browser — keep that rule.)
- Recurring mystery items recon keeps hitting that V2 should make impossible: $10.97 fee charged on a *failed* Instant Deposit; unexplained `check_delivery_payor_fee` $0.71; dev/sandbox schema drift ("Data too long for column 'first_name'").

## 4. Compliance & security workstream (flagging proactively — several are urgent regardless of V2)

1. **Rotate exposed credentials now.** The Webners "DisburseCloud User Guide.docx" in Drive contains plaintext AWS root/console, RDP admin (dev/UAT/prod), GitLab/Gmail, Twilio, a live SendGrid key, FTP/SFTP, sandbox DB password, and Transcard production ClientIDs/keys — shared from an external vendor domain. Slack separately contains Tranzpay API credentials, an RDS postgres password, live CompanyApiKeys and bearer JWTs. Rotate, scrub the docs, restrict access; add secret-scanning to repos and a no-secrets-in-Slack norm.
2. **Alpine Rio / CRC cross-company API-key incident (open as of 2026-06-25):** disbursements appearing to pull from wrong carrier accounts; two different company API keys observed. This is a fund-custody event — V2 must make tenant isolation structural (key ↔ company binding verified at the ledger layer, audit trail per key) and the incident needs closure: audit key usage, determine misdirected payments, stop/reissue where required.
3. **GIACT verification was disabled ad hoc** to unblock a customer with no documented re-enable. V2: verification bypasses must be per-company, time-boxed, logged, and visible.
4. **PII/PCI hygiene:** raw payloads with names/addresses/phones/TINs routinely pasted into Slack; FBO account and routing numbers appear in the duplicate-alert bot messages and treasury seed SQL, and the schema-reference wiki page embeds the prod RDS hostname/user. Mask account numbers in bot alerts (last-4), scrub the wiki page.
5. **Marketing/compliance claim mismatch:** brand docs assert "SOC 2 Type II and PCI DSS Level 1" while the security doc says SOC 2 is the only confirmed claim. Align before external use.
6. **Escheatment:** unregistered/unclaimed funds accumulating; EscheatCloud underway (PostGrid certified mail). V2's disbursement model should expose age/dormancy so escheatment reporting is queryable per state.

## 5. Nice-to-haves / expansion (V2 backlog, not blockers)

- **New rails:** Incomm cash pickup (Walmart $7,500 / Dollar General / ATM) — Kris owns; Wyzia real-time bank-to-bank ("instant deposit without a debit card," larger amounts, business accounts OK); RTP/Zelle-like capability (roadmap: "building functionality similar to Zelle"); Venmo/PayPal already modeled as methods 6/7. Exploratory only (not committed): Cash App, "PayHub" unified multi-provider API.
- **Insurance-platform integrations** as productized adapters: Guidewire (Trexis), Cogitate (Colorado Fair Plan), Diamond/Insuresoft (Mendota), BriteCore (Allied Trust), SBS (USA Auto). Lessons to encode: Guidewire sent chunked requests with no Content-Type (model-binder null) — be liberal in what V2 accepts, log raw requests for partner debugging; document ~50-page doc limit; UTC timestamps (a carrier complained about the 1:00 AM CT check auto-send; it moved to 11:30 PM CT — make send windows per-carrier config).
- **Carrier-facing analytics:** stop-pay audit report per customer + internal all-customers view (Sahil's Dev build), check float/aging, exception dashboards.
- **AI system integration points:** the wiki-driven CS chat app and Vapi voice agent read the knowledge base — V2 should expose a safe read API (`fetch_disbursement_status`-class tools) instead of DB access; keep the "update the wiki once" doctrine.
- **IVR ACH-over-phone** — stalled since June 5 and a potential hard gate for the TranzPay-transition carrier go-live; staff it or descope it explicitly.
- **Ops quality-of-life:** split Slack alert channels (processed vs failure), structured log tags standard (`[AddFunds-*]` pattern), prod-log access for the KB bot, sandbox/dev/prod parity checks.

## 6. CI_Add_Account V2 (this repo — Zoho CRM → CheckIssuing provisioning)

The V1 Deluge script works but has structural issues to address in a V2 pass:

1. **Field-name drift (bug):** docs say `CI_Funding_Source_ID`/`CI_Logo_ID`; the script reads/writes `Funding_Source_ID`/`Logo_ID`. Verify against live CRM field API names and make code + README agree. *(Live-audit results: see addendum below.)*
2. **Check-number range burned before success:** `CI_Last_Check_Number` is incremented before auth/create; any failure wastes a 1,000,000 block, and the org-variable read-increment-write is still not atomic under concurrent runs. V2: allocate after success, or tolerate gaps deliberately and document it; better, let CheckIssuing assign and store what it returns.
3. **Fragile post-create matching:** matching List Bank Accounts by deal name breaks on duplicate names. If the Add response (or `onboard_uri`) carries an ID, use it; otherwise match on acct_num last-4 + name and fail loudly on ambiguity.
4. **True idempotency:** if the CRM update fails after account creation, re-run creates a duplicate CI account. Write a "creation attempted" marker (e.g. CI_Status = "Pending — created, awaiting IDs") before the create call and reconcile on re-entry.
5. **Dual deployment drift:** the same source is pasted as both `standalone.ci_add_account` and `button.ci_add_account_button`. Keep the repo as source of truth and add a deployment checklist, or restructure so the button invokes the workflow path.
6. **Double-trigger window:** workflow fires on "Closed Won" OR "Payment Setup" — a deal passing through both stages triggers twice in quick succession, and the duplicate guard only helps after the first run completes.
7. **Secrets & data handling:** CheckIssuing API secret sits in a plain org variable readable by anyone with Developer Space access; `Bank_Number` (a real bank account number) is an unmasked Single Line field visible to all CRM users with Deal access. Consider Zoho's encrypted-field type for Bank_Number, mask to last-4 in CI_Status/messages, and restrict field-level visibility.
8. **No alerting:** failures land only in CI_Status. Add notification (email/Slack via Deluge, or Tranzpay Notify) on any non-success outcome.
9. **Environment safety:** sandbox↔prod switching is a manual org-variable edit with no indicator on the record. Stamp environment into CI_Status ("Success (sandbox)") or a separate field.
10. **Convergence question for the bigger V2:** DisburseCloud now has a company-creation API (Shawn's doc, June 16) and dedicated FBO fields with the manual-config bottleneck. The natural CI_Add_Account V2 is broader: on close, provision the DisburseCloud company + FBO details + CheckIssuing account in one orchestrated flow — killing the Cameron-G manual FBO backlog at the source. That likely outgrows Deluge; consider a small C# Lambda called from the CRM webhook, with the Deluge script reduced to a trigger.

## 7. Decisions needed (mostly Skip)

| # | Decision | Where it bites |
|---|---|---|
| 1 | Reconcile this doc with Nav's Notion V2 scope | everything above |
| 2 | CTR fee policy — charge payees the fee delta or keep absorbing | V2 fee engine |
| 3 | Vendor direct-disburse without TIN — accept, with address capture at creation? | payee schema |
| 4 | Treasury portal vs recon portal — one system or two | data architecture |
| 5 | Stop→Unclaimed transition acceptable to Guidewire consumers? | status machine |
| 6 | Variance formula canonicalization (skill vs stored snapshots vs portal display) | recon portal |
| 7 | CI_Add_Account V2: stay in Deluge or move to a C# Lambda orchestration incl. DC company creation | this repo |
| 8 | Alpine Rio incident closure — stop/reissue determination | compliance |
| 9 | SOC 2 / PCI claim alignment in marketing materials | brand/legal |

---

## Addendum: live Zoho audit

*(Pending — results from the live CRM/Desk audit will be appended here: actual field API names on Deals, CI_* org variables present, CI_Status value distribution across real deals, and any related Desk tickets.)*
