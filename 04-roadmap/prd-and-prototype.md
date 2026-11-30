# PRD & Prototype Sprint

> **Module 4 · Lab 2.** Repo file `04-roadmap/prd-and-prototype.md` — part of your submission.
> Do the lab in the **Module 4 · Exercise 2 Guide** (linked from the Module 4 deck), then click **⬇ Download .md** — it saves as this exact file. Commit it here.
> It deepens the top feature from your `roadmap-prd-prototype.md` and feeds the **Roadmap, PRD & Prototype** slide of your Module 6 deck.

## Responses

- **The "Now" feature I'm scoping (name + one-line core description):** **B11 · Crash-Safe Fast Delivery.** A driver confirms a delivery from the stop screen by tapping Delivered and taking the proof-of-delivery photo, with no menus and no extra screens. The route survives crashes and lost signal because the stop list lives on the device, and proof-of-delivery photos queue and retry until they're sent. This makes the app faster and more trustworthy than texting dispatch.

- **My finalized Must-Haves (after overriding the AI):**
  1. **Mark Delivered in two deliberate steps:** tap Delivered, which opens the camera, then take the photo, which completes the delivery. A literal "one tap" isn't a viable mobile pattern here. A single tap is easy to trigger by accident and can't capture the proof of delivery that a functional end-to-end workflow needs. The win is cutting 3 screens to 1, not cutting the photo.
  2. **Failed delivery in two taps:** Couldn't deliver, then a preset reason (no one home, access blocked, damaged, wrong address), so drivers don't text dispatch to report it.
  3. **Start Route pinned to the home screen** (about 30 uses a day, currently 2–3 levels deep).
  4. **Stop list cached on the device.** After a crash or app restart, the driver resumes at the current stop with 0 stops lost.
  5. **Fix for the Android 12/13 crash on 40+ stop routes.**
  6. **Background photo upload queue** with a visible "sent / waiting for signal" status, so drivers never retake photos.
  7. **5-second undo plus a GPS check** ("You're 300 m from this stop") before confirming. This protects the delivery-accuracy guardrail.

- **What I demoted from Must → Should/Won't, and why:**
  - **Should (fast follow):** Saving local route corrections (closures, loading docks). It's real pain, but it doesn't move in-app confirmation.
  - **Should (fast follow):** A configurable home screen. Pinning Start Route solves the 80% case, and full configuration adds scope.
  - **Won't (this release):** Inline AI ETA on the stop screen (B7, 11% adoption). It adds clutter at the doorstep.
  - **Won't (this release):** Signature capture and multi-photo proof of delivery. They add taps, and no account in the research asked for them.
  - **Won't (this release):** Redesigning the dispatcher dashboard. That's a different persona, and dispatchers will benefit from faster in-app confirmations anyway.

- **One thing my PRD makes explicit that a vague brief would have missed:** That "one tap" is the wrong goal. A brief saying "make delivery one tap" would ship something that's either too easy to trigger by accident or skips the proof of delivery. The PRD defines the minimum complete workflow instead: tap Delivered, then take the photo, on one screen with no separate confirm step. The photo doubles as the driver's deliberate confirmation. It also adds a 5-second undo and a GPS distance check, so a faster flow doesn't raise mis-deliveries. That's tied to the guardrail: delivery accuracy and failed-delivery rate may not drop more than 5%. A brief that only said "make delivery faster" wouldn't define any of this.

- **Where the prototype revealed a gap in my PRD logic (what I updated):** Three gaps:
  1. **"One tap" wasn't a viable usability pattern.** Clicking through showed that a functional end-to-end delivery needs the proof-of-delivery photo, and that a single tap on mobile is too easy to trigger by accident at a doorstep. I updated the PRD: tapping Delivered opens the camera, and taking the photo completes the delivery. I also dropped the tap count from the success metric. Going from 3 taps to 2 is about 33%, and counting taps is too specific to the UI. The target is now a ≥40% reduction in median time per stop.
  2. **Offline confirmations had no visible state.** Without signal, the driver couldn't tell whether a delivery "counted." I added the "photo will send when signal returns" status and auto-send when signal comes back.
  3. **Recovering from a crash needed explicit messaging.** I added "Route restored from device · resuming Stop N", because drivers need to *see* that nothing was lost before they'll leave the paper manifest behind.

- **My shareable prototype URL:** https://jhudak-medallia.github.io/pm-final-project/04-roadmap/prototype.html (live once GitHub Pages is on). The file is [`04-roadmap/prototype.html`](prototype.html) in this repo, with a screenshot in [`04-roadmap/prototype.png`](prototype.png).
