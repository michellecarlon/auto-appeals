# Auto-Appeals

**Status:** Draft
**Author:** Michelle Carlon + Claude
**Population:** BH (behavioral health, payer-covered) only

---

## Background

**7% of all Cx tickets are refund requests for late-cancel and no-show fees.** These tickets land in the queue after the 14-day waiver window has closed and the client has already been charged. Today there is no self-serve path — every one of these clients opens a Zendesk ticket, and Cx agents resolve each case manually with no structured workflow and no consistent data capture.

This feature addresses that cohort specifically: clients who missed the waiver window, or who are not part of the Smart No-Show Billing cohort, received the charge, and want to contest it.

---

## TL;DR

When the 14-day waiver window closes without redemption, the $125 no-show / late-cancel fee hits the client's account. A meaningful share of those clients will feel the charge was unjust — they missed the window for a real reason, didn't understand the offer, or simply didn't have the bandwidth to rebook in time. Today they open a Zendesk ticket; Cx agents resolve each case within existing refund authority, with no structured data capture and no consistent outcome.

Auto-Appeals replaces that dead-end with a self-serve form, governed by an **auto-appeals counter** that is independent of the waiver counter:

1. **A structured appeal path for every charged client.** One link in the dunning email; one form; a clear answer.
2. **First-time appeal → auto-approved on submit.** Regardless of prior waiver redemption status, the first use of the auto-appeals counter is always approved. The system issues the refund automatically — no Lorikeet, no Cx involvement. Answer in ~60 seconds.
3. **Second-or-more appeal → Lorikeet AI review.** If the client has already used their auto-appeals counter in the past 365 days, they get a higher-friction form and a structured Zendesk ticket routed to Lorikeet. Lorikeet applies a Cx-built logic matrix to decide refund or denial.

The form also doubles as a research instrument. Every step captures data the auto-waiver path never surfaces — narrative mindset, platform signal, match quality, forward intent. Refunds are the visible outcome; data is the deliverable.

---

## Timeline — appeal path, end to end

```
   ┌─────────┬──────────┬──────────────────────────────────────────────┐
   │  DAY 0  │  DAY 15  │  APPEAL WINDOW (Day 15 → Day 45)             │
   │         │          │                                               │
   │ Missed  │ Window   │ Dunning email fires with "Appeal this fee"    │
   │ session │ expires  │ CTA. Client submits form any time in window.  │
   └────●────┴────●─────┴──────────────────────────────────────────●───┘
                         Day 15+                               Day 45+
                         Invoice                               Appeal window
                         created                              closes
```

Two branches at submission, determined by the **auto-appeals counter** (independent of waiver status):

```
┌─────────────────────────────────────┐  ┌──────────────────────────────────────┐
│ PATH A — FIRST-TIME APPEAL           │  │ PATH B — SECOND-OR-MORE APPEAL       │
│                                     │  │                                      │
│ Auto-appeals counter unused in      │  │ Auto-appeals counter already used    │
│ past 365 days. Waiver redemption    │  │ once in the past 365 days.           │
│ history does NOT affect eligibility. │  │                                      │
│                                     │  │                                      │
│ • 3-step form, ~2 minutes           │  │ • 5-step form, ~5–7 minutes          │
│ • Auto-approved on submit           │  │ • Structured Zendesk ticket created  │
│ • No Lorikeet, no Cx involvement    │  │ • Lorikeet reviews via logic matrix  │
│ • Refund issued within ~60 seconds  │  │ • 3–5 business day response          │
│ • Confirmation email same day       │  │ • ~30–40% expected approval rate     │
│ • Auto-appeals counter consumed     │  │ • Counter NOT reset if approved      │
└─────────────────────────────────────┘  └──────────────────────────────────────┘
```

---

## Problem

After the 14-day window closes without redemption:

- **Client receives a dunning email + Stripe charge.** No path forward except contacting support.
- **Cx receives the ticket.** Agents resolve within existing authority, but with no structured workflow, no consistent data captured, and no time SLA.
- **Talkspace loses the data.** Why did the client miss the window? What was their relationship with their therapist? Were they about to churn regardless? This cohort has the highest churn signal in the system — and we know almost nothing about them.

