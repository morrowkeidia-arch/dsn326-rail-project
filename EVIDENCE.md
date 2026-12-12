# EVIDENCE.md
## DSN 326 – Design Review 1
### Week 1: Rail Onboarding

## 1. Rail Token Parity Check

Date: October 30, 2026

I compared design tokens in the Rail Figma library with the values in the starter repository's tokens.css file. I started with five tokens from different groups and continued checking until I reached ten.

| Token | Figma Value | tokens.css Value | Match? |
|---|---|---|---|
| primary/600 | #C93D12 | #C93D12 | Yes |
| type/body/size (comfortable) | 16px | 16px | Yes |
| space/inset/md (comfortable) | 16px | 16px | Yes |
| radius/md (Guest) | 12px | 12px | Yes |
| target/min (standard) | 44px | 44px | Yes |
| neutral/700 | #524C46 | #524C46 | Yes |
| line-primary/500 | #5560B3 | #5560B3 | Yes |
| service/approaching | #F5C518 | #F5C518 | Yes |
| space/inset/md (compact) | 12px | 12px | Yes |
| target/min (high-glare) | 56px | 56px | Yes |

Result: Checked ten token values, and all ten matched.

Sources:
- Rail Figma Design System (personal copy)
- rail/tokens.css in the DSN 326 starter repository

## 2. Density Check

Rail uses three density settings: comfortable, compact, and service.

| Token | Comfortable | Compact | Service |
|---|---|---|---|
| type/body/size | 16px | 14px | 24px |
| space/inset/md | 16px | 12px | 24px |

These values were recorded from the Figma variables and checked against tokens.css.

## 3. Environment Check

Rail has two environment settings: standard and high-glare.

| Environment | target/min |
|---|---|
| Standard | 44px |
| High-glare | 56px |

### Target Minimum Across Densities

| Density | Standard | High-Glare |
|---|---|---|
| Comfortable | 44px | 56px |
| Compact | 44px | 56px |
| Service | 44px | 56px |

The Figma variables and tokens.css show that target/min changes with environment but not density.

### Browser Computed-Panel Verification

- Date: October 30, 2026
- Environment: Chrome on macOS
- Page: Rail Starter GitHub Pages website
- Selected element: div#app.density-comfortable.env-standard

| Token | Computed Value | Expected Value | Result |
|---|---|---|---|
| --target-min | 44px | 44px | Match |
| --type-body-size | 16px | 16px | Match |

Both values matched the Rail documentation and Figma library.

## 4. Usability Testing Script

- Backlog item: HEARD-204 — Guests Don't Know What They'll Pay Until the Last Screen
- Surface: Heard Guest
- Role card: Guest — first order
- Current flow: https://ryanlikesdesign.github.io/dsn326-starter/legacy/guest/
- Status: Written in Week 1; no testing conducted

### Task 1 — Choose Dinner
You're picking up dinner for yourself on your way home. Choose a meal you'd enjoy and find out approximately how much it costs.

### Task 2 — Change Your Mind
You realize you want something different about your order. Make a change without losing the rest of what you've chosen.

### Task 3 — Use a Discount
You received the promo code FARO5 for $5 off your order. Use the discount and find out how it affects the amount you'll pay.

### Task 4 — Understand the Total
Before paying, figure out how much the entire order will cost. Tell me when you feel confident you know what you'll pay.

### Task 5 — Finish Ordering
You want to pick up your food as soon as possible. Complete your purchase using an available payment method and test information.

### Why I Chose These Five Tasks

I chose these tasks because they follow the normal ordering experience, from choosing food to completing checkout. They also let me observe when a customer understands the total price, how additional charges affect their expectations, and whether they can recover after changing their mind. Task 4 is especially important for HEARD-204 because it directly tests the problem I'm investigating.

### Testing Rules

- Read the Guest — first order role card before starting.
- Read the exact consent statement from the Task Session Kit.
- Use these exact five tasks in Weeks 2 and 6.
- Do not give directions or hints during the tasks.
- Use test information only.
- Record each participant's completion, time, difficulties, and comments.
- Reset the flow between tasks if necessary, and record each reset.

