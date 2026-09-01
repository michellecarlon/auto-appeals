# FRD: Auto-Appeals — BH Self-Serve Fee Appeal

**Status:** Draft / Discovery
**Author:** Michelle Carlon (PM)
**Audience:** Pod tech lead (primary), VP Engineering (secondary). Describes **what should be built and how it should behave** — not how to build it. Tech design + effort sizing are the tech lead's call from here.
**Selected variant:** Path A (auto-approve on submit) + Path B (Lorikeet AI via Zendesk), counter-based routing, 30-day appeal window.
**Created:** 2026-08-26
**Last Updated:** 2026-08-26
**Related:** [`PRD.md`](./PRD.md) · [`mockups/index.html`](./mockups/index.html)

> **Length cap: 5 pages.** Talkspace RFC house style: short, opinionated, action-biased.
>
> **Single-variant spec.** This FRD describes the selected design only. Alternatives and future phases live in §10.
>
> **No implementation language.** No component names, no service names, no proposed code locations. That level of detail belongs in the tech lead's downstream design doc.
>
> **RFC 2119 verbs** in FRs: **MUST** / **SHOULD** / **MAY**. Priority via P0 / P1 / P2.

---

## 1. Problem Statement

After the 14-day Smart No-Show Billing waiver window closes, clients with no redemption are charged the $125 fee. Today they have one option: open a Zendesk ticket. **7% of all Cx tickets are refund requests for these fees.** Cx agents resolve each case manually — no structured workflow, no consistent outcome, no data captured.

Three compounding problems:

1. **No self-serve path.** Every charged client who contests becomes a Cx ticket. Volume is predictable and high; the cost is entirely agent time.
2. **Cx resolves blind.** Agents have no structured context from the client — just a freeform message. Approval is inconsistent and untracked.
3. **Talkspace loses the data.** The expired-waiver cohort has the highest churn signal in the BH funnel. We know almost nothing about why they miss the window or whether they're about to leave.

This feature replaces the support ticket with a self-serve form that resolves first-time cases instantly and routes repeat cases to Lorikeet AI — while capturing structured research data at every step.

---

## 2. Goals

_Each goal paired with how we'll measure it. Baselines pulled pre-launch from Zendesk and Looker. Full math in [PRD § Success Metrics](./PRD.md#success-metrics)._

- **Cx ticket deflection** — eliminate the "I was charged unfairly" ticket category — **as measured by** % drop in refund-request tickets (currently 7% of all Cx tickets): target **≥ 40% reduction** post-launch (Zendesk tag reporting).
- **Zero-touch first-time resolution** — first-time appeals closed by the system with no agent involvement — **as measured by** Path A auto-resolution rate: target **≥ 95%** (appeals table, `status = auto_approved`).
- **Consistent second-time review** — second-or-more appeals decided by Lorikeet AI via a Cx-defined matrix, not individual agent discretion — **as measured by** Lorikeet fallback rate: target **< 5%** (Zendesk tag `lorikeet-unavailable`).
- **Structured data capture** — every appeal submission contributes research data on the highest-churn-risk BH cohort — **as measured by** form completion rate for Path A: target **≥ 70%** (analytics events).

**Guardrails (any breach triggers pause + investigate):**
- Path A submission rate exceeds 1.5× invoice volume in any 30-day cohort — potential gaming signal.
- Path B volume exceeds 25% of total appeals — suggests counter logic bug or Path A routing failure.
- Path A system-error rate exceeds 1% — should be near zero without Lorikeet dependency.
- Lorikeet fallback rate (Path B) exceeds 10% in any week.

---

## 3. Non-Goals (v1)

- EAP, consumer-pay (B2C), DTE populations — explicitly excluded.
- Appeals for clients still within the 14-day waiver window — they have the existing auto-waiver path.
- Retroactive appeals for fees charged before launch.
- Changing the fee amount or cancellation policy.
- **Fraud detection** — deferred to Phase 2; 365-day counter is the only v1 abuse guard.
- Provider-facing surfaces — providers are fully out of the loop.
- New in-app billing UI — email-only entry point in v1.

