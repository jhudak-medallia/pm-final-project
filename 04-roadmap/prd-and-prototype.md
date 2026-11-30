# PRD & Prototype Sprint

> **Module 4 · Lab 2.** Repo file `04-roadmap/prd-and-prototype.md` — part of your submission.
> Do the lab in the **Module 4 · Exercise 2 Guide** (linked from the Module 4 deck), then click **⬇ Download .md** — it saves as this exact file. Commit it here.
> It deepens the top feature from your `roadmap-prd-prototype.md` and feeds the **Roadmap, PRD & Prototype** slide of your Module 6 deck.

## Responses

- **The "Now" feature I'm scoping (name + one-line core description):** **B11 · Crash-Safe Fast Delivery.** A driver confirms a delivery from the stop screen by tapping Delivered and taking the photo, even with no signal, and the route survives an app crash with 0 stops lost. This makes the app faster and more trustworthy than texting dispatch, moving in-app confirmation from 50% to 70% by week 8.

- **My finalized Must-Haves (after overriding the AI):** Only three. Each one traces directly to the moment of misery and the primary metric.
  1. **M1 · The route survives a crash.** The stop list and progress are saved on the phone. When the app reopens, the driver lands on the current stop with 0 stops lost and sees "Route restored · resuming Stop N." This removes the 20-minute call to dispatch that makes 5 of 7 drivers carry a paper manifest.
  2. **M2 · Mark Delivered from the stop screen:** tap Delivered, which opens the camera, then take the photo, which confirms the delivery. One screen, no menus, instead of today's 3 screens.
  3. **M3 · Confirming works with no signal.** The delivery is saved on the phone right away, the photo waits in a queue and sends itself when signal returns, and the driver always sees "Sent" or "Waiting for signal." Today about 35% of uploads fail silently.

- **What I demoted from Must → Should/Won't, and why:** My test was whether the driver can still confirm deliveries in-app without the item. If so, it isn't a Must.
  - **Should: failed-delivery recording** with a preset reason. Claude proposed it as a Must with a "2 taps or less" rule. I demoted it because the tap count was more specific than my evidence supports, and it doesn't address the moment of misery.
  - **Should: 5-second undo.** It's important for the accuracy guardrail, but it isn't essential to fixing the moment of misery. It's first in line for the next release.
  - **Should: root-cause fix for the Android 12/13 crash.** M1 makes any crash cost seconds instead of 20 minutes, so the release doesn't wait on a crash investigation of unknown length.
  - **Should:** a GPS distance check before confirming, and Start Route pinned to the home screen.
  - **Won't (now):** auto-marking delivered on arrival (GPS drifts up to 200 m); inline AI ETA (B7, 11% adoption); signature or multi-photo proof of delivery; route-change push alerts (B6, shipped separately as the Now quick win); offline maps; Coordinator tooling (B3, B4, B5).

- **One thing my PRD makes explicit that a vague brief would have missed:** That "one tap" is the wrong goal, and that the app must never claim something it hasn't done. A brief saying "make delivery one tap" would ship something that's either too easy to trigger by accident or skips the proof of delivery. The PRD defines the minimum complete workflow instead: tap Delivered, then take the photo, on one screen. It also sets a safety guard: "Delivered" and "Sent" only appear for things actually saved or uploaded. Silent upload failures taught drivers to distrust the app, and a false "Sent" would push them back to WhatsApp and corrupt the 50% → 70% metric.

- **Where the prototype revealed a gap in my PRD logic (what I updated):**
  1. **"One tap" wasn't a viable usability pattern.** A functional end-to-end delivery needs the proof-of-delivery photo, and a single tap on mobile is too easy to trigger by accident at a doorstep. I changed the PRD to tap Delivered → take photo. I also dropped the tap count from the metric (3 → 2 taps is only about 33%) in favour of a ≥40% reduction in median time per stop.
  2. **A green "All photos sent" checkmark sat on the stop I hadn't delivered yet.** Clicking through as a driver, the Stop screen showed a confirmation before I'd tapped Delivered or taken the photo. The flow felt backwards, and a checkmark next to an undelivered stop reads as "this one's done." The status was about earlier stops, not the current one. I updated the PRD: the Stop screen shows nothing when everything has sent, and only a neutral "earlier photos waiting for signal" notice when it hasn't. The photo status for each stop moved to the Success screen, right after the driver confirms it.
  3. **The double-tap guard blocked real, fast drivers.** The first version ignored any tap within 0.4 seconds of the previous one, so a quick photo right after tapping Delivered was dropped. I changed the rule so each button only works on its own screen. A double tap can't record a stop twice, and a fast driver is never slowed down.
  4. **The crash and signal edge cases needed explicit rules.** Testing showed what happens when signal drops mid-upload or the app crashes while a photo is sending. I added edge cases to the PRD: the photo stays "waiting" until the upload actually succeeds, and photos that were mid-upload stay on the phone through a crash.

- **My shareable prototype URL:** https://jhudak-medallia.github.io/pm-final-project/04-roadmap/prototype.html. It's the file [`04-roadmap/prototype.html`](prototype.html) in this repo, with a screenshot at [`04-roadmap/prototype.png`](prototype.png).
