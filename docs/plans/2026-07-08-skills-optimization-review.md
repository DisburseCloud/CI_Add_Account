# DisburseCloud Skills — Optimization Review

Date: 2026-07-08
Scope: the 8 skill packages in Drive (`DisburseCloud Skills/Reconciliation/`) and the 6 enabled in the claude.ai skills library. Full SKILL.md texts were pulled and diffed against each other, the schema skill, `questions.md` (2026-06-28 portal decisions), and the 2026-06-23 architecture-review notes.

## Context that changes what "optimize" means

Per `questions.md` (resolved 2026-06-28): **the TypeScript Reconciliation Portal is the single engine going forward; the skills will not be run — they are the validated spec** the portal must match. So the skills' job is no longer "execute reliably in Claude"; it is "be an unambiguous, internally consistent spec." Every contradiction between skills is now a **portal bug waiting to be implemented**. That reframes the priorities below: consistency fixes outrank prompt-engineering polish.

The exceptions are `disbursecloud-recon-manual-v3` (ad-hoc file recon — still genuinely *run* as a skill, no portal equivalent) and `disbursecloud-cancel-to-reissue-v1` (ops workflow, not recon engine). Those two keep their "runnable skill" role and deserve runtime-quality attention.

---

## P0 — Contradictions that can produce wrong money answers

These are spec bugs. Resolve each against the live system, then fix every skill that states the wrong value. Each needs a one-line "verified against production on <date>" stamp when fixed.

1. **StopRequested / ExhaustedApprovalCounts ID swap.**
   `disbursecloud-schema` says StopRequested = 16, ExhaustedApprovalCounts = 13. `check-recon-v1` says the opposite and keys ALL of its stop-payment cross-verification on `status_id == 13`. If schema is right, every stop-pay bucket in the check spec (`stop_not_honored`, `stop_not_placed`, `stop_verify_needed`) is keyed on the wrong status — and the portal will inherit it. Verify against the live `disbursement_statuses` enum (daily-v3's list reads "13 StopRequested … 16 ExhaustedApprovalCounts", agreeing with check-recon and contradicting schema — but confirm in MySQL, don't vote).

2. **Canceled = 4 or 5?**
   Schema says 5 = Canceled; `check-recon-v1` uses 4 as Canceled throughout stop cross-verification. One is wrong. Same fix path: read the enum from production, correct the losers.

3. **Status 21 (CancelToReissue) missing from schema.**
   The CTR skill treats 21 as permanent and central; schema's outstanding/excluded lists never mention it. A recon built from schema alone misclassifies status-21 rows. Add 21 (and 20 CancelToReIssue / 23 Preparing / 24 RetryPreparation) to schema's canonical table with explicit include/exclude treatment.