**47% of clients charged a no-show fee never book another Talkspace session.** The expired-window cohort is the highest-risk subset of that group. A structured appeal path recovers some of them while capturing the data to understand the rest.

---

## Scope

This feature covers **only clients who have already missed the 14-day waiver window and have been charged the no-show / late-cancel fee.** Clients still within the waiver window are not in scope — they have the existing auto-waiver path. The primary goal is reducing the 7% of Cx tickets that are refund requests for these fees.

## Goals

1. **Reduce Cx ticket volume** on the "I was charged unfairly" category — the primary success criterion.
2. **Auto-resolve first-time appeals with zero Cx touch** — system approves and refunds on submit, no agent required.
3. **Route repeat appeals to Lorikeet AI** via structured Zendesk ticket, using a Cx-defined logic matrix to approve or deny — replacing fully manual Cx review.
4. **Capture structured data** from the highest-churn-risk cohort in the BH funnel.

## Non-goals

- Changing the no-show / late-cancel fee amount.
- Appeals for clients still within the 14-day waiver window (they have the auto-waiver path).
- Any population other than BH (EAP, consumer, DTE explicitly excluded).
- Fraud detection — deferred to Phase 2.
- Retroactive appeals for fees charged before this feature launches.
- Provider-facing surfaces — providers are fully out of the loop.

---

## Auto-Appeals Counter

The auto-appeals counter is a **separate tracking mechanism from the auto-waiver counter.** The two are independent:

- A client who redeemed the auto-waiver still has a fresh auto-appeals counter — their first appeal is Path A.
- A client who never used the auto-waiver but has already filed one approved appeal in the past 365 days is on Path B for their next appeal.

| Counter state | Appeal path |
|---|---|
| Auto-appeals counter unused in past 365 days | **Path A** — auto-approved on submit |
| Auto-appeals counter used (approved appeal) in past 365 days | **Path B** — Lorikeet AI review via Zendesk |
| Prior appeal was denied | Does not consume the counter — client remains on Path A |

The counter tracks **approved appeals only.** Denials do not consume eligibility.

## Eligibility

| Condition | Result |
|---|---|
| Fee was charged (14-day window expired without redemption) | Eligible to access appeal form |
| Submitting within 30 days of invoice date | Eligible |
| Submitting more than 30 days after invoice date | Ineligible — form shows closed state, Cx contact link shown |
| Auto-appeals counter unused in past 365 days | **Path A** — first-time, auto-approved on submit (waiver history irrelevant) |
| Auto-appeals counter used (approved appeal) in past 365 days | **Path B** — Lorikeet AI review via structured Zendesk ticket |
| Prior appeal was denied | Path A still applies (denial does not consume the counter) |
| Client still within 14-day waiver window | Not yet eligible — redirect to rebook CTA |

---

## User Journey

The form a client receives is determined at the moment they click the appeal link — by a server-side lookup of their appeal history. There is no client-side branching; the form rendered is already the correct one.

### Routing logic (server-side, on link click)

```
Client clicks appeal link in dunning email
        │
        ▼
Backend receives invoiceId + memberId from link
        │
        ▼
Check 1: Is this invoice eligible?
  - Fee charged (14-day window expired)?  → yes: continue
  - Within 30-day appeal window?          → no:  render "window closed" state with Cx contact link
        │
        ▼
Check 2: Does this member have an approved appeal
         in the past 365 days?
  - No approved appeal on record          → render PATH A form
  - Approved appeal found in past 365 days → render PATH B form
```

**What counts as a prior approved appeal:** any appeal where the system or Lorikeet issued a refund. Denied appeals, pending appeals, and Path A system-error fallbacks that Cx later approved are all checked against the same appeals table. Waiver redemption history is **not** checked here.

---

### Path A — Client has no prior appeal

**Trigger:** No approved appeal on file in past 365 days (regardless of waiver history).

