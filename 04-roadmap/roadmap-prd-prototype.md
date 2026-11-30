# Roadmap, PRD & Prototype

> **Module 4 · ★ Deliverable 4.** Repo file `04-roadmap/roadmap-prd-prototype.md` — part of your submission.
> Do the lab in the **Module 4 · Exercise 1 Guide** (linked from the Module 4 deck), then click **⬇ Download .md** — it saves as this exact file. Commit it here.
> It becomes the **Roadmap, PRD & Prototype** slide of your Module 6 final deck. (Your Module 4 · Exercise 2 PRD sprint lands in `prd-and-prototype.md`.)

## Strategic anchors

- **Persona (M2):** A frontline delivery driver who runs 40+ stops a day and spends their whole shift in the RouteLogic mobile app.
- **Primary success metric (M3, leading):** % of deliveries confirmed in-app (vs. SMS, WhatsApp or call to dispatch), [baseline]% → [baseline + 20 pts]% by week 8.
- **Moment of misery (M2):** Drivers trust off-platform channels more than the product. Dispatchers call their WhatsApp group "the real system," and 5 of 7 focus-group drivers carry a paper manifest in case the app crashes. When it crashes mid-route on Android 12/13 (routes of roughly 40+ stops), drivers lose their remaining stops and spend about 20 minutes having dispatch read them out by phone.
- **Guardrail (M3):** Delivery accuracy and failed-delivery rate, no drop greater than 5%.

## High-level product roadmap

| Lane | Item | Bucket | Why it's here |
|---|---|---|---|
| **Now** (weeks 0–8) · major project | **B11 · Crash-Safe One-Tap Delivery** *(added from M2/M3 evidence)* | Core (70%) | It's the only item that removes the doorstep friction and the crash risk behind paper manifests. It directly moves in-app confirmation. |
| **Now** · quick win | **B6 · Driver Alert Notifications** | Core (70%) | Route changes reach drivers in-app instantly instead of after 8–15 minutes or over WhatsApp. It takes over the job dispatch's WhatsApp group does today. |
| **Next** (quarter 2) | **B1 · One-Click Compliance Checklist** | Adjacent (20%) | The compliance step takes 14.6 minutes. That's the next-largest time cost in the driver's shift, and checklist adoption is a guardrail. |
| **Next** | **B2 · Smart Daily Report Auto-Fill** | Adjacent (20%) | Cuts end-of-shift admin. This gets more reliable once B11 makes in-app delivery data trustworthy. |
| **Later** · explore | **B7 · Contextual AI ETA Display** | Explore (10%) | 11% adoption. Re-test it as a dispatcher/customer-facing ETA, not inline on the driver's screen. |
| **Later** · parked | B3, B4, B5, B10 | — | They serve the Coordinator persona. That's a valid but separate roadmap. |
| **Later** · parked | B8 · Fleet Analytics Manager View | — | A Sales request for an exec persona. It adds surface area and does nothing for drivers. |
| **Later** · parked | B9 · Compliance Audit Trail Export | — | A Legal/CS request. Pull it forward only if it's a contractual or regulatory commitment. |

**Milestones**

1. **Week 0:** Instrument the baseline for in-app confirmation %, taps and time to Mark Delivered, first-attempt POD upload success, and crash rate on long routes.
2. **Weeks 1–4:** Ship B6 and pin Start Route to the home screen. Ship the Android 12/13 long-route crash fix behind a feature flag.
3. **Weeks 4–8:** Ship the streamlined Mark Delivered flow (tap Delivered, then take the photo) with offline stop-list caching and background POD retry. Compare against a holdout cohort.
4. **Week 8:** Decide to scale, pivot or roll back, using the M3 thresholds. Monitor for 3 months after that.

## PRD snippets

- **Problem:** At the doorstep, a driver holding a package needs 3 taps across 3 screens to mark one delivery. The app can't confirm that the proof-of-delivery photo uploaded, and it can crash on long routes. Texting dispatch is faster and safer, so the app stops being the system of record.
- **Goal:** Make in-app confirmation the fastest and most trustworthy option at every stop.
- **Target user:** A frontline driver running 40+ stops a day, often on weak signal.
- **Must-haves (B11):**
  1. **Mark Delivered in two deliberate steps on one screen:** tap Delivered, which opens the camera, then take the proof-of-delivery photo, which completes the delivery. A literal single tap isn't a viable pattern here. On mobile, a lone tap is too easy to trigger by accident, especially with a package in hand, and it can't capture the photo proof that a complete delivery record needs. The goal is to remove the navigation (3 screens down to 1), not to remove the photo. Failed delivery is one more tap away.
  2. **Start Route** pinned to the home screen.
  3. The stop list is **cached on the device**, so a crash or lost signal never wipes the remaining route.
  4. The Android 12/13 crash on 40+ stop routes is fixed.
  5. **POD photo uploads queue and retry in the background**, with a visible "sent / pending" state.
