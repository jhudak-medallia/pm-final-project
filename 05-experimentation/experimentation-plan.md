# Experimentation Plan

> **Module 5 · ★ Deliverable 5.** Repo file `05-experimentation/experimentation-plan.md` — part of your submission.
> It becomes the **Experimentation Plan** slide of your Module 6 final deck.

## Overview

A 30-day, driver-randomized A/B test of **B11 · Crash-Safe Fast Delivery** in RouteLogic. The test checks whether a crash-safe, one-tap, photo-confirmed delivery flow moves frontline drivers off WhatsApp, calls and paper and onto in-app delivery confirmation, without hurting delivery accuracy, failed-delivery rate, or route optimizer and dispatch adoption. 200 drivers per arm, split 50/50 within each depot, sized to detect a +3 point lift from a 50% baseline.

## What you're testing

| Element | Detail |
|---|---|
| Hypothesis under test | B11 · Crash-Safe Fast Delivery will raise the % of deliveries confirmed in-app from 50% to at least 53% within 30 days for frontline drivers running 40+ stops a day. |
| Experiment design (A/B, etc.) | A/B test, 50/50, randomized by driver within each depot and balanced by Android version. 200 drivers per arm, 30 days, α = 0.05, 80% power, MDE +3 points, analysis adjusted for each driver's pre-period in-app rate. |
| Primary metric | % of deliveries confirmed in-app (vs. SMS, WhatsApp or call to dispatch) |
| Guardrail metric | Delivery accuracy (no more than 5% relative drop); failed-delivery rate (no more than 5% relative rise); route optimizer and dispatch adoption (no more than 5% relative drop) |
| Decision rule (ship / kill / pivot) | **Ship** if the lift is positive and significant (p < 0.05) with no guardrail breach. **Iterate** if the lift is positive but not significant. **Kill** if the lift is flat or negative, or any guardrail breaches. Read date fixed at day 30. |

## Findings & decision _(after running it)_

_Pending. The test has not run yet._

---

## Full experiment brief

### Parameters
| Parameter | Decision |
|---|---|
| Feature under test | B11 · Crash-Safe Fast Delivery (tested as one package: crash recovery, one-tap Delivered, photo-as-confirmation, offline photo queue) |
| Persona | A frontline delivery driver who runs 40+ stops a day and spends their whole shift in the RouteLogic mobile app. |
| Expected outcome | Drivers confirm deliveries (Mark Delivered) in the app instead of by text, call or paper. |
| Primary success metric | % of deliveries confirmed in-app. Denominator = all manifest stops; numerator = stops confirmed in-app. The remainder were confirmed by SMS, WhatsApp, call to dispatch or paper. |
| Baseline rate | 50% |
| Guardrail 1 | Delivery accuracy (correct stop/parcel confirmed) cannot drop more than 5% relative to control |
| Guardrail 2 | Failed-delivery rate cannot rise more than 5% relative to control |
| Guardrail 3 | Route optimizer and dispatch console adoption cannot drop more than 5% relative to control |
| Minimum Detectable Effect | +3 points absolute (50% → 53%) |
| Statistical power | 80%, two-sided test |
| Significance threshold | α = 0.05 (standard, no deviation) |
| Randomization unit | Driver. Drivers are split 50/50 within each depot and balanced by Android version (12/13 vs. other). |
| Sample size per arm | **200 drivers per arm (400 total), confirmed as available across participating depots**, sized from the assumptions below. That is about 176,000 deliveries per arm over 30 days, well above the 4,356 a naive per-delivery calculation gives. The driver count is what limits the test, because deliveries from the same driver are correlated. |
| Analysis method | Compare driver-level in-app rates between arms, adjusting for each driver's in-app rate in the 30 days before launch (CUPED). |
| Traffic split | 50% / 50% (an equal split gives the most power for a fixed number of drivers) |
| Test duration | 30 days (covers 4 full weekly cycles) |

#### Sample-size assumptions (to validate before launch)
The driver-level data needed for an exact calculation is not available yet, so the sample size rests on these assumptions:
- **Variability between drivers: medium.** The standard deviation of driver-level in-app rates is about 0.15, so most drivers fall between 35% and 65%.
- **Pre-period predictiveness.** A driver's in-app rate last month predicts this month's with a correlation of about 0.7, so adjusting for it removes about half the variance.
- **Volume.** About 40 deliveries per driver per day over about 22 working days, which is about 880 deliveries per driver.
- **Formula.** Drivers per arm = 15.7 × σ² × (1 − ρ²) ÷ MDE² = 15.7 × 0.0225 × 0.51 ÷ 0.0009 ≈ 200.

**Sensitivity:**

