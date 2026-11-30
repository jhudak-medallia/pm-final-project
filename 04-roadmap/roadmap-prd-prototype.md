# Roadmap, PRD & Prototype

> **Module 4 · ★ Deliverable 4.** Repo file `04-roadmap/roadmap-prd-prototype.md` — part of your submission.
> Do the lab in the **Module 4 · Exercise 1 Guide** (linked from the Module 4 deck), then click **⬇ Download .md** — it saves as this exact file. Commit it here.
> It becomes the **Roadmap, PRD & Prototype** slide of your Module 6 final deck. (Your Module 4 · Exercise 2 PRD sprint lands in `prd-and-prototype.md`.)

## Strategic anchors

- **Persona (M2):** A frontline delivery driver who runs 40+ stops a day and spends their whole shift in the RouteLogic mobile app.
- **Primary success metric (M3, leading):** % of deliveries confirmed in-app (vs. SMS, WhatsApp or call to dispatch), 50% → 70% by week 8.
- **Moment of misery (M2):** Drivers trust off-platform channels more than the product. Dispatchers call their WhatsApp group "the real system," and 5 of 7 focus-group drivers carry a paper manifest in case the app crashes. When it crashes mid-route on Android 12/13 (routes of roughly 40+ stops), drivers lose their remaining stops and spend about 20 minutes having dispatch read them out by phone.
- **Guardrail (M3):** Delivery accuracy and failed-delivery rate, no drop greater than 5%.

## High-level product roadmap

| Lane | Item | Bucket | Why it's here |
|---|---|---|---|
| **Now** (weeks 0–8) · major project | **B11 · Crash-Safe Fast Delivery** *(added from M2/M3 evidence)* | Core (70%) | It's the only item that removes the doorstep friction and the crash risk behind paper manifests. It directly moves in-app confirmation. |
| **Now** · quick win | **B6 · Driver Alert Notifications** | Core (70%) | Route changes reach drivers in-app instantly instead of after 8–15 minutes or over WhatsApp. It takes over the job dispatch's WhatsApp group does today. |
| **Next** (quarter 2) | **B1 · One-Click Compliance Checklist** | Adjacent (20%) | The compliance step takes 14.6 minutes. That's the next-largest time cost in the driver's shift, and checklist adoption is a guardrail. |
| **Next** | **B2 · Smart Daily Report Auto-Fill** | Adjacent (20%) | Cuts end-of-shift admin. This gets more reliable once B11 makes in-app delivery data trustworthy. |
| **Later** · explore | **B7 · Contextual AI ETA Display** | Explore (10%) | 11% adoption. Re-test it as a dispatcher/customer-facing ETA, not inline on the driver's screen. |
| **Later** · parked | B3, B4, B5, B10 | — | They serve the Coordinator persona. That's a valid but separate roadmap. |
| **Later** · parked | B8 · Fleet Analytics Manager View | — | A Sales request for an exec persona. It adds surface area and does nothing for drivers. |
| **Later** · parked | B9 · Compliance Audit Trail Export | — | A Legal/CS request. Pull it forward only if it's a contractual or regulatory commitment. |

**Milestones**

1. **Week 0:** Instrument the baseline for in-app confirmation %, median time per stop (arriving to Mark Delivered), first-attempt POD upload success, and crash rate on long routes.
2. **Weeks 1–4:** Ship B6 and pin Start Route to the home screen. Ship the Android 12/13 long-route crash fix behind a feature flag.
3. **Weeks 4–8:** Ship the streamlined Mark Delivered flow (tap Delivered, then take the photo) with offline stop-list caching and background POD retry. Compare against a holdout cohort.
4. **Week 8:** Decide to scale, pivot or roll back, using the M3 thresholds. Monitor for 3 months after that.

## PRD snippets

**B11 · Crash-Safe Fast Delivery** · Author: Me · Status: Draft · Target: High-Fidelity Prototype

### 1. The Big Picture

**Vision:** Confirming a delivery in the RouteLogic app becomes faster and safer than texting dispatch, even on a 42-stop route with no signal.

**Press release:**

