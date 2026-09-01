# Auto-Appeals — PRD v0

**Status:** Draft
**Author:** Michelle Carlon + Claude
**Parent project:** Smart No-Show Billing (v1.5 deliverable — see [PRD](../smart-no-show-billing-main%205/PRD.md))
**Population:** BH (behavioral health, payer-covered) only — same as parent

---

## TL;DR

When the 14-day waiver window closes without redemption, the $125 no-show / late-cancel fee hits the client's account. A meaningful share of those clients will feel the charge was unjust — they missed the window for a real reason, didn't understand the offer, or simply didn't have the bandwidth to rebook in time. Today they open a Zendesk ticket; Cx agents resolve each case within existing refund authority, with no structured data capture and no consistent outcome.

Auto-Appeals replaces that dead-end with a self-serve form:

1. **A structured appeal path for every charged client.** One link in the dunning email; one form; a clear answer.
2. **First-time appeal → auto-approved via Lorikeet AI.** If this is the client's first appeal (no prior successful waiver in the past 365 days), Lorikeet AI processes the refund automatically. No Cx involvement. Answer in minutes, not days.
3. **Second-time appeal → manual Cx review.** If the client has already benefited from a waiver in the past 365 days (via auto-redemption or a prior approved appeal), they get a higher-friction form, human review, a 3–5 business day turnaround, and a meaningfully higher denial rate.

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

Two branches at submission:

```
┌─────────────────────────────────────┐  ┌──────────────────────────────────────┐
│ PATH A — FIRST-TIME APPEAL           │  │ PATH B — SECOND-TIME APPEAL          │
│                                     │  │                                      │
│ No prior successful waiver in past  │  │ Prior successful waiver in past      │
│ 365 days (auto-redemption OR        │  │ 365 days consumed this client's      │
│ prior approved appeal)              │  │ annual eligibility                   │
│                                     │  │                                      │
│ • 3-step form, ~2 minutes           │  │ • 5-step form, ~5–7 minutes          │
│ • Lorikeet AI called on submit      │  │ • Manual Cx review queue             │
│ • Refund issued within ~60 seconds  │  │ • 3–5 business day response          │
│ • Confirmation email same day       │  │ • ~30–40% expected approval rate     │
│ • 365-day eligibility consumed      │  │ • Eligibility NOT reset if approved  │
└─────────────────────────────────────┘  └──────────────────────────────────────┘
```

---

## Problem

After the 14-day window closes without redemption:

- **Client receives a dunning email + Stripe charge.** No path forward except contacting support.
- **Cx receives the ticket.** Agents resolve within existing authority, but with no structured workflow, no consistent data captured, and no time SLA.
- **Talkspace loses the data.** Why did the client miss the window? What was their relationship with their therapist? Were they about to churn regardless? This cohort has the highest churn signal in the system — and we know almost nothing about them.

From the parent PRD: **47% of clients charged a no-show fee never book another Talkspace session.** The expired-window cohort is the highest-risk subset of that group. A structured appeal path recovers some of them while capturing the data to understand the rest.

---

## Goals

1. **Reduce Cx volume** on the "I was charged unfairly" ticket category without generating new Cx work.
2. **Auto-resolve first-time appeals** with zero Cx touch via Lorikeet AI.
3. **Capture structured data** from the highest-churn-risk cohort in the BH funnel.
4. **Create a defensible second-time path** — not a hard no, not an automatic yes.

## Non-goals

- Changing the no-show / late-cancel fee amount.
- Appeals for clients still within the 14-day waiver window (they have the auto-waiver path).
- Any population other than BH (EAP, consumer, DTE explicitly excluded).
- Fraud detection — deferred to Phase 2 per parent PRD.
- Retroactive appeals for fees charged before this feature launches.
- Provider-facing surfaces — providers are fully out of the loop (same as parent PRD).

---

## Eligibility