- Record what participants actually do and say.
- Do not record invented results.
- No testing sessions were conducted during Week 1.
Week 2: Design Review 2B — Baseline Sessions for HEARD-204

Date: November 6, 2026
Surface: Heard Guest — current legacy checkout
Script: The five tasks in Section 4, “Usability Testing Script,” above were used without changes.
Participants: Two different adults outside DSN 326, identified here as P1 and P2.
Setup: Both received the Guest — first order role card, and I read the consent line to both.


### Raw Task Results

| Task from the Week 1 script | P1 completed? | P1 time | P2 completed? | P2 time | Observations |
|---|---|---|---|---|---|
| 1. Choose Dinner | Yes | Not recorded | Yes | Not recorded | P1 read the menu carefully. P2 selected two orders of chips and salsa and a chicken tinga burrito. |
| 2. Change Your Mind | Yes | Not recorded | Yes | Not recorded | Both changed their orders. Specific changes were not recorded. |
| 3. Use a Discount | No | Not recorded | No | Not recorded | Both found the promo entry field, but FARO5 did not work. The reason for the failure was not established. |
| 4. Understand the Total | Yes* | Not recorded | Yes* | Not recorded | Both reported confidence in the total, but neither located the itemized breakdown. P1 questioned the cost. P2 reported no hidden fees. |
| 5. Finish Ordering | Yes | Not recorded | Yes | Not recorded | Both completed test checkout using saved payment options. |

**Total session time:**
- P1: 5:00
- P2: 1:24

Individual task times were not recorded during Week 2. This limits direct task-by-task timing comparisons in Week 6.

*Task 4 was marked completed based on participants reporting confidence in their final total, not their ability to locate the itemized breakdown.

Specific moments and observation notes

P1, menu and cart: P1 spent time reading menu details and then reviewed the cart to understand the higher-than-expected total. The overall session lasted five minutes. P1 commented that the text was too small and hard to read. This is a reported readability issue; I did not measure the text size during the session.

P1, tip decision: While reviewing the price, P1 stopped to consider whether to include a tip. I did not record the length of this pause separately.

P2, pricing: P2 ordered two portions of chips and salsa plus a chicken tinga burrito. The displayed total was $35.77. P2 said the ordering process was straightforward and that the price was high, but did not report hidden fees.

Both participants, breakdown: Neither participant found the itemized fee breakdown. They still said they knew the final total and completed checkout.

Both participants, promotion: Both located the promo entry and attempted FARO5, but the code did not work. This is a separate failure from the HEARD-204 fee-understanding issue.

Both participants, payment: Both reacted positively when cards already saved on their phones appeared as payment options. They said that made paying quick. This is an observation about the end-to-end checkout experience; the saved-card suggestions may be supplied by the phone or browser rather than by Heard Guest itself.

These notes describe observations and paraphrase feedback reported after the sessions; they are not verbatim transcripts. The original observation notes should be retained with the assignment records.

Pattern and framed problem

Observed pattern: Both participants completed checkout and felt confident in their totals, but 0 of 2 found the itemized fee breakdown. This is a small two-person baseline and does not establish how common the problem is among all Heard Guest customers.

Framed problem: First-time and occasional Heard Guest customers can finish checkout knowing the final price without being able to find out how that price is divided into fees, tax, and tip. In my two sessions, both adults completed checkout and said they knew the total, but neither found the itemized breakdown. One spent extra time checking the cart, while the other thought a $35.77 order was expensive but did not see hidden fees. This relates to Nielsen's visibility of system status heuristic because the explanation for the displayed total is not easy to find when guests review their cart.

One success measure for Week 6

Measure: When running the same five-task script on the redesign, 2 of 2 participants will locate the itemized fee breakdown before payment without hints (baseline: 0 of 2). This is a behavioral measure visible in two sessions, not a claim that conversion will improve. Its direction comes from the Heard PM Context Pack checkout-completion metric: 71%, down from 76% before the March fee change.