```
1. Client receives dunning email with "Appeal this charge" CTA
2. Client clicks link → backend checks appeal history → no prior approved appeal found
3. System renders the 3-step Path A form
4. Client completes form (~2 min):
     Step 1 — What happened (free-form narrative, 150–600 chars)
     Step 2 — That day (4 structured radio questions)
     Step 3 — Looking ahead (optional textarea + required acknowledgment checkbox)
5. Client submits
6. Backend re-validates eligibility (idempotency check)
7. Backend calls Stripe directly → $125 refund issued
8. Backend marks auto-appeals counter as used for this member
9. Backoffice session status → "charged - appealed" → resolves to refunded
10. Client sees approval confirmation screen (~2–5 seconds after submit)
11. Confirmation email sent within ~60 seconds
```

**Outcome:** Refund issued. Counter consumed. No Lorikeet call. No Cx involvement.

**Error path:** If the Stripe call fails, the appeal is written with status `pending_manual`, routed to the Cx escalation queue tagged `path-a-fallback`, and the client sees a "we'll review within 3 business days" screen. Counter is NOT consumed until refund succeeds.

---

### Path B — Client has a prior successful appeal

**Trigger:** Approved appeal found in past 365 days.

```
1. Client receives dunning email with "Appeal this charge" CTA
2. Client clicks link → backend checks appeal history → prior approved appeal found
3. System renders the 5-step Path B form, with prior appeal date pre-loaded for Step 1 display
4. Client completes form (~5–7 min):
     Step 1 — Prior appeal acknowledgment (informational + confirmation radio)
     Step 2 — What happened this time (free-form narrative, 300–800 chars)
     Step 3 — That day (4 structured radio questions — same as Path A)
     Step 4 — You and your therapist (3 radio questions: match quality, rebooking intent, provider follow-up)
     Step 5 — Make your case (required exception radio + optional textarea + acknowledgment checkbox)
5. Client submits
6. Backend re-validates eligibility (idempotency check)
7. Backend creates structured Zendesk ticket with full form context
8. Backoffice session status → "charged - appealed"
9. Client sees "we received your appeal" pending confirmation screen
10. Confirmation email sent with reference number and response-by date
11. Lorikeet picks up Zendesk ticket → applies Cx logic matrix → approves or denies
     → Approved: Lorikeet calls Stripe, sends approval email, status resolves to refunded
     → Denied: Lorikeet sends denial email, status → "charged - appeal denied"
     → Escalated: ticket routed to Cx agent queue for manual review
```

**Outcome:** Lorikeet decides. Counter is not reset on approval. Cx only involved if Lorikeet escalates.

**Error path:** If Lorikeet is unavailable, ticket stays in Zendesk and routes to manual Cx queue tagged `lorikeet-unavailable`. Same 3-day SLA. Client-facing experience is identical to the standard pending state.

---

## Users & Stories

### Client (primary)

- **As a BH client who was charged after my 14-day window expired,** I want a clear path to contest the fee, so that I'm not stuck on hold with support for something I feel was unfair.
- **As a first-time appealer,** I want my refund to be processed immediately, so that the resolution feels real rather than theoretical.
- **As a second-time appealer,** I want to understand why this time requires more review, so that the process feels fair rather than arbitrary.
- **As any appealing client,** I want a reference number and email confirmation, so that I know the system received my request.

### Cx leader

- **As a Cx leader,** I want first-time appeals to resolve with zero agent involvement, so that my team's capacity goes to second-time reviews and edge cases rather than routine refunds.
- **As a Cx leader,** I want second-time appeals routed to a dedicated queue with all form context attached, so that agents don't have to ask for information the client already provided.

### Product / Research

- **As a product manager,** I want structured data from every appeal submission, so that I can understand why clients miss the waiver window and improve future retention interventions.

---

## Policy