> *RouteLogic drivers can put the paper manifest away.* A driver running 40+ stops no longer loses the rest of the route when the app crashes. RouteLogic now saves every stop on the phone, so it reopens on the exact stop the driver was on, with zero stops lost and no 20-minute call to dispatch to have the route read out. Marking a delivery is one screen: tap **Delivered**, take the photo, done. That replaces 3 taps across 3 screens with a package in hand.
>
> Weak signal no longer means a lost record. Each delivery is saved on the phone the moment the photo is taken. The photo waits in a queue and sends itself when signal returns, and the driver always sees whether it's **Sent** or **Waiting for signal**. Today about 35% of uploads fail silently and drivers retake photos up to 3 times. Now there's no reason to text dispatch "delivered," because the app is the record dispatch can trust.

**Success metrics:**
- **Primary:** % of deliveries confirmed in-app (vs. SMS, WhatsApp or a call to dispatch) rises from **50% to 70% by week 8**. The leading indicator is a ≥40% reduction in median time per stop, from arriving to Mark Delivered.
- **Guardrail:** delivery accuracy and failed-delivery rate, **no drop greater than 5%**.

### 2. The Details

**User stories**

1. **Crash recovery (M1).** As a driver on a 40+ stop route, I want the app to reopen on my current stop after a crash, so that I don't lose my remaining stops or spend 20 minutes on the phone with dispatch.
   - *Acceptance:* After a crash or force-close at any stop, relaunching opens the stop screen for the first undelivered stop within 3 seconds.
   - *Acceptance:* All 42 of 42 stops and their statuses are intact (0 stops lost).
   - *Acceptance:* A "Route restored · resuming Stop N" message shows for 4 seconds.
2. **Fast confirmation (M2).** As a driver at the doorstep with a package in hand, I want to mark the delivery from the stop screen by tapping Delivered and taking the photo, so that confirming in the app is quicker than texting dispatch.
   - *Acceptance:* Tapping Delivered opens the camera in under 1 second.
   - *Acceptance:* Taking the photo records the delivery. There's no confirm screen in between and no menu navigation.
   - *Acceptance:* The flow uses 1 screen plus the camera, instead of today's 3 screens.
3. **Offline confirmation (M3).** As a driver on a rural route with no signal, I want my delivery saved and my photo sent automatically when signal returns, so that I never retake photos or text dispatch to be sure it counted.
   - *Acceptance:* With no signal, the delivery is still recorded and the photo shows "Waiting for signal."
   - *Acceptance:* When signal returns, every queued photo sends with no action from the driver.
   - *Acceptance:* The status changes to "Sent" only after the upload succeeds.

**Screens to build**

| # | Screen | UI elements |
|---|---|---|
| 1 | **Entry point: Stop screen** | Progress ("Stop 12 of 42 · 11 done"); address and delivery note; parcel ID; signal indicator; a neutral notice **only when earlier photos are still waiting** ("⏳ 2 earlier photos waiting for signal · will send automatically"), hidden when everything has sent so nothing on this screen suggests the current stop is done; a large **Delivered** button in the thumb zone (at least 64 px tall, no scrolling); a "Route restored · resuming Stop N" banner shown after a relaunch |
| 2 | **Feature core: Proof-of-delivery camera** | Full-screen viewfinder; stop number and address overlay so the driver can see which stop they're confirming; large shutter button (taking the photo confirms the delivery); **Cancel** (returns to Stop screen, nothing recorded) |
| 3 | **Success: Delivery confirmed** | Checkmark with "Stop 12 delivered · 10:42"; "Saved on this phone"; photo status ("Photo sent" or "Photo waiting for signal, will send automatically"); next stop preview; **Next stop →** button; auto-advance to the next Stop screen after 2 seconds |

**Functional requirements** (from the Must list)