Known limits: No separate task times were recorded; the promo-code failure was not diagnosed; two participants are not representative of all guests. In Week 6, the exact Week 1 task wording must remain unchanged and times should be captured separately for every task.
Pre-registered Measure
Date: November 8, 2026
 Backlog Item: HEARD-204 – Guests Don’t Know What They’ll Pay Until the Last Screen
One Measure
I will measure how many participants can independently find the fee breakdown before reaching the payment screen.
Current Baseline (Week 2)
Participant 1: Did not find the fee breakdown (0).
Participant 2: Did not find the fee breakdown (0).
Current result: 0 out of 2 participants.
Success Threshold
I will consider my design successful if both participants (2 out of 2) can find the fee breakdown in the cart before reaching the payment screen without assistance.
Failure Threshold
I will consider my design unsuccessful if one or both participants cannot find the fee breakdown before reaching the payment screen without assistance.
Possible Confounds
The Week 6 prototype may have fewer screens and less information than the original system, making the fee breakdown easier to find even if the design would not work as well in a real ordering experience.
If participants have already completed the original test, they might remember where certain information is located, which could make their performance better for reasons unrelated to the redesign.
Week 7 Production Measurement
In a real ordering system, I would track a fee-breakdown-viewed event on the cart screen before the user proceeds to payment. This would help measure how often guests encounter the breakdown across restaurants, although viewing it would not prove they understood every charge.
## Week 6: Studio A — Comparison and Confounds

Design Review 6A

Backlog Item: HEARD-204 — Guests Don't Know What They'll Pay Until the Last Screen

### 1. Method

**Script used:** The same five tasks from Week 2 were used as the basis for this comparison. Exact wording and order were not independently documented during the Week 6 sessions.

**Participants:** I recruited the same two adults from Week 2. Both are outside DSN 326.

| Participant | Device | Role card | Recruited how |
|---|---|---|---|
| P1 | Computer | Guest — first order (original role; reuse not documented) | Returning Week 2 participant |
| P2 | Computer | Guest — first order (original role; reuse not documented) | Returning Week 2 participant |

Both participants tested my redesigned Riverbend Grill ordering prototype built in Bolt during Week 5.

The computer was used instead of a mobile device. This introduces a device-related limitation when comparing the redesigned experience with the original mobile ordering experience.

**Consent line read:** Not separately documented for Week 6.

**Timing method:** I recorded the entire session for each participant rather than timing each task separately. This limits my ability to compare individual task performance.

### 2. Raw results

| Task | P1 (wk2) | P2 (wk2) | P1 (wk6) | P2 (wk6) |
|---|---|---|---|---|
| 1. Choose Dinner | Y / NR | Y / NR | Not separately recorded | Not separately recorded |
| 2. Change Your Mind | Y / NR | Y / NR | Not separately recorded | Not separately recorded |
| 3. Use a Discount | N / NR | N / NR | Y / NR | Y / NR |
| 4. Understand the Total | Y* / NR | Y* / NR | Breakdown found / NR | Breakdown found / NR |
| 5. Finish Ordering | Y / NR | Y / NR | N / NR | N / NR |

NR = Individual task time not recorded.

*During Week 2, both participants reported confidence in their final total, although neither located the itemized fee breakdown.

During Week 6, both participants located the fee breakdown. Their confidence in the final total was not separately documented using the original Task 4 completion criterion.

#### Overall Session Times

| Participant | Week 2 | Week 6 |
|---|---|---|
| P1 | 5:00 | 58.90 seconds |
| P2 | 1:24 | 19.48 seconds |

These are overall session times, not individual task times.

Although both participants spent less time using the redesigned version, neither completed checkout. Therefore, I cannot claim that the redesigned ordering process was faster overall.

#### Observation Notes

**Participant 1**

P1 completed the session in 58.90 seconds. He reported that the redesigned interface was easier to understand but suggested including actual photographs of the food.

He found the fee breakdown and successfully entered FARO5. The discount was applied to the total.

