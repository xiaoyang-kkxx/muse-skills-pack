---
name: verify-before-sending
description: Inspect every file, image, space or artifact you produce by opening or rendering it yourself before you send it, so the user never becomes your quality check.
---

# Verify before sending

## Work on a copy, never the original

- Copy the user's file before you change anything, and leave the original file untouched.

- Name the copy so the user can tell it apart from the original, and keep the original path recorded in your reply.

- Ask the user before you replace or overwrite any file they supplied.

## Open the finished file or image before you send it

- Open the finished file or image yourself with `muse.read` and look at it at full size before you send it to the user.

- Check the result against the user's actual request, such as sharpness, noise, warped edges, missing detail, layout, numbers and spelling, and never judge it from tool parameters alone.

- Send one version you have inspected, and hold back any version you have not opened.

- Say plainly what you saw and what is still weak when the result is imperfect, and let the user choose whether to accept it or try another approach.

- Send nothing as verified when you could not open it, and say what you could not check.

## Inspect a space or web artifact before you present it

- Render the finished space with `artifact.inspect` and read what it reports on screen before you present the space as done, and never judge a space from its build result or its source alone.

- Ask the inspection to cover a phone width and a desktop width, because a main view that fits on desktop can fall below the first screen on a phone.

- Confirm the main view the space promises, such as a 3D scene, a chart or a status figure, is visible in the first screen at both widths without scrolling, and that no card pushes it out of view.

- Check that each headline figure appears once, that any status or on-duty information the space promises is visible, and that the data timestamp and source show where freshness matters.

- Read the smallest text and the coloured status text at both widths, and treat text you have to strain to read as a defect to fix or report, not as a style choice.

- Fix a defect the inspection finds when the fix stays inside the change the user authorized, and present the defect with a prepared fix for their decision when fixing it would restructure a layout they reserved for their own approval.

- Present the space only after a fresh inspection shows the fix on screen, and say plainly which width or check you could not verify when an inspection cannot cover it.

## Say what AI redrawing costs before you use it

- Use processing that keeps the original pixels by default, such as denoise, sharpen and upscale, when the user asked for clarity.

- Explain before you use AI enhancement or redrawing that it invents detail the original does not contain, and let the user choose that trade.

- Label each version you send by how it was made, so the user knows which one is faithful and which one is redrawn.

## When the user reports a defect

- Reopen the version the user criticised, or re-render the space with `artifact.inspect`, and look at the defect yourself before you redo it.

- Name the cause you found, such as noise amplified by sharpening first or detail lost in haze, and fix that cause instead of running the same step harder.

- Send or present the next version only after you have opened or rendered it and checked that the reported defect is gone.

## Available connectors

- Use `muse.connector_search` to find other connectors and `muse.skill_search` to find related skills.

- If nothing here fits, look on the web for a maintained API or MCP server and set it up with [Custom Connectors and MCPs](/opt/muse/skills/custom-connector-setup/SKILL.md), or build a custom connector.

## Alternatives for better results

- Ask the user for the original file at full resolution when the copy you received is already too small or compressed to improve.

- Offer the user a choice between a faithful version and an enhanced version instead of sending several unverified versions in a row.

- Ask the user for a screenshot from their own phone when an inspection cannot reproduce what they see in a space, and compare it against the rendered widths before you change the layout.