1. **FR1 · Saved on the phone (M1).** Every change to the stop list or a stop's status is written to the phone's storage within 1 second, before the UI shows it as done.
2. **FR2 · Restore after a crash (M1).** On relaunch after a crash, the app opens the first undelivered stop within 3 seconds, with 100% of stops and statuses intact (0 lost on a 42-stop route).
3. **FR3 · One-screen confirmation (M2).** Delivered is on the Stop screen with no scrolling or menus. Tapping it opens the camera in under 1 second, and taking the photo records the delivery with no extra confirm step.
4. **FR4 · Time per stop (M2).** Median time from opening the Stop screen to a recorded delivery is at least 40% lower than today's 3-screen flow.
5. **FR5 · Works with no signal (M3).** 100% of deliveries confirmed with no signal are recorded on the phone and shown as delivered right away. No step in the flow waits on the network.
6. **FR6 · Automatic photo sending (M3).** Queued photos send automatically, oldest first, when signal returns. They keep retrying until they're sent, and the driver is never asked to retake one.
7. **FR7 · Honest status (M3).** Each photo's status is confirmed on the Success screen for the stop just delivered ("Photo sent" or "Photo waiting for signal"), and "Sent" appears only after the upload succeeds. The Stop screen shows no status when everything has sent, and a waiting notice with the real count when it hasn't.

**Smart behaviors**

| Situation | Outcome |
|---|---|
| **If** the photo is taken with no signal | **Then** record the delivery on the phone, show the Success screen with "Photo waiting for signal," and add 1 to the waiting count. |
| **If** signal returns while photos are waiting | **Then** send them automatically, oldest first, and remove the waiting notice from the Stop screen once the count reaches 0. |
| **If** the app crashes or is force-closed mid-route | **Then** relaunch on the first undelivered stop with "Route restored · resuming Stop N." Deliveries and waiting photos are kept. |
| **If** the driver cancels the camera | **Then** return to the Stop screen. The stop stays undelivered and nothing is recorded. |
| **If** the driver double-taps Delivered or the shutter | **Then** ignore the second tap, so one stop is never recorded twice. |
| **If** the driver does nothing on the Success screen | **Then** auto-advance to the next stop after 2 seconds. |
| **If** the last stop is delivered while photos are still waiting | **Then** show "Route complete · N photos waiting for signal, keep the app open." Don't show "All sent." |

**Technical constraints** (what not to build in the prototype)
- No external APIs, backend, maps, GPS or real camera. Signal, crashes and photo capture are simulated.
- No login, user accounts or settings.
- State is held in memory only, in one state object (the useState pattern). A separate in-memory "phone storage" object stands in for on-device storage so a crash can be simulated. No localStorage and no database.
- A single self-contained HTML file with inline CSS and JS and no external libraries, fonts or CDNs.

### 3. The Logistics