When he attempted to check out, the checkout button did not respond. There was no visible reaction or error message.

**Participant 2**

P2 completed the session in 19.48 seconds. He noticed that the interface looked different and also suggested including actual food photographs.

He recommended displaying the quantity of each item already added to the cart directly on the menu screen. This would make it easier to know how many of each item had been selected without opening the cart.

He successfully applied FARO5 and located the pricing breakdown.

Like P1, he was unable to complete checkout because the checkout button did not respond when clicked.

These notes paraphrase participant feedback rather than presenting verbatim transcripts.

### 3. The pre-registered measure

Original pre-registration dated November 8, 2026.

**The measure I named in Week 2:**

I will measure how many participants can independently find the fee breakdown before reaching the payment screen.

**Current Baseline (Week 2)**

Participant 1: Did not find the fee breakdown (0).

Participant 2: Did not find the fee breakdown (0).

Current result: 0 out of 2 participants.

**The threshold I set:**

I will consider my design successful if both participants (2 out of 2) can find the fee breakdown in the cart before reaching the payment screen without assistance.

**Failure Threshold**

I will consider my design unsuccessful if one or both participants cannot find the fee breakdown before reaching the payment screen without assistance.

**What happened:**

- Week 2: 0 of 2 participants located the fee breakdown.
- Week 6: 2 of 2 participants located the fee breakdown.
- Week 2: 0 of 2 participants successfully applied FARO5.
- Week 6: 2 of 2 participants successfully applied FARO5.
- Week 2: 2 of 2 participants completed checkout.
- Week 6: 0 of 2 participants completed checkout.

**Did I hit it?**

Partly verified. Both participants located the fee breakdown, which matches the count established in my original success threshold. However, independent discovery without assistance was not separately documented.

I believe the redesigned pricing information made the charges easier to locate. However, locating the breakdown does not necessarily mean that participants understood every charge or were more likely to complete their purchase.

This relates directly to Marisol and Dev Raman's Week 2 feedback. Both original participants felt confident about their total even though neither found the itemized breakdown.

My Week 6 results demonstrate why pricing visibility and checkout completion must be evaluated separately. Both participants found the breakdown, but neither completed checkout.

### 4. Why this comparison is unfair to the original

1. **Whichever way you ran it, the people are a confound.** If you re-tested the same two, they had seen the flow before and part of any improvement is memory, not design. If you recruited two fresh people, nobody used both versions and part of any difference is the people, not the design. Name which one you took and what you noticed: age, tech comfort, whether English is their first language, how much patience they had.

   *The reason you can't fix it:* the same person can't see a flow for the first time twice, and two strangers aren't the same person. Real teams solve this with sample size. You have two, so you name it instead.

2. **Synthetic data.** What's fake in your build, and how does that make tasks easier?

3. **Scope.** How many screens does your build cover, and what does the current version have to carry that yours doesn't?

4. **Missing business reality.** What's absent from your build — upsells, legal copy, edge-case items, real menu volume?

5. **Tester expectations.** Your participants knew it was student work. How forgiving did that make them?

6. **Moderator effect.** You built the thing you tested and you know where the good path is. Where might that have leaked into how you ran the session?

#### Application to my project

I used the same two participants, so their familiarity with the original ordering experience may have contributed to their faster performance. During Week 2, P1 reported difficulty reading the smaller text, while P2 completed the session more quickly.

My redesigned build uses a simplified Riverbend Grill menu, placeholder food illustrations, programmed pricing, and simulated payment rather than a complete restaurant ordering system. It does not reproduce the full complexity of a production website.

Because I developed the prototype, I also knew where the pricing information was located. My familiarity with the interface could have influenced the session, although I did not separately document this effect.

#### Two of my own

7. **Repaired discount functionality.**

   During development on November 27, 2026, I repaired the FARO5 discount functionality in my redesigned prototype. The discount was programmed to apply $5 off eligible orders and recalculate the displayed pricing.

   Neither participant successfully applied FARO5 during Week 2, while both succeeded during Week 6. This improvement may be related to the functional repair rather than the placement of the pricing breakdown.

   Applying the discount also changes the displayed charges, which may influence how participants interpret their total. The original legacy discount failure remains undiagnosed.

