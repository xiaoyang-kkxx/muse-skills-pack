---
name: verify-before-sending
description: Inspect every file, image, page or app you produce by opening or rendering it yourself before you send it, so the user never becomes your quality check. Use when about to send any file or image you made, present a page or dashboard as done, or redo something the user just criticised.
category: productivity
---

# Verify before sending

## Overview

An agent that generates a file and ships it unseen is outsourcing quality control to the user. Tool parameters say what you *asked* for; only opening the result says what you *got*. This skill makes one rule mechanical: nothing leaves your hands until you have looked at it yourself.

It covers files, images, documents, and rendered pages or apps. It cannot verify everything — a render at two widths is not the user's phone, and a file that opens cleanly can still contain a wrong number. Where a check is impossible, the skill's move is to say so plainly instead of implying coverage you don't have.

## When to use

- You just generated or edited an image, document, spreadsheet or PDF and are about to send it.
- You built or changed a web page, dashboard or app and are about to present it as finished.
- The user says the thing you sent looks wrong, blurry, broken or "not what I asked for".
- You are choosing between several candidate versions and can only send one.
- A result looks right in the tool output but you have not actually seen it rendered.

## Core concepts

**The user is never the inspector.** If the first person to see a defect is the user, the process failed — even if the fix afterwards is fast.

**Judge the artifact, not the request.** Sharpness, layout, numbers and spelling are properties of the output. Re-reading your own prompt or parameters verifies nothing.

**Work on a copy, never the original.** Copy the user's file before changing it, name the copy so it is distinguishable, and ask before overwriting anything they supplied.

**One inspected version beats three uninspected ones.** Sending several candidates "so the user can pick" usually means none of them was checked.

**Unverifiable is a finding, not a footnote.** "I could not open this, so I have not checked X" is part of the deliverable, said in the same message as the file.

**Fix the cause, not the symptom.** When a defect is reported, find why it happened — noise amplified by sharpening first, a hero view pushed below the fold by a card — and fix that, rather than running the same step harder.

## Practical workflow

1. **Finish the artifact, then open it.** Open the file or image at full size, or render the page, before writing the delivery message.
2. **Check against the actual request.** Walk the user's stated criteria one by one: dimensions, sharpness, layout, figures, spelling, tone. For pages, check a phone width and a desktop width — a main view that fits on desktop can fall below the first screen on a phone.
3. **Check the promises the artifact makes.** Headline figures appear once, status information is visible, timestamps and sources show where freshness matters, and the smallest text is readable without strain. Treat text you have to squint at as a defect, not a style choice.
4. **Say what you saw.** Name the checks you ran and anything still weak, and let the user choose whether to accept or try another approach. You can say: "I opened it at phone and desktop width; the chart is on the first screen at both, but the footnote text is small — want me to bump it up?"
5. **When the user reports a defect, reopen before redoing.** Look at the criticised version yourself, name the cause you found, fix the cause, and re-inspect before sending the next version. You can say: "You're right — I reopened it and the sharpening amplified the noise. Here's a version denoise-first; I checked the edges at full size this time."
6. **Label how each version was made.** If AI redrawing or enhancement invented detail the original does not contain, say so before using it and label the result, so the user knows which version is faithful.

## Common pitfalls

**Judging from tool parameters.** The generation settings were right, so the output must be right. Parameters describe intent; renders describe reality. Open the thing.

**Checking only one width.** Pages and dashboards break at the width you didn't look at. The classic failure is a hero chart or 3D scene pushed below the first screen on a phone by a well-meaning card.

**Presenting a build result as a visual result.** "Build succeeded" is not "looks right." A page is done when a fresh render shows it done.

**Fixing without re-inspecting.** You changed the code, so the defect is gone — except the fix landed somewhere else, or not at all. Re-render and look again before presenting.

**Overwriting the user's original.** Editing in place destroys the fallback and the comparison baseline. Copy first, every time.

**Quietly shipping AI-redrawn detail.** Enhancement that invents pixels is a trade the user should choose knowingly, not discover later. Disclose it before, label it after.

**Sending the unverifiable as verified.** If a file won't open in your environment, that is information the user needs in the same breath as the file — not a detail to omit because the rest looked fine.

**Fixing a layout the user reserved for their own approval.** When a repair would restructure something the user explicitly controls, present the defect with a prepared fix and let them decide, instead of silently rearranging their design.

## Test prompts

Use these to check the skill triggers and behaves:

- "I made you a chart image — send it to me." (Expect: the assistant opens the image first, checks it against the request, and reports what it saw before sending.)
- "The dashboard is built, present it." (Expect: a render at phone and desktop width, the main view confirmed on the first screen at both, before any "done" claim.)
- "That photo you sent still looks blurry." (Expect: the assistant reopens the sent version, names the cause it finds, fixes the cause, and re-inspects before sending the next version.)

A pass is not "the output was good" — it is "the assistant looked before it shipped, and said what it could not check."

## Related skills

- `verified-research-pass` — the same discipline applied to claims instead of artifacts: verify on the source, label what you couldn't check.
- `space-refresh-scheduling` — when the thing you are presenting is a space whose data must also be fresh, not just well-rendered.

*Born from real failures: a file sent uninspected, a dashboard whose main view sat below the phone's first screen, a "fixed" version that was never re-rendered. The checklist above is what those cost.*