---

## 4. User Stories

| ID | Story | Priority |
|---|---|---|
| US-1 | As a **BH client who was charged after the 14-day waiver window expired**, I want a clear self-serve path to contest the fee, so I'm not stuck opening a support ticket for something I feel was unfair. I receive a link in the dunning email. The link leads to a form. I get a decision. | P0 |
| US-2 | As a **first-time appealer**, I want my refund processed immediately on submit, so that the resolution feels real rather than a queue. I have never had an approved appeal in the past 365 days. The system approves me automatically. | P0 |
| US-3 | As a **second-time appealer**, I want to understand upfront that my case requires additional review, so the form doesn't feel like a trap. I see that my prior appeal is on record before I invest time in the form. | P0 |
| US-4 | As a **Cx leader**, I want first-time appeals to resolve with zero agent involvement, so my team's capacity goes to genuinely ambiguous cases rather than routine refunds. | P0 |
| US-5 | As a **Cx leader**, I want second-time appeals routed to a Zendesk queue with all form context attached, so agents aren't asking for information the client already provided. I also want to own the Lorikeet logic matrix without requiring an engineering deploy to change it. | P0 |
| US-6 | As a **Cx agent**, I want to see a client's appeal status in backoffice Live Sessions Status during and after the 30-day appeal window, so I can answer "did my appeal go through?" inquiries without pulling up Zendesk. | P0 |
| US-7 | As **Product**, I want analytics events for every state transition in the appeal flow — link clicked, form submitted, approved, denied, escalated — so I can evaluate feature effectiveness and calculate ticket deflection. | P0 |
| US-8 | As **Product**, I want to configure the appeal window length in backoffice, so that Legal-driven changes don't require an engineering deploy. | P1 |

---

## 5. Functional Requirements

> Single table, sorted P0 → P1. RFC 2119 verbs. Every FR ties to at least one User Story.