4. **Bank fees: legacy skill says "must be booked in DC," v3 says "NEVER booked, never an action item."**
   v3 is correct (confirmed by questions.md Q2.1 and the portal's behavior). The legacy `disbursecloud-recon` skill is not just stale — it is actively contradictory and still enabled with a trigger that overlaps manual-v3's ~90%. **Retire it** (see P1-1).

5. **Variance formula.**
   daily-v3 and manual-v3 both repudiate the old `dc − (fbo + outstanding)` form ("inflated every carrier's variance by ~2×"). But questions.md Q1.1 shows the stored `recon_snapshots` rows reconcile under a *third* arrangement, and the portal displays `Expected FBO = DC + Outstanding − Bank Fees` (no MMKT/DDA term). Pick ONE canonical identity — daily-v3's `expected_fbo = dc + mmkt + outstanding − cumulative_bank_fees; variance = fbo − expected_fbo` is the most complete — write it in the schema skill as the single source, and have every other skill and the portal reference it rather than restating it.

6. **ACH direction enforcement.**
   Decided in questions.md Q4.1: pull = CREDIT, push = DEBIT; the direction-agnostic matcher is wrong. ach-v1 states this correctly; make sure the fix lands in the portal and add the decision + date to ach-v1 so the spec records that this was litigated.

7. **Credential source of truth.**
   Schema is emphatic: `company_ach_creds` is authoritative, carrier_config Tranzpay columns are DEPRECATED. ach-v1 still says credentials are "auto-resolved from `carrier_config`." Update ach-v1.

8. **FLCB account join path.**
   check-recon-v1 joins `carrier_config.bank_account_id → bank_accounts`; schema defines `carrier_config.flcb_account_number` directly and has no `bank_accounts` table. daily-v3 references `bank_accounts.is_zba` / `linked_mmkt_number` too. Either `bank_accounts` exists and schema is incomplete, or two skills reference a phantom table. Verify against postgres-recon and make schema complete.

9. **`recon_action_items` column contract.**
   check-recon inserts `(action_type, disbursement_payee_id, company_id, …)`; schema defines `(type, disbursement_uuid, notes, …)`. Different column names, different FK, and the two skills' action-type vocabularies don't overlap (`stop_not_placed` vs `stop_requested_no_bank_stop`, `not_found` vs `push_ach_not_found`). Since the portal now owns this table (Q0.3), define the canonical DDL + enum ONCE in schema, and align check-recon/ach-v1/daily-v3 to it.

10. **FLCB data path.**
    check-recon-v1: "never call `flcb_get_transactions` directly — use the `recon.flcb_transactions` mirror." daily-v3's procedure calls `flcb_get_transactions` directly. And questions.md standardizes on a *third* store, `portal.bank_transactions` (provider-aware, FLCB + Paynuver), with `recon_flcb_transactions` marked legacy-drop-later. Update all skills to name `portal.bank_transactions` as the mirror of record and note the migration.

## P1 — Library hygiene (routing and duplication)

1. **Retire `disbursecloud-recon` (legacy).**
   It's a strict subset of manual-v3 with wrong equation, wrong fee rule, no MMKT, no snapshot architecture — and its trigger text is ~90% identical to manual-v3's, so uploads of DC+FLCB files can route to the wrong skill today. Disable it in claude.ai; move the file in Drive into an `archive/` subfolder with a header pointing at manual-v3. This is the single highest-value/lowest-effort change in the whole review.

2. **Deduplicate shared reference content into `disbursecloud-schema`.**
   The outstanding-status table appears 4×, payment-method IDs 3× (once wrong — CTR omits Venmo/PayPal), the fee-join chain 4×, `base_uuid()` code 2×, the On-Us-Check/Debit-Override rule 4×. Every duplicate is a place a future correction won't land (this is exactly how the 13/16 swap happened). Restructure: schema owns all enums, DDL, join paths, and shared code snippets; the other skills state *procedure* and say "IDs and joins per disbursecloud-schema." Keep at most a one-line inline reminder of values that gate correctness mid-procedure.

3. **Upload `disbursecloud-schema` and `disbursecloud-cancel-to-reissue-v1` to the claude.ai library.**
   Both exist only in Drive. Schema is the reference the other five enabled skills lean on; CTR is an ops workflow support will actually invoke. (Conversely, if the intent is Drive = master and claude.ai = runtime subset, document that in a README in the skills folder — today there is no manifest saying which copy is authoritative.)

4. **Fix the version-name mismatch trap.**
   Names carry `-v1`/`-v3` and the claude.ai copies were uploaded ~June 22–23, but no skill has an internal version/date/changelog. When a P0 fix above lands, nothing will tell you whether the Drive copy, the claude.ai copy, or the portal implements it. Add a 3-line frontmatter block to every SKILL.md: `version`, `updated`, `verified-against-prod`. Drop the version suffix from *names* on the next upload cycle (stable name + internal version), so triggers don't accumulate stale siblings — that's how `disbursecloud-recon` ended up shadowing manual-v3.

5. **Make the master/sub-skill contract explicit.**
   check-recon documents its caller interface well (company_id, snapshot_id, pre-fetched stop pays, "master owns snapshot insert"). ach-v1 implies snapshot_id but never states who passes it. transcard-v1 has no caller contract at all despite the master fanning out to it. Add an identical "When called by disbursecloud-recon-daily-v3" section to ach-v1 and transcard-v1: inputs, what to skip, return shape.

## P2 — Nice-to-have polish

- **Trigger overlap trim.** "outstanding checks" triggers check-recon-v1, manual-v3, and (until retired) legacy recon. After the legacy retirement, add one disambiguation line to check-recon ("live DB path; for uploaded files use manual-v3") mirroring the daily↔manual cross-reference that already works well.
- **Externalize volatile values.** Fee amounts ($7/day overdraft, $40 NSF, $20 stop, $0.50 VC, $5+1% ID, $35 cap), the 10-row Program-Name→carrier map, Fed holiday list, and "all 76 carriers have `dda_account_number` NULL" are hardcoded in prose. They will rot silently. Move them to `carrier_config`/a fees table (portal reads live), and have skills mark them "illustrative as of 2026-06."
- **Production examples: keep, but label.** The worked examples (TPY18026934, the $6,747.03 bundled reversal, ROBYN OLIVER chain) are the best teaching material in the set — keep them, but prefix with "historical example" so nobody greps production for them expecting current state.
- **Document the month-end fee sweep once.** check-recon and transcard both assert "payee fees swept to DC at month end"; it appears nowhere in schema or the funds-flow doc's recon section. If invoicing (priority #2 in dc-context) will depend on it, it needs a canonical home.
- **The `sep=` CSV quirk, MySQL 25–50 row insert cap, pageSize ≤ 100, and MM/DD/YYYY-vs-ISO date split** are exactly the kind of hard-won gotchas that belong in schema's "always-enforced rules" so they survive skill consolidation.
- **caveman skill**: unrelated to DisburseCloud; no action. The document skills (xlsx/pdf/docx/pptx) are stock; no action.

## Suggested sequence

1. Disable legacy `disbursecloud-recon` (5 minutes, removes the routing hazard).
2. Resolve the four enum questions (P0 1–3, 8) against production in one sitting — a single SQL session answers all of them.
3. Rewrite `disbursecloud-schema` as the single reference (P0 5, 9; P1 2) and stamp it.
4. Patch the five procedure skills to reference schema + add caller contracts (P1 5).
5. Re-upload to claude.ai with frontmatter versioning (P1 3–4).
6. Hand the diff of resolved P0 items to whoever owns the portal — each resolved contradiction is a portal test case.