| Driver variability | Drivers per arm (with pre-period adjustment) |
|---|---|
| Low (σ = 0.10) | ~90 |
| Medium (σ = 0.15), the planning assumption | ~200 |
| High (σ = 0.20) | ~355 |

**Validation step.** Before launch, ask the data/analytics team for the SD of per-driver in-app rates over the last 30 days and the month-to-month correlation, then recompute the sample size.

**Decision.** We will enroll 200 drivers per arm, which keeps the MDE at +3 points. If the pre-launch validation shows high driver variability (σ near 0.20, needing ~355 per arm), we will add drivers from additional depots before launch rather than raise the MDE.

**Contamination.** Control and variant drivers share depots and dispatchers. Dispatch is asked to treat both arms the same way. Any spillover biases the result toward "no effect", so the test stays conservative.

### Control vs. Variant
- **Control (A), current experience:** Mark Delivered takes 3 screens at each doorstep, and there is no route restore after a crash. When the app crashes mid-route on Android 12/13 (routes of roughly 40+ stops), drivers lose their remaining stops and spend about 20 minutes having dispatch read them out by phone.
  - *Context (moment of misery):* Drivers trust off-platform channels more than the product. Dispatchers call their WhatsApp group "the real system", and 5 of 7 focus-group drivers carry a paper manifest in case the app crashes.
- **Variant (B), B11 screens from the M4 PRD:**
  1. **Entry point: Stop screen.** Progress ("Stop 12 of 42 · 11 done"); address and delivery note; parcel ID; signal indicator; a neutral notice only when earlier photos are still waiting ("⏳ 2 earlier photos waiting for signal · will send automatically"), hidden once everything has sent so nothing on this screen suggests the current stop is done; a large Delivered button in the thumb zone (at least 64 px tall, no scrolling); a "Route restored · resuming Stop N" banner after a relaunch.
  2. **Feature core: Proof-of-delivery camera.** Full-screen viewfinder; stop number and address overlay so the driver can see which stop they're confirming; large shutter button (taking the photo confirms the delivery); Cancel (returns to the Stop screen, nothing recorded).
  3. **Success: Delivery confirmed.** Checkmark with "Stop 12 delivered · 10:42"; "Saved on this phone"; photo status ("Photo sent" or "Photo waiting for signal, will send automatically"); next-stop preview; Next stop → button; auto-advance to the next Stop screen after 2 seconds.
- **Held constant (isolation check):**
  - Same app build for both arms, with B11 behind a feature flag
  - Same route optimizer, dispatcher console, notifications, onboarding and driver training
  - Android version mix balanced across arms (the crash is concentrated on Android 12/13)
  - Dispatch handles both arms the same way (no extra coaching or follow-up for variant drivers)
  - Start Route placement is unchanged in both arms (out of scope for this test)

### Hypothesis
> We believe that B11 · Crash-Safe Fast Delivery will lead frontline delivery drivers running 40+ stops a day to confirm deliveries in the RouteLogic app instead of by text, call or paper. We will measure this as at least a +3 point increase in the % of deliveries confirmed in-app (from 50% to 53%) within 30 days, while delivery accuracy, failed-delivery rate, and route optimizer and dispatch adoption stay within their guardrails.

### Shipping criteria
> We will **ship** if the in-app confirmation rate is higher in the variant, the lift is statistically significant (two-sided p < 0.05), and no guardrail breaches its boundary.
> We will **iterate** if the lift is positive but not statistically significant, and no guardrail breaches.
> We will **kill** if the lift is flat or negative, or if any guardrail breaches its boundary.
> The read date is fixed at the end of 30 days. No results are reviewed before then, apart from a week-1 vs. week-4 novelty check run at the read.

### Debrief: hardest parameter
The MDE was the hardest parameter to define. Our M3 aspiration is 70% in-app confirmation (+20 points), but the MDE is the *smallest* lift worth detecting, not the goal. A +3 point lift still means about 240 fewer texts, calls and paper confirmations a day across the 200 variant drivers (about 5,300 over the 30-day test), so it is worth shipping. Lowering the MDE from +5 to +3 roughly tripled the required sample (1,565 → 4,356 deliveries per arm), because sample size grows with 1/MDE². A 50% baseline is also the highest-variance starting point, which pushes the sample up further. Defining the MDE did change the hypothesis: it now states a +3 point floor rather than implying the full 70% target, and the shipping criteria now test for a significant lift instead of requiring the observed lift to clear the MDE. Working through the sample size also showed that the number of drivers, not the number of deliveries, limits the test. That moved randomization from depots to drivers within each depot, and added a pre-period adjustment to keep the required number of drivers realistic.