| Question | Answer |
|---|---|
| What triggers the appeal path? | A Stripe invoice created on Day 15 (window expired). The appeal CTA is included in the existing `newInvoiceCopay` dunning email. |
| How long can a client wait to appeal? | 30 days from invoice date. After Day 45, the form shows an ineligible state with a Cx contact link. |
| What determines first- vs. second-time path? | The **auto-appeals counter** — whether the client has an approved appeal in the past 365 days. Waiver redemption history is irrelevant. Denied appeals do not consume the counter. |
| Does an approved first-time appeal consume the auto-appeals counter? | **Yes.** The client's counter is marked used. They move to Path B for any appeal within the next 365 days. The waiver counter is unaffected. |
| Does an approved second-time appeal reset the 365-day clock? | **No.** Path B approval is at Lorikeet's discretion (per the Cx logic matrix). The counter remains consumed; no reset. |
| Who decides second-time appeals? | **Lorikeet AI**, applying a logic matrix defined by Cx leadership. No manual Cx review unless Lorikeet is unavailable. |
| What's the expected approval rate on second-time appeals? | Target ~30–40%. Determined by the Cx logic matrix, not individual agent discretion. |
| Does the provider see or affect the appeal? | No. Providers are fully out of the loop. |
| What if Lorikeet AI is unavailable during a Path B appeal? | Appeal queues for manual Cx review. Client sees a "We'll review your request within 3 business days" confirmation. No silent failures. |
| Is Lorikeet involved in Path A? | **No.** Path A is auto-approved by our system on submit. No Lorikeet call, no Cx involvement. |

---

## Form Design

### Path A — First-time appeal (3 steps)

**Guiding principle:** Friction comes from narrative depth, not gatekeeping. Every required field earns us data; nothing screens for "valid" reasons. The form is a research instrument as much as a refund path. The system approves every submission — the form's depth is the rate-limit.

| Step | Label | Goal | Key fields |
|---|---|---|---|
| 1 | What happened | Capture unprimed narrative before any structure leads the client | Free-form textarea, 150–600 chars required |
| 2 | That day | Capture platform signal and behavioral facts | 4 structured radio questions (reminder receipt, app usage, cancel attempt, booking intent) |
| 3 | Looking ahead | Forward intent + required acknowledgment | 1 optional textarea ("what would help"), required checkbox |

**Time to complete:** ~2 minutes  
**Decision:** Auto-approved on submit by the system. No Lorikeet call. No Cx involvement. Refund issued within ~60 seconds.

### Path B — Second-or-more appeal (5 steps)

**Guiding principle:** The client has already used their auto-appeals counter. This path communicates that clearly — not punishingly — while requiring them to do more work. Lorikeet AI is the decision-maker, applying a Cx-defined logic matrix. The form provides all context Lorikeet needs; no Cx agent reads it unless Lorikeet is unavailable.

| Step | Label | Goal | Key fields |
|---|---|---|---|
| 1 | Prior appeal acknowledgment | Set expectations; confirm understanding of their counter history | Informational + required confirmation radio |
| 2 | What happened this time | Higher-minimum narrative (more context required for Lorikeet) | Free-form textarea, 300–800 chars required |
| 3 | That day | Same behavioral facts as Path A | 4 structured radio questions |
| 4 | You and your therapist | Capture match quality + clinical signal | 3 radio questions (match quality, rebooking intent, provider follow-up) |
| 5 | Looking ahead | Forward intent + exception justification + acknowledgment | 1 required radio ("why this is different"), 1 optional textarea, required checkbox |

**Time to complete:** ~5–7 minutes  
**Decision:** Lorikeet AI applies the Cx logic matrix. Structured Zendesk ticket created on submit with full form context. 3–5 business day response. Expected approval rate: ~30–40%.

---

## Lorikeet AI Integration

Lorikeet is involved in **Path B (second-or-more) appeals only.** Path A is handled entirely by our system.

### Path B flow

1. Client submits the 5-step form.
2. Our backend validates eligibility (confirms counter is used in past 365 days).
3. Backend creates a **structured Zendesk ticket** containing all form context Lorikeet needs:
   - `memberId`, `invoiceId`, `feeAmount` ($125), `sessionDate`
   - `appealNarrative` (Step 2 text)
   - `behavioralFacts` (Step 3 structured answers)
   - `matchQuality` (Step 4 answers)
   - `exceptionJustification` (Step 5 radio + textarea)
   - `priorAppealDate` (date of the counter-consuming approved appeal)
4. Lorikeet reviews the Zendesk ticket and applies the **Cx-defined logic matrix** to decide approve or deny.
5. Lorikeet issues the Stripe refund (if approved) or sends the denial (if denied).
6. Client receives outcome email within 3–5 business days.

**The Cx logic matrix** is defined and maintained by Cx leadership. Engineering does not own approval logic. The matrix lives in Lorikeet's configuration; product/Cx own it.