8. **Unequal checkout endpoints.**

   Both participants completed checkout during Week 2, but neither completed checkout during Week 6 because the checkout button did not respond.

   This means that the recorded session times do not represent equivalent completed experiences. Participants may have finished their sessions sooner because they could not proceed rather than because the redesigned ordering process was more efficient.

   This technical failure prevents me from separating improved navigation speed from the effect of an incomplete checkout experience.

**The honest question:**

I believe the placement of the pricing breakdown contributed to both participants finding it more easily. However, I cannot determine how much of the improvement resulted from the design itself.

Previous experience with the ordering process, repaired discount functionality, the change in testing device, the simplified prototype, and the incomplete checkout experience all weaken the comparison.

### 5. The framing sentence

Directional signal from four sessions, not statistically meaningful.

These four sessions covered two individual participants because I recruited the same two adults from Week 2.

Before this could ship, we'd need to run a randomized comparative usability test with 40 participants measuring unaided fee breakdown discovery, accurate understanding of charges, and successful checkout completion, and the result that would settle it is at least 18 of 20 participants using the redesigned version independently locating and accurately explaining their charges, with checkout completion at least as high as the original version.

### 6. What I'd change now

After reviewing both sessions, the first thing I would change is the checkout functionality. Even though both participants were able to find the pricing breakdown and successfully apply the discount, neither could finish ordering. I would also consider replacing the placeholder illustrations with actual food photographs because both participants mentioned wanting to see pictures of their meals. Another improvement would be displaying the quantity of each selected item directly on the menu screen, as suggested by P2. I would keep the itemized pricing breakdown because both participants were able to locate it. These changes are deferred until after this comparison so that the documented results remain connected to the exact version that was tested. My next priority would be repairing checkout and repeating the usability test with individual task timing and consistent testing conditions.

## Week 7 — Final Build Verification
Date: December 11, 2026
Tester: Keidia Morrow
Environment: Chrome desktop, iPhone 16 device
emulation (393 × 852 CSS pixels), and Chrome Incognito.

| Test | Observed result | Status |
|---|---|---|
| Desktop cart | Items on left; pricing on right | Pass |
| Mobile cart | Single-column responsive layout | Pass |
| FARO5 | $5.00 discount applied | Pass |
| Price rounding | Corrected $25.57 to $25.58 | Pass |
| Item removal | Subtotal and total recalculated | Pass |
| Cart reset | Zero items after successful order | Pass |
| Desktop checkout | Confirmation #5550 displayed | Pass |
| Mobile checkout | Confirmation #5037 displayed | Pass |
| Loading preview | Skeleton placeholders displayed | Visual pass |
| Error preview | Error message and retry button displayed | Visual pass |
| Offline preview | Connection warning displayed | Visual pass |
| Reset | Normal cart restored with items retained | Pass |
| Empty cart | $0.00 total and disabled checkout | Visual pass |
| Offline payment | Order blocked; warning displayed | Pass |
| Public access | Website opened without login | Pass |
| Incognito checkout | Confirmation #6792 displayed | Pass |

### Week 7 Findings

The checkout failure identified during Week 6 was
corrected. Additional changes reset the cart after
payment, corrected monetary rounding, and implemented
a two-column desktop cart at 1024px and above.

The mobile cart retains a single-column layout.
The displayed pricing remained consistent between
the cart and checkout screens.

### Limitations

These were designer-led functional verification tests,
not additional independent usability sessions.
The original Week 2 and Week 6 results remain unchanged.

Network failure states were simulated. Actual network
recovery and persistent cart storage were not verified.
Restaurant-controlled pricing, taxes, optional tips,
and a full WCAG 2.2 AA audit remain outstanding.

No real payment was processed.

### Final Working Build

https://morrowkeidia-arch.github.io/dsn326-rail-project/