- **Must-have (B6):** Push alert when dispatch changes the route, with a tap to open the updated stop list.
- **Out of scope:** AI ETA (B7), coordinator tooling (B3/B4/B5/B10), exec analytics (B8), and any new driver-facing feature that doesn't remove a tap, a crash or a failed upload.
- **Success metrics:** In-app confirmation from [baseline]% to [baseline + 20 pts]%; Mark Delivered goes from 3 taps across 3 screens to tap Delivered + take photo on one screen, with ≥40% less time per stop; first-attempt POD success above ~65%.
- **Guardrails:** Delivery accuracy and failed-delivery rate may not drop more than 5%. Crash rate on long routes may not increase. Adoption of route optimizer, live dispatch and compliance checklist may not drop more than 5%.
- **Risk to watch:** A faster flow could cause mis-deliveries. The photo step already acts as a natural confirmation. Back it up with a 5-second undo and a check against the GPS location ("you're 300 m from this stop").

## Wireframes / prototype

Clickable prototype of B11 + B6: [`04-roadmap/prototype.html`](prototype.html). Download it and open it in a browser. Once GitHub Pages is on, it's also at https://jhudak-medallia.github.io/pm-final-project/04-roadmap/prototype.html.

![Prototype: Delivered → photo flow with an offline photo queue, a route-change push alert, and undo](prototype.png)

The panel beside the phone runs four scenarios:
1. **Lose signal:** the photo queues and auto-sends when signal returns.
2. **Dispatch changes the route:** a B6 push alert opens the updated stop list.
3. **Drift 300 m from the stop:** a GPS check appears before confirming.
4. **Crash the app mid-route:** the route restores from the device with 0 stops lost.

---

## Responses

### Scan the backlog & set a human baseline

- **My instinctive highest-impact picks before Claude (2 to 3 feature IDs + why they move my M3 metric):** B6 Driver Alert Notifications (push alerts on route changes and compliance flags, from M2 interviews) and B7 Contextual AI ETA Display (surface predictive ETA inline, current adoption 11%). I expected both to improve the driver experience and route efficiency, driving more in-app engagement and less use of WhatsApp as the source of truth for daily routes.

### Override with your evidence

- **Where did you override Claude? (feature + old vs. new score or lane + why):** None of the B1–B10 items actually addressed the moment of misery, so Claude suggested a new feature, **B11 · Crash-Safe One-Tap Delivery**, based on user research feedback. The override was of my own instinct: I had picked **B7 for Now**, and it moved to **Later/Explore** because my M3 data shows only 11% adoption of predictive ETAs.
- **Did Claude over-value a Sales/Eng request your M2 interviews don't support?:** No. Claude correctly parked **B8 · Fleet Analytics Manager View** as a sales exec request.
- **Did it underweight something your M3 cohort/funnel data strongly supports?:** Yes. The backlog itself had a blind spot: none of B1–B10 addresses the driver at the doorstep. My M3 data points straight at it: 3 taps across 3 screens to Mark Delivered, about 35% of proof-of-delivery uploads failing silently on weak signal, and crashes on 40+ stop routes that push 5 of 7 drivers to paper manifests. Most of the backlog (B3, B4, B5, B10) serves Coordinators instead. That gap is why I added **B11 · Crash-Safe One-Tap Delivery** and made it the Now major project.

### Check the roadmap before you ship

- **My Now lane: one major project + one quick win, and what each ships:** Both projects improve driver efficiency, save time and drive more in-app engagement.
  - **Major project, B11 Crash-Safe One-Tap Delivery:** ships a Mark Delivered flow of tap Delivered + take photo on one screen (replacing 3 taps across 3 screens), Start Route on the home screen, an on-device stop list that survives crashes, and proof-of-delivery photo uploads that retry in the background.
  - **Quick win, B6 Driver Alert Notifications:** ships push alerts for route changes, so drivers get updates in the app instead of through the WhatsApp group.
- **My 70 / 20 / 10 check: mix reported in the file matches what I intend to ship:** Yes, the mix aligns with the key persona and goals: **70% core** (B11, B6), **20% adjacent** (B1, B2), **10% explore** (B7).
- **What I cut, and the "no" I'm protecting the scope from:** The roadmap cuts the admin, coordinator and sales exec feature asks (B3, B4, B5, B8, B10).
- **My Later backlog: explore bets and requests I'm parking, and where each came from:** I like **B7 Contextual AI ETA Display (M3 Adoption)** as an explore bet once the core metric movers are shipped, to test whether it's actually valuable. Parked requests: B3 (M2 UXR), B4 (M2 Journey), B5 (M3 Funnel), B8 (Sales), B9 (Legal/CS) and B10 (CS).
