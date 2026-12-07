# Hypothesis & Success Metrics

> **Module 3 · ★ Deliverable 3.** Repo file `03-analytics/hypothesis-and-metrics.md` — part of your submission.
> It feeds the **Problem, Value & Hypothesis** slide of your Module 6 final deck.

## Finalized product hypothesis

> **We believe** that cutting "Mark Delivered" from 3 screens to a single tap-and-photo step on the stop screen and putting "Start Route" on the home screen **for frontline delivery drivers running 40+ stops a day** will raise the share of deliveries confirmed in-app from 50% to 70% (+20 points) within 8 weeks, **because** drivers currently fall back on texting dispatch and paper manifests rather than navigate 3 screens at each doorstep. **We'll know we're right when** in-app confirmations and time to deliver both improve without route optimizer or dispatch adoption dropping, which should lead to better NPS and fewer at-risk renewals.

## Success metrics

| Metric | Type | Target | Why it matters |
|---|---|---|---|
| % of deliveries confirmed in-app (vs. SMS, WhatsApp or call to dispatch) | Primary (leading) | 50% → 70% (+20 pts) by week 8 | Directly measures drivers abandoning the workaround |
| Median time per stop, from arriving to Mark Delivered | Leading indicator | ≥40% reduction from the week-0 baseline | Measures the doorstep friction itself (3 taps across 3 screens today) |
| Proof-of-delivery photos that fail with no warning | Leading indicator | ~35% today → 0%: every photo is sent or shown as waiting, then sent when signal returns | First-attempt success (~65% today) depends on signal; what the app controls is never losing a photo silently |
| Driver CSAT, account NPS, renewal rate | Lagging outcome | Month-over-month improvement for 3 months | Links the driver experience to retention and revenue |
| Daily adoption of route optimizer, live dispatch and compliance checklist | Guardrail | No drop greater than 5% | Protects the core workflows the existing base relies on |
| Revenue and renewal on accounts that use demoted features (e.g. financial reporting) | Guardrail | No drop greater than 5% | Low-adoption features may still matter to high-value accounts |
| Delivery accuracy and failed-delivery rate | Guardrail | No drop greater than 5% | A faster flow must not cause more errors |
| App crash rate on long routes | Guardrail | No increase | Crashes are what push drivers to paper manifests |

## Business case

Account-level ARR isn't available to this team, so the case rests on operating numbers we do have. Renewal rate stays as the lagging outcome metric (see the M6 dashboard).

| What changes | Today | At the week-8 goal (70%) | At the experiment's minimum detectable lift (+3 pts) |
|---|---|---|---|
| Deliveries a driver confirms off-app (text, call or paper), per day | ~20 of 40 (50%) | ~12 of 40 (8 fewer, −40%) | ~18.8 of 40 (1.2 fewer) |
| Off-app confirmations dispatch handles for a 200-driver cohort, per day | ~4,000 | ~2,400 (1,600 fewer) | ~3,760 (240 fewer) |
| Off-app confirmations for a 200-driver cohort over a 22-day working month | ~88,000 | ~52,800 (35,200 fewer) | ~82,700 (5,300 fewer) |
| Time lost when the app crashes mid-route (Android 12/13, 40+ stops) | ~20 min per crash on the phone with dispatch | Seconds; route reopens on the current stop | Same |
| Proof-of-delivery photos that fail with no warning | ~35% | 0% | 0% |

*Assumes 40 deliveries per driver per day and 22 working days a month, as in the M5 sample-size calculation.*

**Still to measure before the funding decision:** how often the app crashes on long routes (sets the hours recovered per month) and the engineering estimate for B11. Both are week-0 items.

---

## Pre-work · Hypothesis check

- **Role (who you are solving for, from M2):** A frontline delivery driver who runs 40+ stops a day and spends their whole shift in the RouteLogic mobile app.
- **Goal (what this user is ultimately trying to achieve):** Get through every stop quickly and with confidence, without fighting the app at each doorstep.
- **Friction / moment of misery (the specific pain blocking their goal):** Feature bloat has buried the actions drivers repeat all day. "Start Route" (about 30 uses a day) sits 2–3 levels deep, and "Mark Delivered" takes 3 taps across 3 screens, often in bad weather with a package in hand. All 7 focus-group drivers said core-action speed matters more than any new feature. Drivers text dispatch instead, and 5 of 7 carry a paper manifest in case the app crashes on long routes.
- **Current workaround (the external tool or manual process they rely on, from M2):** SMS/WhatsApp messages to dispatch, phone calls to dispatch, a printed paper manifest, phone screenshots of the route, and the driver's own memory of local roads and site access.
  1. **Before the shift:** At the depot, while there's signal, screenshot the stop list and keep a paper manifest in the cab as a backup.
  2. **On the road:** Ignore parts of the optimized route and drive around known closures and access problems from memory, repeating the same corrections every day.
  3. **At the doorstep:** Skip the 3-screen "Mark Delivered" flow and text or WhatsApp dispatch to confirm the drop-off or report a failed delivery.
  4. **Proof of delivery:** Retake the photo up to 3 times, because about 35% of uploads fail on weak signal with no confirmation.
  5. **When the app fails:** Switch to paper or screenshots and call dispatch to have the remaining stops read out, which takes about 20 minutes.