| ID | Requirement | Acceptance Criteria | Priority | User Story |
|---|---|---|---|---|
| FR-01 | The system MUST gate appeal eligibility on **all** of: the invoice is a charged no-show / late-cancel fee · the invoice belongs to the requesting member · the current date is within `APPEAL_WINDOW_DAYS` (default: 30) of the invoice creation date. All conditions AND'd at link-click time. | Given an appeal link click, when any condition fails (wrong member, fee not charged, window expired), then the form renders an ineligible state with a Cx contact link. Passing all conditions renders the appropriate form. | P0 | US-1, US-2, US-3 |
| FR-02 | The system MUST route the client to Path A or Path B via a **server-side appeal history lookup** at link-click time. The lookup queries the `appeals` table for `memberId` where `status = approved` AND `approved_at >= NOW() - 365 days`. No approved row → Path A form rendered. One or more approved rows → Path B form rendered, with the most recent `approved_at` date passed for Step 1 display. The form type MUST be set server-side; clients cannot switch between forms by manipulating the URL. | Given a link click by a member with no prior approved appeal in 365 days, the 3-step Path A form is rendered. Given a prior approved appeal on record, the 5-step Path B form is rendered with the prior date shown. | P0 | US-1, US-2, US-3 |
| FR-03 | The appeal link MUST be scoped to a specific `invoiceId`. The link token MUST be non-transferable. An invalid, expired, or already-used token MUST render an error state — not a blank page or a different client's form. | Given a manipulated, expired, or foreign-invoice token, the system renders a closed/error state and no form data is shown. | P0 | US-1 |
| FR-04 | On Path A submit, the system MUST re-validate eligibility and appeal history before taking any action (idempotency check). If the member gained an approved appeal between link-click and submit, Path A approval MUST be blocked and the member MUST see a "requires review" error directing them to re-enter the flow. | Given a concurrent appeal that is approved between link-click and submit, the idempotency check catches the conflict. No duplicate refund is issued. | P0 | US-2, US-4 |
| FR-05 | On Path A submit, the system MUST call Stripe directly to issue the $125 refund. No Lorikeet call. No Cx involvement. The system MUST mark the auto-appeals counter as used for this member only **after** the Stripe call succeeds. The counter MUST NOT be marked used on a failed or pending Stripe response. | Given a successful Stripe refund on Path A submit, the appeals counter is marked used and the client sees the approval screen within ~5 seconds. Given a Stripe failure, the counter is not consumed and the error path (FR-06) fires. | P0 | US-2, US-4 |
| FR-06 | If the Stripe refund call fails on a Path A submit, the system MUST write the appeal with `status = pending_manual`, route it to a Cx escalation queue tagged `path-a-fallback`, and render the client a "we'll review within 3 business days" screen. The appeal counter MUST NOT be consumed. This SHOULD be a near-zero-rate event; volume above 1% in any week triggers investigation. | Given a Stripe failure on Path A, the client sees the 3-day pending screen. The Cx queue receives a tagged ticket with full form context. No silent failures. Counter not consumed. | P0 | US-2, US-4 |
| FR-07 | On Path B submit, the system MUST create a **structured Zendesk ticket** containing: `memberId`, `invoiceId`, `feeAmount`, `sessionDate`, `priorAppealDate`, `appealNarrative` (Step 2 text), `behavioralFacts` (Step 3 structured answers), `matchQuality` (Step 4 answers), `exceptionJustification` (Step 5 radio + textarea). The ticket MUST be tagged for Lorikeet pickup. | Given a Path B submission, a Zendesk ticket is created with all required fields. The ticket appears in the Lorikeet-monitored queue. Client receives the pending confirmation email (FR-11). | P0 | US-3, US-5 |
| FR-08 | If Lorikeet AI is unavailable when a Path B ticket is created, the system MUST route the ticket to a manual Cx review queue tagged `lorikeet-unavailable`. The client-facing experience MUST be identical to the standard Path B pending state. Same 3–5 business day SLA. | Given Lorikeet unavailable, the Cx queue receives the ticket within 2 minutes. The client screen and confirmation email are indistinguishable from a normal Path B submission. | P0 | US-3, US-5 |
| FR-09 | The **auto-appeals counter** MUST be independent of the auto-waiver counter. A client's waiver redemption history MUST NOT affect their appeal path. A **denied** appeal MUST NOT consume the counter — the counter is marked used only on an **approved** appeal. | Given a client who redeemed the waiver, their first appeal routes to Path A. Given a denied appeal (any path), the client's counter remains at its prior state and their next appeal routes accordingly. | P0 | US-1, US-2, US-3 |
| FR-10 | The system MUST add an appeal CTA block to the existing `newInvoiceCopay` dunning email template. The block MUST include: a soft-framed header, a brief description, and a single CTA button linking to the scoped appeal URL. The existing email body MUST remain unchanged. | Given an invoice created on Day 15, the dunning email contains the appeal CTA block. No other copy changes to the existing template. | P0 | US-1 |
| FR-11 | The system MUST send the following transactional emails: (a) **Path A approval** — within ~60 seconds of Stripe refund success; (b) **Path B submission confirmation** — on Zendesk ticket creation, includes reference number and response-by date (5 business days); (c) **Path B approved** — sent by Lorikeet on approval; (d) **Path B denied** — sent by Lorikeet on denial, includes escalation instruction. Copy: [PRD § Notification Copy](./PRD.md#notification-copy). | Given each state transition, the corresponding email fires within the stated SLA. No notification is sent for Path A until the Stripe refund confirms. | P0 | US-1, US-2, US-3 |
| FR-12 | The Cx agent view MUST surface a client's appeal status via backoffice Live Sessions Status. Four new status labels are required (§8). Existing 8 waiver-state labels are unchanged. | Given a client who submitted a Path A or Path B appeal, Live Sessions Status shows the correct new label. Given a denial, status shows `charged - appeal denied`. Given an approval, status resolves to refunded/voided (no separate label). | P0 | US-6 |
| FR-13 | The system MUST emit analytics events for every appeal flow state transition: appeal link clicked · eligibility check result (eligible / ineligible / window closed) · form started (Path A / Path B) · form abandoned · form submitted · Path A approved · Path A fallback triggered · Path B ticket created · Lorikeet decision (approved / denied / escalated) · Lorikeet fallback triggered. Events MUST include `memberId`, `invoiceId`, and `path` (A / B) as attributes. | Given any state transition, the corresponding event fires and is queryable in the analytics platform. Events can be used to calculate form completion rate, ticket deflection rate, and Lorikeet fallback rate. | P0 | US-7 |
| FR-14 | The system MUST store full form responses for both paths in the internal data warehouse, keyed by `memberId` and `invoiceId`. Storage MUST comply with data retention and PHI handling policies (Legal review required — see OQ-4). | Given any completed form submission, all form fields are written to the warehouse. Data is queryable by the named step owners in the PRD data routing table. | P1 | US-7 |
| FR-15 | The appeal window length (`APPEAL_WINDOW_DAYS`, default: 30) MUST be configurable in backoffice without an engineering deploy. Changes take effect on the next eligibility check. In-flight appeals opened under the prior config MUST complete under their original window. | Given a config change to `APPEAL_WINDOW_DAYS`, new link-clicks reflect the new window. Links already in circulation with the prior window retain their original expiry. | P1 | US-8 |

---

## 6. User Flows

### Current (baseline)

1. Client's 14-day waiver window expires without redemption. Stripe invoice created on Day 15.
2. Client receives `newInvoiceCopay` dunning email. No appeal path exists.
3. Client who feels the charge was unfair contacts support via Zendesk.
4. Cx agent reviews the case, decides to refund or hold per existing authority matrix.
5. No structured data is captured. Outcome varies by agent.

### Proposed — Path A (first-time appeal)

| Step | Event |
|---|---|
| **Day 15** | Invoice created. `newInvoiceCopay` dunning email fires with new appeal CTA block. |
| **Day 15–45** | Client clicks appeal link. Server validates eligibility. No prior approved appeal found → 3-step Path A form rendered. |
| **Submit** | Idempotency check passes. System calls Stripe → refund issued. Auto-appeals counter marked used. |
| **~60 sec post-submit** | Client sees approval screen. Approval email sent. |
| **Backoffice** | Session status → `charged - appealed` → resolves to refunded. |

### Proposed — Path B (second-or-more appeal)

| Step | Event |
|---|---|
| **Day 15** | Same dunning email with appeal CTA. |
| **Day 15–45** | Client clicks link. Prior approved appeal found → 5-step Path B form rendered with prior appeal date shown in Step 1. |
| **Submit** | Idempotency check passes. Structured Zendesk ticket created. Client sees pending screen. Confirmation email sent with reference number. |
| **3–5 business days** | Lorikeet reviews ticket, applies Cx logic matrix → approve or deny. Outcome email sent. |
| **Backoffice** | Session status → `charged - appealed` → resolves to refunded (if approved) or `charged - appeal denied` (if denied). |

### Edge cases & error states

| Scenario | Expected Behavior |
|---|---|
| Client clicks appeal link after Day 45 | Ineligible state rendered. Cx contact link shown. No form. |
| Client submits Path A but gains an approved appeal between click and submit | Idempotency check blocks the auto-approve. Client sees "requires review" screen and is prompted to re-enter the flow. |
| Stripe refund fails on Path A | Appeal written as `pending_manual`. Cx queue receives `path-a-fallback` ticket. Client sees 3-day pending screen. Counter not consumed. |
| Lorikeet unavailable when Path B ticket is created | Ticket routes to manual Cx queue tagged `lorikeet-unavailable`. Client experience unchanged. |
| Client submits an appeal while a prior appeal for the same invoice is still pending | Idempotency check on `invoiceId` prevents duplicate submission. Client is shown current pending status. |
| Client denied on Path B and escalates via email reply | Escalation treated as open Zendesk ticket. Cx handles per existing authority matrix. |
| Client asks "did my appeal go through?" during Path B review | Cx uses reference number lookup macro. Path A vs. Path B designation not disclosed to client. |
| Cx logic matrix update required | Cx leadership updates the matrix in Lorikeet configuration. No engineering deploy required. |

---

## 7. Constraints

- **Population:** BH (behavioral health, payer-covered) only. EAP / B2C / DTE explicitly excluded.
- **Standalone product:** This feature operates independently of Smart No-Show Billing. A client does not need to have been in the Smart No-Show Billing cohort to access appeals.
- **Compliance:** State-level rules on refund windows and consumer-facing billing actions must be cleared with Legal before launch. PHI implications of storing appeal narratives require compliance review (OQ-4).
- **Pricing:** Client-facing fee is **$125**. The auto-appeals feature does not change the fee amount.
- **No in-app billing UI in v1** — email-only entry point. In-app appeal surfaces deferred.
- **Cx logic matrix:** Engineering builds the Path B form and Zendesk ticket structure. The matrix itself is owned entirely by Cx leadership and lives in Lorikeet configuration.

---

## 8. Dependencies

| Dependency | Type | Notes |
|---|---|---|
| Stripe refund API | External | Path A direct refund on submit. Path B Lorikeet-triggered refund on approval. Must confirm 90-day refund window allows for 30-day appeal + review period. |
| Lorikeet AI + Zendesk integration | External / Lorikeet team | Path B ticket creation, Lorikeet pickup mechanism (poll / webhook / tag), and outcome write-back. **Open dependency — OQ-1.** |
| Cx logic matrix | Cross-functional (Cx leadership) | Path B approval logic. Cx must define matrix before Path B can be built. **Prerequisite — OQ-2.** |
| Existing `newInvoiceCopay` dunning template | Existing internal | New CTA block appended. No other copy changes. |
| `appeals` table (or equivalent) | New internal data model | Stores appeal state, `memberId`, `invoiceId`, `approved_at`, `status`. Counter logic derived from this table. **Engineering to confirm data model — OQ-5.** |
| Analytics event infrastructure | Existing internal | 13 new events required (FR-13). |
| Backoffice Live Sessions Status | Existing internal | 4 new status labels required (FR-12, §8). |
| Legal / Compliance review | Cross-functional | Appeal window length, state-level refund rules, PHI retention for narratives. **Gates launch — OQ-3, OQ-4.** |
| Email infrastructure | Existing internal | 4 new transactional email templates (FR-11). |

### Backoffice — New Session Status Labels

4 new labels required. Existing 8 waiver-state labels unchanged.

| Status label | State | New? |
|---|---|---|
| Member No Show - waiver pending + X days remaining | Waiver window open | Existing |
| Member Late Cancel - waiver pending + X days remaining | Waiver window open | Existing |
| Member No Show - waiver redeemed | Rebooked within window | Existing |
| Member Late Cancel - waiver redeemed | Rebooked within window | Existing |
| Member No Show - waiver expired (charged) | Window closed, no appeal yet | Existing |
| Member Late Cancel - waiver expired (charged) | Window closed, no appeal yet | Existing |
| Member No Show - charged | Charged, no waiver offer available | Existing |
| Member Late Cancel - charged | Charged, no waiver offer available | Existing |
| **Member No Show - charged - appealed** | Appeal submitted, pending decision | **New** |
| **Member Late Cancel - charged - appealed** | Appeal submitted, pending decision | **New** |
| **Member No Show - charged - appeal denied** | Appeal resolved as denied | **New** |
| **Member Late Cancel - charged - appeal denied** | Appeal resolved as denied | **New** |

---

## 9. Open Questions

| # | Question | Owner | Status |
|---|---|---|---|
| OQ-1 | How does Lorikeet receive and act on Path B Zendesk tickets? Poll, webhook, or specific ticket tag/field? What is the trigger mechanism and SLA guarantee? **Gates Path B build.** | Engineering + Lorikeet team | Open |
| OQ-2 | What are the input signals and decision thresholds in the Cx logic matrix? Who owns definition, and what is the target approval rate? No matrix = no Path B. **Gates Path B build.** | Cx leadership | Open |
| OQ-3 | Do state-level consumer protection rules affect the maximum appeal window (currently 30 days)? Does the deferred-invoice + 30-day refund window hold under regulated states? **Gates launch.** | Legal / Compliance | Open |
| OQ-4 | How long do we retain appeal narratives? Are narratives PHI if they contain health context? Retention policy and compliance review required before data is written to warehouse. **Gates FR-14.** | Legal / Compliance | Open |
| OQ-5 | Where does the auto-appeals counter live? Is it a field on the member record, a separate `appeals` table, or derived from an event log? Engineering to confirm data model before FR-02, FR-05, FR-09 are built. | Engineering | Open |
| OQ-6 | What is the Zendesk ticket schema expected by Lorikeet for Path B? Does a new ticket type / tag need to be created, or does this slot into the existing `no-show-fee` tag with additional fields? | Engineering + Lorikeet team | Open |

Resolved: waiver counter independence confirmed (separate appeals table, not derived from waiver redemptions). Counter consumes on approve only (denial leaves counter untouched). Path A has no Lorikeet dependency (direct Stripe call). Cx logic matrix owned by Cx, not engineering. Path A vs. Path B designation not disclosed to client.

---

## 10. Out of Scope (Future Phases)

### Phase 2 — Fraud detection
- Pattern detection for clients who submit narratives that are templated, minimal-quality, or high-frequency across invoices. v1 rate-limit is the 365-day counter; structured fraud detection deferred.

### Phase 2 — In-app appeal surface
- "Appeal this charge" card in the client billing tab. v1 is email-entry-only.

### Phase 2 — Appeals for non-BH populations
- EAP, B2C, DTE — separate scoping work. Not a config flip.

### Expansion (post-launch)
- Tuning `APPEAL_WINDOW_DAYS` from Legal feedback — config change per FR-15.
- Exposing Lorikeet matrix approval-rate data to Cx leadership for tuning — reporting work.

---

## Appendix

### Roles & personas (reference)

| Role / sub-context | Primary action | Technical level |
|---|---|---|
| **BH client (first-time appealer)** | Submit 3-step form; receive auto-approval in ~60 seconds | Low |
| **BH client (second-time appealer)** | Submit 5-step form; receive Lorikeet decision in 3–5 days | Low |
| **Cx agent** | Field "did my appeal go through?" inquiries; resolve Path A fallback and Lorikeet-escalated tickets | Low–Medium |
| **Cx leader** | Define and maintain Lorikeet logic matrix; monitor approval rates | Medium |
| **Product** | Monitor success metrics and guardrails; tune `APPEAL_WINDOW_DAYS`; review weekly data digest | Medium |

### References

- **PRD** (full business case, decisions log, policy table, notification copy): [`PRD.md`](./PRD.md)
- **Annotated UX mockups**: [`mockups/index.html`](./mockups/index.html)
  - [`01-appeal-trigger-email.html`](./mockups/01-appeal-trigger-email.html) — Dunning email with appeal CTA
  - [`02-first-appeal-form.html`](./mockups/02-first-appeal-form.html) — Path A (3-step)
  - [`03-auto-approved.html`](./mockups/03-auto-approved.html) — Path A approval + confirmation
  - [`04-second-appeal-form.html`](./mockups/04-second-appeal-form.html) — Path B (5-step)
  - [`05-manual-review-pending.html`](./mockups/05-manual-review-pending.html) — Path B Lorikeet review outcomes
- **Talkspace RFC house style**: `~/code/Repos/engineering/rfc-guidelines.md`
