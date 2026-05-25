# /ux-test-one

**When to use:** After a small fix. Fast regression check with one persona.

---

Run one fresh user test on the web app in the current tab.

Invent a creative new persona — different country, domain, and demographic from anything obvious. Go end-to-end through the primary flow with realistic answers.

If I've shared a recent fix prompt or list of expected changes earlier in this conversation, specifically verify those landed. Otherwise, just probe for regressions broadly.

Note any regressions, loading states lasting more than ~1.5 seconds, non-contextual or generic-feeling content, cosmetic changes (removed UI, layout shifts), and persistence issues.

After the run, verify both the underlying state (localStorage, IndexedDB, or whatever the app uses) AND the rendered UI reflect what you just did.

Deliver:
1. A regression table with one row per item verified plus any new findings.
2. A fix prompt in a markdown code block covering ONLY new items — do not repeat anything you can tell is already in flight.