**Features out** (Won't Have, now):
- Auto-marking a stop delivered on arrival. GPS pins drift up to 200 m, which threatens the accuracy guardrail.
- Inline AI ETA (B7), at 11% adoption.
- Signature capture or multiple photos per delivery.
- Push alerts on route changes (B6). It ships separately as the Now quick win.
- Full offline maps and turn-by-turn navigation.
- Coordinator and dispatcher tooling (B3, B4, B5).

Not in this prototype but on the Should list: recording a failed delivery, 5-second undo, a GPS distance check, Start Route on the home screen, and the root-cause fix for the Android 12/13 crash.

**Edge cases**

| Unhappy path | Handling |
|---|---|
| A crash happens while the camera is open | The stop stays undelivered, because nothing is recorded until the photo is taken. On relaunch, the driver resumes on that stop. |
| A crash happens with photos still waiting | Waiting photos are kept on the phone and resume sending after relaunch. The count is unchanged. |
| Signal flickers during an upload | The photo stays "waiting" until the upload succeeds. It's never marked sent on a partial upload. |
| A long no-signal stretch (e.g. 15+ stops) | Every stop is still confirmed in the app, and the waiting count grows with no limit on how many deliveries can be confirmed. |
| The stop was already delivered | The Delivered button shows "Delivered 10:42" and is disabled. |
| **Safety guard: no false confirmation** | The app never shows "Delivered" or "Sent" for anything that isn't actually recorded or uploaded. A false "Sent" is how drivers learned to distrust the app (silent upload failures). It would push them back to WhatsApp and corrupt the in-app confirmation metric. |

**Decision log**
1. **Restoring the route is the Must, not fixing the crash's root cause.** Saving every stop on the phone makes any crash cost seconds instead of 20 minutes, whatever caused it. The Android 12/13 root-cause fix is a Should, so the release doesn't wait on a crash investigation of unknown length.
2. **Failed-delivery recording and the 5-second undo are Shoulds.** Neither is needed to fix the moment of misery: drivers can confirm deliveries in-app without them. Undo still matters for the accuracy guardrail, so it's first in line for the next release.

**Evals** (for the prototype test and the beta)
1. **Accuracy (0 stops lost):** across 20 simulated crashes at random points on a 42-stop route (including mid-camera and offline), 100% of deliveries and statuses are restored.
2. **Time on task:** median time from Stop screen to recorded delivery is at least 40% below today's 3-screen flow. Target: at least 4 of 5 test drivers finish a stop without help on the first try.
3. **Safety trigger (honest status):** 0 cases where "Sent" shows for a photo that hasn't uploaded, across 50 offline-then-online cycles. Any case blocks release.

## Wireframes / prototype

Prototype: [`04-roadmap/prototype.html`](prototype.html). It shows the B11 core flow, Stop screen → tap Delivered → photo → confirmed: deliveries work with no signal, photos send themselves when signal returns, and the route comes back after a crash with 0 stops lost.

![B11 prototype: Stop screen, confirmation and photo queue](prototype.png)

---

## Responses

### Scan the backlog & set a human baseline

- **My instinctive highest-impact picks before Claude (2 to 3 feature IDs + why they move my M3 metric):** B6 Driver Alert Notifications (push alerts on route changes and compliance flags, from M2 interviews) and B7 Contextual AI ETA Display (surface predictive ETA inline, current adoption 11%). I expected both to improve the driver experience and route efficiency, driving more in-app engagement and less use of WhatsApp as the source of truth for daily routes.

### Override with your evidence

- **Where did you override Claude? (feature + old vs. new score or lane + why):** None of the B1–B10 items actually addressed the moment of misery, so Claude suggested a new feature, **B11 · Crash-Safe Fast Delivery**, based on user research feedback. The override was of my own instinct: I had picked **B7 for Now**, and it moved to **Later/Explore** because my M3 data shows only 11% adoption of predictive ETAs.
- **Did Claude over-value a Sales/Eng request your M2 interviews don't support?:** No. Claude correctly parked **B8 · Fleet Analytics Manager View** as a sales exec request.
- **Did it underweight something your M3 cohort/funnel data strongly supports?:** Yes. The backlog itself had a blind spot: none of B1–B10 addresses the driver at the doorstep. My M3 data points straight at it: 3 taps across 3 screens to Mark Delivered, about 35% of proof-of-delivery uploads failing silently on weak signal, and crashes on 40+ stop routes that push 5 of 7 drivers to paper manifests. Most of the backlog (B3, B4, B5, B10) serves Coordinators instead. That gap is why I added **B11 · Crash-Safe Fast Delivery** and made it the Now major project.

### Check the roadmap before you ship

- **My Now lane: one major project + one quick win, and what each ships:** Both projects improve driver efficiency, save time and drive more in-app engagement.
  - **Major project, B11 Crash-Safe Fast Delivery:** ships a Mark Delivered flow of tap Delivered + take photo on one screen (replacing 3 taps across 3 screens), Start Route on the home screen, an on-device stop list that survives crashes, and proof-of-delivery photo uploads that retry in the background.
  - **Quick win, B6 Driver Alert Notifications:** ships push alerts for route changes, so drivers get updates in the app instead of through the WhatsApp group.
- **My 70 / 20 / 10 check: mix reported in the file matches what I intend to ship:** Yes, the mix aligns with the key persona and goals: **70% core** (B11, B6), **20% adjacent** (B1, B2), **10% explore** (B7).
- **What I cut, and the "no" I'm protecting the scope from:** The roadmap cuts the admin, coordinator and sales exec feature asks (B3, B4, B5, B8, B10).
- **My Later backlog: explore bets and requests I'm parking, and where each came from:** I like **B7 Contextual AI ETA Display (M3 Adoption)** as an explore bet once the core metric movers are shipped, to test whether it's actually valuable. Parked requests: B3 (M2 UXR), B4 (M2 Journey), B5 (M3 Funnel), B8 (Sales), B9 (Legal/CS) and B10 (CS).
