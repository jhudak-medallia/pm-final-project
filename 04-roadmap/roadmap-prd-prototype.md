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
3. **Weeks 4–8:** Ship the one-tap Mark Delivered flow with offline stop-list caching and background POD retry. Compare against a holdout cohort.
4. **Week 8:** Decide to scale, pivot or roll back, using the M3 thresholds. Monitor for 3 months after that.

## PRD snippets

- **Problem:** At the doorstep, a driver holding a package needs 3 taps across 3 screens to mark one delivery. The app can't confirm that the proof-of-delivery photo uploaded, and it can crash on long routes. Texting dispatch is faster and safer, so the app stops being the system of record.
- **Goal:** Make in-app confirmation the fastest and most trustworthy option at every stop.
- **Target user:** A frontline driver running 40+ stops a day, often on weak signal.
- **Must-haves (B11):**
  1. One-tap **Mark Delivered** from the stop screen, with failed delivery one more tap away.
  2. **Start Route** pinned to the home screen.
  3. The stop list is **cached on the device**, so a crash or lost signal never wipes the remaining route.
  4. The Android 12/13 crash on 40+ stop routes is fixed.
  5. **POD photo uploads queue and retry in the background**, with a visible "sent / pending" state.
- **Must-have (B6):** Push alert when dispatch changes the route, with a tap to open the updated stop list.
- **Out of scope:** AI ETA (B7), coordinator tooling (B3/B4/B5/B10), exec analytics (B8), and any new driver-facing feature that doesn't remove a tap, a crash or a failed upload.
- **Success metrics:** In-app confirmation from [baseline]% to [baseline + 20 pts]%; ≥40% fewer taps and less time to Mark Delivered; first-attempt POD success above ~65%.
- **Guardrails:** Delivery accuracy and failed-delivery rate may not drop more than 5%. Crash rate on long routes may not increase. Adoption of route optimizer, live dispatch and compliance checklist may not drop more than 5%.
- **Risk to watch:** One-tap delivery could cause mis-taps. Mitigate with a 5-second undo and a check against the GPS location ("you're 300 m from this stop").

## Wireframes / prototype

_[screenshot or link to your prototype]_

---

## Responses

### Scan the backlog & set a human baseline

- **My instinctive highest-impact picks before Claude (2 to 3 feature IDs + why they move my M3 metric):** B6 Driver Alert Notifications (push alerts on route changes and compliance flags, from M2 interviews) and B7 Contextual AI ETA Display (surface predictive ETA inline, current adoption 11%). I expected both to improve the driver experience and route efficiency, driving more in-app engagement and less use of WhatsApp as the source of truth for daily routes.

### Override with your evidence

- **Where did you override Claude? (feature + old vs. new score or lane + why):** _[Insert Claude's original score or lane for each.]_ I moved **B7 from my own Now pick to Later/Explore**. My M3 data lists predictive ETAs (11%) among the features drivers *don't* use, and all 7 focus-group drivers ranked core-action speed above any new feature. Adding an ETA inline at the doorstep adds the clutter my moment of misery describes. I kept **B6 in Now, as the quick win rather than the major project**. It brings route changes into the app instead of WhatsApp, but it doesn't fix the doorstep.
- **Did Claude over-value a Sales/Eng request your M2 interviews don't support?:** _[Confirm against Claude's scoring.]_ **B8 Fleet Analytics Manager View (Sales)** serves an exec persona. My M2 research says admin and reporting are already the product's strength, while frontline reliability is what's failing. In the other direction, Engineering rated "core actions buried 2–3 levels deep" as only Medium, even though research ties it directly to adoption and renewal risk.
- **Did it underweight something your M3 cohort/funnel data strongly supports?:** Yes. **The backlog has no item for the doorstep at all.** My M3 hypothesis, workflow data and ~35% POD upload failure rate all point to one-tap Mark Delivered, Start Route on home, and a crash-safe offline stop list. I added this as **B11 · Crash-Safe One-Tap Delivery**, sourced from M2 UXR, M2 bug reports and M3 data. Most of the existing backlog (B3, B4, B5, B10) targets Coordinators, not my driver persona.

### Check the roadmap before you ship

- **My Now lane: one major project + one quick win, and what each ships:**
  - **Major project, B11 Crash-Safe One-Tap Delivery:** one-tap Mark Delivered, Start Route on home, stop list cached on the device, the Android 12/13 40+ stop crash fixed, and POD photos that retry in the background with a visible status.
  - **Quick win, B6 Driver Alert Notifications:** a push alert on route changes, so drivers stop relying on dispatch's WhatsApp group for updates.
- **My 70 / 20 / 10 check: mix reported in the file matches what I intend to ship:**
  - **70% core:** B11 and B6, driver core-loop reliability and speed.
  - **20% adjacent:** B1 and B2, the driver's compliance and admin time.
  - **10% explore:** B7, re-scoped as a dispatcher/customer-facing ETA test.
- **What I cut, and the "no" I'm protecting the scope from:** I'm saying no to any new driver-facing feature in Now, AI ETA (B7) included. Every Now item has to remove a tap, a crash or a failed upload. I'm also saying no to Coordinator and exec tooling (B3, B4, B5, B8, B10) this cycle, because it serves a different persona and doesn't move in-app confirmation.
- **My Later backlog: explore bets and requests I'm parking, and where each came from:**
  - B7 AI ETA, from M3 Adoption (an explore bet).
  - B3 Shift Handoff Wizard, from M2 UXR.
  - B4 Mobile-First Coordinator Dashboard, from M2 Journey.
  - B5 Step Progress Indicator, from M3 Funnel.
  - B8 Fleet Analytics, from Sales.
  - B9 Audit Trail Export, from Legal/CS. Pull it forward if it's contractually required.
  - B10 Coordinator Training, from CS.