| Condition | Result |
|---|---|
| Fee was charged (14-day window expired without redemption) | Eligible to access appeal form |
| Submitting within 30 days of invoice date | Eligible |
| Submitting more than 30 days after invoice date | Ineligible — form shows closed state, Cx contact link shown |
| No prior successful waiver in past 365 days | **Path A** — first-time, Lorikeet AI auto-approve |
| Prior successful waiver in past 365 days (auto-redemption OR approved appeal) | **Path B** — second-time, manual Cx review |
| Client's prior appeal was denied | Second-time path applies (denial does not reset the clock) |
| Client still within 14-day waiver window | Not yet eligible — redirect to rebook CTA |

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
| What determines first- vs. second-time path? | Whether the client has a **successful waiver on file in the past 365 days** — either via auto-waiver redemption or a prior approved appeal. Denied appeals do not consume eligibility. |
| Does an approved first-time appeal consume the 365-day eligibility? | **Yes.** Same as auto-waiver redemption. A client who appeals and is approved cannot use the auto-waiver OR file another first-time appeal for 365 days. |
| Does an approved second-time appeal reset the 365-day clock? | **No.** Approval is at Cx discretion. The 365-day clock started at the first waiver; a second approval doesn't reset it. |
| Who decides second-time appeals? | Cx Tier 2 agents. No automated override available on the second-time path. |
| What's the expected approval rate on second-time appeals? | Target ~30–40%. The form friction and Cx review are the gatekeepers — not a guaranteed yes. |
| Does the provider see or affect the appeal? | No. Providers are fully out of the loop. |
| What if Lorikeet AI is unavailable during a first-time appeal? | Appeal queues for manual Cx review. Client sees a "We'll review your request within 3 business days" confirmation. No silent failures. |

---

## Form Design

### Path A — First-time appeal (3 steps)

**Guiding principle:** Friction comes from narrative depth, not gatekeeping. Every required field earns us data; nothing screens for "valid" reasons. The form is a research instrument as much as a refund path.

| Step | Label | Goal | Key fields |
|---|---|---|---|
| 1 | What happened | Capture unprimed narrative before any structure leads the client | Free-form textarea, 150–600 chars required |
| 2 | That day | Capture platform signal and behavioral facts | 4 structured radio questions (reminder receipt, app usage, cancel attempt, booking intent) |
| 3 | Looking ahead | Forward intent + required acknowledgment | 1 optional textarea ("what would help"), required checkbox |

**Time to complete:** ~2 minutes  
**Decision:** Always approved. No rubric. Form depth is the rate-limit.

### Path B — Second-time appeal (5 steps)

**Guiding principle:** The client has already benefited from one waiver. This path communicates that clearly — not punishingly — while requiring them to do more work. Human review is the gate, not the form itself.

| Step | Label | Goal | Key fields |
|---|---|---|---|
| 1 | Prior waiver acknowledgment | Set expectations; confirm understanding of their history | Informational + required confirmation radio |
| 2 | What happened this time | Higher-minimum narrative (more context required) | Free-form textarea, 300–800 chars required |
| 3 | That day | Same behavioral facts as Path A | 4 structured radio questions |
| 4 | You and your therapist | Capture match quality + clinical signal | 3 radio questions (match quality, rebooking intent, provider follow-up) |
| 5 | Looking ahead | Forward intent + exception justification + acknowledgment | 1 required radio ("why this is different"), 1 optional textarea, required checkbox |

**Time to complete:** ~5–7 minutes  
**Decision:** Human Cx review, 3–5 business day turnaround. Expected approval rate: ~30–40%.

---

## Lorikeet AI Integration

For Path A (first-time) appeals:

1. Client submits the form.
2. Our backend validates eligibility (first-time check against 365-day history).
3. Backend calls the **Lorikeet AI API** with:
   - `memberId`
   - `invoiceId` + `feeAmount` ($125)
   - `sessionDate`
   - `appealNarrative` (Step 1 text)
   - `behavioralFacts` (Step 2 structured answers)
4. Lorikeet processes and issues the Stripe refund.
5. Backend receives confirmation; client sees the auto-approved screen.
6. Confirmation email fires within ~60 seconds.

**Lorikeet API error handling:**
- Lorikeet timeout or 5xx: appeal queues for manual Cx review. Client receives "We'll review within 3 business days" screen. No retry loop on the client side.
- Stripe refund failure (card closed, etc.): Cx manually resolves; Lorikeet logs the failure.

**What Lorikeet receives vs. what we store:**
- Lorikeet receives the minimum needed to issue the refund (member + invoice + appeal summary).
- Full form responses are stored in our own data warehouse and never sent externally.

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
| Second-time appeal — approve | Cx issues Stripe refund manually; logs outcome in Zendesk with form context attached. Eligibility clock NOT reset. |
| Second-time appeal — deny | Denial email sent (see Mockup 05). Client may escalate via reply; treated as open Zendesk ticket at that point. |
| First-time appeal — Lorikeet unavailable | Cx reviews and resolves within 3 business days. Same refund authority as current matrix. |
| Client submits appeal after 30-day window | Form shows closed state with Cx contact link. Cx handles per existing matrix. |
| Client was charged before appeal form launched | No retroactive self-serve path. Cx handles normally. Not in scope for v1. |
| Client asks "did my appeal go through?" during review | Zendesk macro available with reference number lookup. Do not disclose first-time vs. second-time designation. |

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
- **First-time auto-resolution rate:** % of eligible first-time appeals resolved by Lorikeet AI without Cx touch. Target: ≥90%.
- **Cx ticket reduction:** % drop in "I was charged unfairly" tagged tickets after launch. Target: ≥40%.

