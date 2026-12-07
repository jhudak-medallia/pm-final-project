# GTM Strategy & Success Dashboard

> **Module 6 · ★ Deliverable 6.** Repo file `06-launch/gtm-and-dashboard.md` — part of your submission.
> Do the lab in the **Module 6 · Exercise Guide** (linked from the Module 6 deck), then click **⬇ Download .md** — it saves as this exact file. Commit it here.
> It becomes the **GTM Strategy & Success Dashboard** slide of your Module 6 final deck.

## Go-to-market summary

**Feature:** B11 · Crash-Safe Fast Delivery. A driver confirms a delivery from the stop screen by tapping Delivered and taking the photo, even with no signal, and the route survives an app crash with no stops lost. The goal is to make the app faster and more trustworthy than texting dispatch, and to move in-app confirmation from 50% to 70% by week 8.

**Goal: Conversion.** Move drivers' delivery confirmations off WhatsApp, calls and paper and into the app, so RouteLogic becomes the system of record again.

**Audiences (B2B: the people who use the app are not the people who buy it):**
- **Users: frontline drivers.** They run 40+ stops a day and spend their whole shift in the RouteLogic mobile app. They want to get through every stop quickly and with confidence. Today, "Mark Delivered" takes 3 taps across 3 screens, about 35% of photo uploads fail without warning, and crashes on long routes wipe the remaining stops. So drivers text dispatch, and 5 of 7 focus-group drivers carry a paper manifest.
- **Users: dispatchers.** Drivers only stop texting if dispatchers stop accepting WhatsApp confirmations, so dispatchers have to move too.
- **Buyers: ops leadership and fleet managers at existing accounts,** starting with the enterprise renewal that's at risk.

**Launch tier: L, multi-channel, rolled out in steps.** This fixes a core workflow for the largest group of users, and if it fails, buyers churn. A simpler routing competitor is already being evaluated, so this is also a competitive-defense launch. Public, paid spend is held back until the experiment returns a **Ship** decision. Buyer-facing messaging leads with faster deliveries and getting off WhatsApp, not "crash-safe," which would tell the market the app used to lose data.

**Channels:**
1. **Owned (drivers and dispatchers):** an in-app walkthrough the first time a driver uses the new flow; a push and in-app note for Android 12/13 drivers, where the crashes happen; a 5-minute depot briefing at shift start; a one-page quick-start card for the cab; release notes and help docs.
2. **Owned (buyers):** outreach from account managers and Customer Success to existing accounts, starting with at-risk renewals, with the test results attached.
3. **Paid (after Ship):** short videos and LinkedIn and YouTube ads for ops buyers, plus a press release, built around the before/after numbers.
4. **Earned (after Ship):** a customer case study with a test account using real numbers ("X% fewer dispatch calls"), which the sales team can reuse in competitive deals.

**Enablement & assets:** driver walkthrough and quick-start card; dispatcher training on confirming deliveries in the app instead of WhatsApp; account manager and CS talking points and FAQ; support and help-desk guide for the offline photo queue and route restore; a feature flag and crash monitoring from Engineering.

**Ownership & budget:** the PM owns the overall GTM, positioning and launch decision. Engineering owns the feature flag, crash monitoring and rollout. Customer Success owns account outreach and the case study. Ops and Support own depot briefings and the help desk. Marketing owns the budget for the paid and earned phase. **Budget:** Phases 1–2 need no new spend; they use existing Engineering, CS and Ops time, plus printing quick-start cards. Marketing sizes the Phase 3 paid and earned budget only after a Ship decision, using the test results to justify it.

**Timeline:**
- **Phase 1 (days 0–30): A/B test.** 200 drivers per arm, randomly assigned within each depot (see `05-experimentation/experimentation-plan.md`). Only the test accounts are told about it; there's no public announcement.
- **Phase 2 (day 30): decision.** Use the M5 rule. **Ship** if the lift is positive and significant with no guardrail breach. **Iterate** if it's positive but not significant. **Kill** if it's flat or negative, or if any guardrail breaches.
- **Phase 3 (after Ship, through week 8):** roll out to all drivers with the owned channels, then start the paid and earned channels once early results hold.
- **Phase 4 (ongoing):** monthly metric reviews and quarterly renewal tracking.

**Bad signals to watch:** drivers in the test group still texting dispatch; photos stuck in the offline queue; any guardrail breach; in-app rate rising in week 1 and then falling back by week 4.

## Success dashboard

| KPI | Baseline | Target | Measurement window |
|---|---|---|---|
| **Primary:** % of deliveries confirmed in-app, compared with SMS, WhatsApp, a call to dispatch, or paper | 50% | At least 53% by day 30 (M5 test); 70% by week 8 (M3 goal) | Day 30 for the A/B test; weekly through week 8 after launch |
| **Guardrail:** Delivery accuracy (right stop and parcel confirmed) | Control group's rate in the test | No more than 5% relative drop vs. control | Day 30 (A/B), then monthly |
| **Guardrail:** Failed-delivery rate | Control group's rate in the test | No more than 5% relative rise vs. control | Day 30 (A/B), then monthly |
| **Guardrail:** Route optimizer and dispatch console adoption | Control group's rate in the test | No more than 5% relative drop vs. control | Day 30 (A/B), then monthly |
| **Supporting:** Proof-of-delivery photos that fail with no warning | About 35% of uploads fail on weak signal | 0% lost: every photo is either sent or shown as waiting, then sent once signal returns | Weekly from the start of the test |
| **Supporting:** Stops lost when the app crashes mid-route (Android 12/13, 40+ stops) | All remaining stops lost; about 20 min on the phone with dispatch to recover | 0 stops lost; route restored when the app reopens | Each crash event, weekly rollup |
| **Supporting:** Taps to confirm a delivery | 3 taps across 3 screens | 1 tap plus the photo | Checked at launch (product spec) |
| **Novelty check:** In-app rate in week 1 vs. week 4 for the test group | Test group's week-1 rate | Week-4 lift holds at least +3 points vs. control | Day 30 read |
| **Lagging (buyer):** Renewal rate for accounts using B11 | Current renewal rate, declining for two years along with NPS (M3) | Month-over-month improvement for 3 months (M3), with no drop greater than 5%. The largest enterprise account, now trialing a competitor, renews. | Quarterly, from the first renewal cycle after launch |
