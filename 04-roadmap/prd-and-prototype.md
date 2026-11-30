# PRD & Prototype Sprint

> **Module 4 · Lab 2.** Repo file `04-roadmap/prd-and-prototype.md` — part of your submission.
> Do the lab in the **Module 4 · Exercise 2 Guide** (linked from the Module 4 deck), then click **⬇ Download .md** — it saves as this exact file. Commit it here.
> It deepens the top feature from your `roadmap-prd-prototype.md` and feeds the **Roadmap, PRD & Prototype** slide of your Module 6 deck.

## Responses

- **The "Now" feature I'm scoping (name + one-line core description):** **B11 · Crash-Safe One-Tap Delivery.** A driver confirms a delivery with one tap from the stop screen. The route survives crashes and lost signal because the stop list lives on the device, and proof-of-delivery photos queue and retry until they're sent. This makes the app faster and more trustworthy than texting dispatch.

- **My finalized Must-Haves (after overriding the AI):**
  1. **One-tap Mark Delivered** from the stop screen. If the account requires a photo, the Delivered tap opens the camera and the shutter confirms, with no extra confirm screen.
  2. **One-tap failed delivery** with preset reasons (no one home, access blocked, damaged, wrong address), so drivers don't text dispatch to report it.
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

- **One thing my PRD makes explicit that a vague brief would have missed:** What "one tap" means when a photo is required, and how speed is kept from hurting accuracy. The PRD counts the camera shutter as the confirm action rather than adding a confirm screen. It measures taps not counting the required shutter. It adds a 5-second undo and a GPS distance check, so a faster flow doesn't raise mis-deliveries. That's tied to the guardrail: delivery accuracy and failed-delivery rate may not drop more than 5%. A brief that only said "make delivery faster" wouldn't define any of this.

- **Where the prototype revealed a gap in my PRD logic (what I updated):** Three gaps:
  1. **The photo breaks "one tap".** Clicking through showed that a required proof-of-delivery photo adds a step, so "one tap" wasn't literally true. I updated the PRD so the Delivered tap opens the camera and the shutter confirms, and redefined the tap metric as taps not counting the required shutter.
  2. **Offline confirmations had no visible state.** Without signal, the driver couldn't tell whether a delivery "counted." I added the "photo will send when signal returns" status and auto-send when signal comes back.
  3. **Recovering from a crash needed explicit messaging.** I added "Route restored from device · resuming Stop N", because drivers need to *see* that nothing was lost before they'll leave the paper manifest behind.

- **My shareable prototype URL:** https://jhudak-medallia.github.io/pm-final-project/04-roadmap/prototype.html (live once GitHub Pages is on). The file is [`04-roadmap/prototype.html`](prototype.html) in this repo, with a screenshot in [`04-roadmap/prototype.png`](prototype.png).