### Secondary
- **Form completion rate (first-time):** % who start Step 1 and reach submit. Target: ≥70%.
- **Form completion rate (second-time):** % who start Step 1 and reach submit. Expected lower — monitor for floor.
- **Second-time appeal approval rate:** % of manually reviewed second-time appeals approved. Baseline TBD post-launch.
- **Lorikeet fallback rate:** % of first-time appeals that fall back to manual due to Lorikeet unavailability. Target: <5%.
- **Data quality:** % of first-time narratives ≥150 chars. Monitor for "just enough to submit" gaming.

### Guardrails (pause and investigate)
- First-time appeal submission rate exceeds 1.5× the invoice volume within any 30-day cohort (potential gaming signal).
- Second-time appeal volume exceeds 25% of total appeals (suggests first-time path isn't surfacing correctly or eligibility logic has a bug).
- Lorikeet fallback rate exceeds 10% in any week.

---

## Risks

| Risk | Mitigation |
|---|---|
| Clients game first-time path with minimal-quality narratives | 150-char minimum on Step 1; Lorikeet can add quality signals in future; acceptable risk in v1 |
| Lorikeet outage creates Cx backlog | Fallback queue with 3-day SLA; Cx briefed on backup flow before launch |
| Second-time path feels punitive and accelerates churn | Acknowledgment copy is empathetic; denial email includes escalation option; approval rate monitored |
| Appeal link shared or discovered before charge | Link is scoped to a specific invoice ID — non-transferable. Invalid invoice ID = form shows error state |
| 30-day window creates billing reconciliation complexity | Stripe refunds are possible within 90 days; 30 days well inside that window |
| Clients confused about why they're on the second-time path | We don't disclose the first- vs. second-time designation explicitly — form intro explains context without naming the tier |
| Legal — state-level rules on refund windows | Same open question as parent PRD; legal review needed before launch |

---

## Open Questions

1. **Lorikeet API contract.** Direct integration or through an internal adapter? Engineering to confirm. Does Lorikeet require PHI data, or can we pass anonymized invoice + appeal text?
2. **Second-time approval authority.** Cx Tier 1 or Tier 2 reviews second-time appeals? What's the approval threshold? Confirm with Cx leadership before building the queue.
3. **Appeal window length.** 30 days is a reasonable default. Legal to confirm whether state-level rules affect the maximum window for consumer-facing refund requests.
4. **Eligibility transparency.** Current design does not tell the client they're on a first- vs. second-time path. Is this the right call, or should second-time clients know upfront that they've used their annual waiver?
5. **Zendesk queue for second-time appeals.** Does a new queue tag get created, or do second-time appeals route into the existing no-show-fee tag? Cx ops to confirm.
6. **Data retention.** How long do we store appeal narratives? PHI implications if narratives contain health context. Legal + compliance review needed.

---

## Decisions Log

- **Appeal window: 30 days.** Long enough for clients to act; short enough to stay inside Stripe's refund window. Matches the dunning cadence.
- **First-time path: always approve.** Friction is the rate-limit, not a rubric. Matches the philosophy of the parent PRD's auto-waiver (the form's depth is the gate).
- **Second-time path: human review.** Auto-approval on a second waiver would erode the "one-time courtesy" framing permanently. Manual review signals that the second approval is genuinely exceptional, not algorithmic.
- **Lorikeet AI for first-time execution.** Keeps first-time refunds out of Cx queue entirely. Lorikeet handles the Stripe integration; we don't need to build a new internal refund path.
- **365-day shared budget.** Appeals consume the same 365-day eligibility as auto-waiver redemptions — consistent with parent PRD policy.
- **Denial does not consume eligibility.** A denied first-time appeal leaves the client's 365-day clock untouched. They remain eligible for the auto-waiver path on their next no-show. Chosen to avoid penalizing clients twice.
- **No provider involvement.** Fully consistent with parent PRD. Providers are out of the loop on appeals.
- **Form is a research instrument.** Every step has a named data owner. Questions that don't have a routing destination don't belong.
- **No first- vs. second-time disclosure to client.** The form introduction explains context without revealing the internal eligibility tier. Avoids "gaming the tier system" and avoids making clients feel labeled.