**Path B error handling:**
- Lorikeet unavailable: ticket routes to manual Cx review queue. Client receives "We'll review within 3 business days" screen.
- Stripe refund failure (card closed, etc.): Cx manually resolves; logged in Zendesk.

### Path A flow (no Lorikeet)

1. Client submits the 3-step form.
2. Our backend validates eligibility (counter unused in past 365 days).
3. Backend issues the Stripe refund directly.
4. Client sees the auto-approved screen; confirmation email fires within ~60 seconds.
5. Auto-appeals counter marked as used.

**What we store:** Full form responses stored in our own data warehouse for both paths.

---

## Data Routing (what we learn)

Each step routes to a named owner for weekly review:

| Step | Data captured | Owner |
|---|---|---|
| Step 1 (narrative) | Unprimed mindset, stated reasons, disengagement signals | Cx + Product weekly review |
| Step 2 (behavioral facts) | Notification efficacy, platform delivery gaps | Engineering reliability |
| Step 4 (match quality) — Path B only | Therapeutic alliance proxy, provider follow-up behavior | Clinical Operations |
| Step 5 / Step 3 (forward intent) | Churn intent, "what would help" open text | Growth + Research |

---

## Cx Operational Rules

| Scenario | Rule |
|---|---|
| Path B — Lorikeet approves | Lorikeet issues Stripe refund and sends approval email. Cx not involved. Counter NOT reset. |
| Path B — Lorikeet denies | Lorikeet sends denial email. Client may escalate via reply; treated as open Zendesk ticket. Cx handles escalation per existing authority. |
| Path B — Lorikeet unavailable | Zendesk ticket routes to manual Cx review queue. Cx resolves within 3 business days. Same refund authority as current matrix. |
| Path A — system error on submit | Cx reviews and resolves within 3 business days. System should not have a failure path for Path A — investigate if volume appears. |
| Client submits appeal after 30-day window | Form shows closed state with Cx contact link. Cx handles per existing matrix. |
| Client was charged before appeal form launched | No retroactive self-serve path. Cx handles normally. Not in scope for v1. |
| Client asks "did my appeal go through?" during Path B review | Zendesk macro available with reference number lookup. Do not disclose Path A vs. Path B designation. |
| Cx logic matrix update | Cx leadership owns and updates the matrix in Lorikeet configuration. No engineering deployment required for matrix changes. |

---

## Notification Copy

### Dunning email addition (newInvoiceCopay — existing template)

New CTA block added to the bottom of the existing dunning email, above the footer:

> **Think this charge was a mistake?**
> If you believe this fee was applied in error, or if something prevented you from rebooking in time, you can submit an appeal. Most appeals are reviewed within minutes.
>
> [Appeal this charge →]

The appeal link is scoped to the specific invoice ID — non-transferable.

### First-time approval email

Subject: **Your $125 fee has been waived**

> Hi [First name],
>
> We reviewed your appeal and waived the $125 fee from your [session date] session. You won't see this charge on your account.
>
> Take care.
>
> — The Talkspace Team

### Second-time submission confirmation email

Subject: **We received your appeal — reference [ID]**

> Hi [First name],
>
> We received your appeal for the $125 fee from your [session date] session. Our team will review it and email you by [date, 5 business days out].
>
> Your reference number is [ID].
>
> — The Talkspace Team

### Second-time approved email

Subject: **We've reviewed your appeal**

> Hi [First name],
>
> We've waived the $125 fee from your [session date] session. You won't see this charge on your account.
>
> — The Talkspace Team

### Second-time denied email

Subject: **We've reviewed your appeal**

> Hi [First name],
>
> We reviewed your appeal for the $125 fee from your [session date] session and aren't able to waive it this time. The $125 charge will remain on your account.
>
> If you'd like to discuss this further, reply to this email and our support team will follow up.
>
> — The Talkspace Team

---

## Success Metrics

### Primary
- **Cx ticket reduction:** % drop in refund-request tickets (currently 7% of all tickets) after launch. Target: ≥40%.
- **Path A auto-resolution rate:** % of eligible first-time appeals resolved by the system with zero Cx touch. Target: ≥95% (no Lorikeet dependency; failure rate should be near zero).