- **Problem Hook (M1):** We must eliminate the unnecessary complexity from the RouteLogic platform that is hindering our core user base from obtaining value from the product and driving them towards competitive alternative solutions, putting our market leadership and customer renewals at risk.
- **Value Proposition (M1, revised):** For frontline delivery drivers who spend their whole shift in the RouteLogic app, we will make the actions they repeat all day fast: Start Route one tap away on the home screen, and Mark Delivered cut from 3 screens to a single tap-and-photo step on the stop screen, and make sure deliveries confirm reliably on weak signal. Drivers can then stop relying on texts, calls and paper manifests, and their fleets get a tool their drivers actually use instead of switching to leaner competitors.

## Read your data snapshots

- **Does the low adoption confirm your persona is burdened by tools they don't use?** Yes. Drivers rarely use the ancillary features: financial reporting (3%), predictive ETAs (11%) and shift scheduling (15%). Their core features see much higher use: live dispatch (88%) and route optimizer (72%). Coordinators use shift scheduling more (42%), but it isn't part of the driver's moment of misery. Low adoption shows these features are unused. It doesn't by itself prove they slow down core actions; the workflow data below is the stronger evidence for that.
- **Does the workflow data match the manual process or hack you documented in M2?** Yes. Core daily workflows take far longer than they should: Mark Delivered takes 3 taps across 3 screens at each of 40+ stops, Start Route sits 2–3 levels deep despite about 30 uses a day, and the compliance step takes 14.6 minutes per shift. Together with about 35% of proof-of-delivery uploads failing on weak signal, this explains why drivers confirm deliveries by text or WhatsApp and keep paper manifests as a backup.
- **Which CSAT cell maps most directly to your persona's friction, and how does the NPS trend justify the urgency?** NPS has declined steadily for two years, in line with rising churn. CSAT is weak to critically low on features central to the daily workflow. Together these support the urgency of the Problem Hook: the core experience is wearing down satisfaction, and renewals are at risk.

## Step 3 · Craft your hypothesis

- **Qualitative evidence (from M2):** "Start Route" (about 30 uses a day) sits 2–3 levels deep, and "Mark Delivered" takes 3 taps across 3 screens, often in bad weather with a package in hand. All 7 focus-group drivers said core-action speed matters more than any new feature, and 5 of 7 carry a paper manifest in case the app crashes.
- **Quantitative evidence (from M3):**
  - Mark Delivered takes 3 taps across 3 screens at each of 40+ stops a day, and the compliance step takes 14.6 minutes per shift.
  - About 35% of proof-of-delivery photo uploads fail on weak signal, with no confirmation to the driver.
  - Only 50% of deliveries are confirmed in the app today. The other half go through SMS, WhatsApp, a call to dispatch or paper.
  - 7 of 7 focus-group drivers rank core-action speed above new features, and 5 of 7 keep a paper manifest as a backup.
- **Persona:** A frontline delivery driver running 40+ stops a day. Their goal is to complete every stop quickly and confidently. Their friction is that buried core actions push them onto SMS, phone calls and paper workarounds.
- **Problem you are solving:** Drivers need 3 taps across 3 screens to mark a delivery and 2–3 levels of navigation to start a route, so they bypass the app by texting dispatch and carrying paper.
- **Strategic outcome (the business link):**
  1. **Behaviour change:** Drivers complete Start Route and Mark Delivered in the app instead of by text, call or paper.
  2. **Operational value:** Dispatch gets real-time, accurate delivery status without manual follow-up calls or re-reading routes after a crash (about 20 minutes per incident). Fleets get reliable proof of delivery, which cuts disputes and failed-delivery costs.
  3. **Customer value:** Fleet operators see higher driver productivity and lower dispatch workload, which is the ROI they renew on.
  4. **Business outcome:** Satisfaction recovers (CSAT and NPS), fewer accounts move to leaner competitors or general-purpose tools, and renewal rates are protected. That defends the market leadership named in the Problem Hook.
- **Primary success metrics (leading indicators):**
  - **% of deliveries confirmed in-app** rather than by SMS, WhatsApp or call to dispatch (main metric).
  - **Median time per stop, from arriving to Mark Delivered.**
  - **First-attempt success rate for proof-of-delivery uploads.**
- **Lagging outcome metrics:** Driver CSAT, account NPS and renewal rate.
- **Guardrail metrics (must not drop):**
  - Daily adoption of route optimizer, live dispatch and compliance checklist.
  - Revenue and renewal on accounts that use the features being demoted, such as financial reporting.
  - Delivery accuracy and failed-delivery rate.
  - App crash rate on long routes.
- **Decision window:** 8 weeks from launch to the first decision, then 3 months of monitoring to confirm the trend holds month over month. Median time per stop is baselined in week 0, before launch.
  - **Scale:** In-app delivery confirmations rise from 50% to at least 70% (+20 points), and median time per stop falls by at least 40%, with all guardrails stable.
  - **Pivot:** Time to deliver improves but SMS and calls to dispatch don't fall. That means the friction is somewhere else, most likely connectivity or upload reliability, so the focus should move there.
  - **Kill / roll back:** Any guardrail metric falls by more than 5%.
