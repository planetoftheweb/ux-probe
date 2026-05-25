# UX Probe

A small bundle of prompts for running structured UX tests on any web app, using Claude with browser tools.

These aren't tied to any specific product. Point them at your own app, a competitor's, a vendor tool you're evaluating, or an open-source project you're considering — they'll work.

## What's in the bundle

Seven shortcuts, organized from "daily driver" to "specialized."

| Shortcut | When to use |
|---|---|
| `/ux-test-batch` | After a meaningful change. Five fresh personas, full discovery. |
| `/ux-test-one` | After a small fix. One persona, fast regression check. |
| `/ux-demo-personas` | When you need demo-legible runs for video, screenshots, or piping into Lovable. |
| `/ux-audit-state` | Inspect storage vs UI without running a flow. |
| `/ux-stress-confused` | Adversarial input quality test. |
| `/ux-stress-mobile` | Responsive check at 390×844. |
| `/ux-output-quality` | Audit whatever the app produces — files, exports, summaries. |

## How to use

1. Open the web app you want to test in a browser tab Claude can see.
2. Run the shortcut. Each one self-discovers the app's surface area, so no configuration is needed.
3. Claude returns a regression table and a fix prompt in a markdown code block.
4. Paste the fix prompt into Claude Code (or your coding agent of choice).
5. When the fix lands, run `/ux-test-one` to verify.

That's the whole loop.

## Why these work

Three design choices that matter:

**Personas are invented fresh every run.** No registry to maintain, no staleness. Each run probes a different demographic, domain, and tech-skill combination, which surfaces edge cases you'd never script.

**Fix prompts come back as markdown code blocks.** They're meant to be copied straight into a coding agent without editing. The prompts deliberately exclude items already known to be in flight, so the queue stays clean.

**State + UI are always cross-checked.** Lots of bugs hide between "data was saved" and "the user sees it." Every shortcut that runs a flow verifies both.

## Installing as Claude Extension shortcuts

In the Claude browser extension, open shortcut settings and paste each prompt into its own slot. The slash command is just the name — Claude reads the body when invoked.

You can rename the prefix if `/ux-` doesn't fit your habits — `/qa-`, `/probe-`, `/test-` all work. Find and replace one token across all seven files.

## What this bundle is NOT

It's not automated CI testing. Claude reads, thinks, and improvises — that's the point, but it also means runs aren't deterministic. Use these for exploratory, hands-on QA, not for blocking deploys.

It's also not a substitute for accessibility audits, security testing, or load testing. It's a sharper version of "have a smart person click through your app and tell you what's wrong."

## Origin

This methodology emerged from a multi-session test loop on a real product where the pattern crystallized into: one fresh persona → end-to-end run → regression table → code-block fix prompt → ship → repeat. The shortcuts here are the generalized form of that loop.

## License

MIT. Do whatever you want with these. Attribution appreciated but not required.