### Secondary
- **Form completion rate (first-time):** % who start Step 1 and reach submit. Target: ≥70%.
- **Form completion rate (second-time):** % who start Step 1 and reach submit. Expected lower — monitor for floor.
- **Second-time appeal approval rate:** % of manually reviewed second-time appeals approved. Baseline TBD post-launch.
- **Lorikeet fallback rate (Path B):** % of second-or-more appeals that fall back to manual Cx due to Lorikeet unavailability. Target: <5%.
- **Data quality:** % of first-time narratives ≥150 chars. Monitor for "just enough to submit" gaming.

### Guardrails (pause and investigate)
- Path A submission rate exceeds 1.5× the invoice volume within any 30-day cohort (potential gaming signal).
- Path B volume exceeds 25% of total appeals (suggests counter logic has a bug or first-time path isn't surfacing correctly).
- Lorikeet fallback rate (Path B) exceeds 10% in any week.
- Path A system-error rate exceeds 1% (should be near zero without Lorikeet dependency).

---

## Risks

| Risk | Mitigation |
|---|---|
| Clients game Path A with minimal-quality narratives | 150-char minimum on Step 1; acceptable risk in v1 — the form depth is the rate-limit, not a rubric |
| Lorikeet outage creates Cx backlog for Path B | Fallback manual queue with 3-day SLA; Cx briefed on backup flow before launch |
| Cx logic matrix is poorly calibrated at launch | Cx leadership owns matrix; approval rate monitored weekly; matrix can be updated in Lorikeet config without engineering deploy |
| Path B feels punitive and accelerates churn | Acknowledgment copy is empathetic; denial email includes escalation option; approval rate monitored |
| Appeal link shared or discovered before charge | Link is scoped to a specific invoice ID — non-transferable. Invalid invoice ID = form shows error state |
| 30-day window creates billing reconciliation complexity | Stripe refunds are possible within 90 days; 30 days well inside that window |
| Clients confused about their counter history | We don't disclose Path A vs. Path B designation explicitly — form intro explains context without naming the tier |
| Legal — state-level rules on refund windows | Legal review needed before launch |
| Auto-appeals counter is confused with waiver counter | Systems and Cx documentation must clearly distinguish the two; same 365-day window but independent tracking |

---

## Technical Requirements

### Appeal history lookup — routing logic

The form a client receives is determined server-side at link-click time. The backend must:

1. **Decode the appeal link** — extract `invoiceId` and `memberId` from the signed link token. Links are scoped to a specific invoice; they are non-transferable.
2. **Validate invoice eligibility** — confirm the invoice exists, belongs to the member, and is within the 30-day appeal window. If not, return the closed/ineligible state.
3. **Query appeal history** — look up the `appeals` table for this `memberId`. Filter for: `status = approved` AND `approved_at >= NOW() - 365 days`.
   - If **no rows returned** → route to Path A form.
   - If **one or more rows returned** → route to Path B form, and include the most recent `approved_at` date for display in Step 1.
4. **Render the correct form** — the form type is set server-side. Clients cannot switch between forms by manipulating the URL.

**Idempotency:** On submit, the backend re-runs the eligibility and history checks before issuing any refund or creating any Zendesk ticket. This prevents race conditions if the client has another appeal approved between link-click and submit.

**What counts as "approved" for routing purposes:**
- Path A auto-approved appeals (system-issued refund)
- Path B appeals approved by Lorikeet
- Path B appeals escalated to and approved by a Cx agent
- Path A fallback appeals approved by Cx

**What does NOT count:**
- Denied appeals (any path)
- Pending appeals (in-flight)
- Waiver redemptions (separate counter — not checked here)

---

### Backoffice — Session Status Labels

4 new session status labels are required in backoffice to represent the appeal states introduced by this feature. The existing 8 labels are listed for completeness; only the labels marked **new** require engineering work.

| Status label | State | New? |
|---|---|---|
| Member No Show - waiver pending + X days remaining | Waiver window open, not yet redeemed | Existing |
| Member Late Cancel - waiver pending + X days remaining | Waiver window open, not yet redeemed | Existing |
| Member No Show - waiver redeemed | Client rebooked within window | Existing |
| Member Late Cancel - waiver redeemed | Client rebooked within window | Existing |
| Member No Show - waiver expired (charged) | Window closed, invoice created, no appeal yet | Existing |
| Member Late Cancel - waiver expired (charged) | Window closed, invoice created, no appeal yet | Existing |
| Member No Show - charged | Fee charged, no waiver offer was available | Existing |
| Member Late Cancel - charged | Fee charged, no waiver offer was available | Existing |
| Member No Show - charged - appealed | Appeal submitted, pending Lorikeet or Cx decision | **New** |
| Member Late Cancel - charged - appealed | Appeal submitted, pending Lorikeet or Cx decision | **New** |
| Member No Show - charged - appeal denied | Appeal resolved as denied | **New** |
| Member Late Cancel - charged - appeal denied | Appeal resolved as denied | **New** |

**Notes:**
- "Waiver expired (charged)" transitions to "charged - appealed" when a client submits either a Path A or Path B appeal.
- A Path A appeal that is auto-approved transitions directly from "charged - appealed" to the refunded state (no separate label needed — the invoice is voided/refunded in Stripe).
- A Path B appeal approved by Lorikeet or Cx follows the same refund transition.
- "Charged - appeal denied" is the terminal state for denied appeals. No further status change unless Cx manually overrides via escalation.
- The `X days remaining` value on the waiver-pending labels is dynamic and should continue to decrement as before — no change required to that logic.

---

## Open Questions

1. **Lorikeet Zendesk integration.** How does Lorikeet receive and act on Zendesk tickets? Does it poll, get a webhook, or require a specific ticket tag/field? Engineering + Lorikeet team to confirm the trigger mechanism.
2. **Cx logic matrix design.** Who owns defining the matrix? What are the input signals and decision thresholds? Cx leadership to define before Path B can be built. This is a prerequisite — no matrix, no Path B.
3. **Appeal window length.** 30 days is a reasonable default. Legal to confirm whether state-level rules affect the maximum window for consumer-facing refund requests.
4. **Counter transparency.** Current design does not tell the client they're on Path A vs. Path B. Is this the right call, or should Path B clients know upfront that their counter is used?
5. **Zendesk ticket structure for Path B.** What fields and format does Lorikeet expect? Does a new ticket type/tag need to be created, or does this slot into the existing no-show-fee tag with additional fields?
6. **Data retention.** How long do we store appeal narratives? PHI implications if narratives contain health context. Legal + compliance review needed.
7. **Counter data model.** Where does the auto-appeals counter live? Is it a field on the member record, a separate appeals table, or derived from the appeals event log? Engineering to confirm.

---

## Decisions Log

- **Appeal window: 30 days.** Long enough for clients to act; short enough to stay inside Stripe's refund window. Matches the dunning cadence.
- **Path A: always approve, no Lorikeet.** The system auto-approves on submit. Friction is the rate-limit, not a rubric. No Lorikeet call needed — removes external dependency and failure surface from the simplest path.
- **Path B: Lorikeet AI review, not manual Cx.** Lorikeet applies a Cx-defined logic matrix via structured Zendesk ticket. Keeps Path B decisions consistent and out of individual agent discretion, while still allowing the Cx team to own the approval logic through the matrix.
- **Auto-appeals counter is independent of the waiver counter.** A client's waiver history does not affect their appeal eligibility. The two counters track different actions and should not be conflated.
- **Denial does not consume the auto-appeals counter.** A denied appeal leaves the client's counter untouched. Chosen to avoid penalizing clients twice — a denial is already a bad outcome.
- **Cx logic matrix owned by Cx, not engineering.** The matrix lives in Lorikeet configuration. Cx leadership can tune approval thresholds without an engineering deploy. Engineering builds the form and Zendesk ticket structure; Cx owns the decision logic.
- **No provider involvement.** Providers are out of the loop on appeals.
- **Form is a research instrument.** Every step has a named data owner. Questions that don't have a routing destination don't belong.
- **No Path A vs. Path B disclosure to client.** The form introduction explains context without revealing the internal counter tier. Avoids gaming and avoids making clients feel labeled.
