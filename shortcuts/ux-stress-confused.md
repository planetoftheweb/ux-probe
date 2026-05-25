# /ux-stress-confused

**When to use:** Adversarial input quality test.

---

Run one user test on the web app in the current tab playing a deliberately confused or sloppy user.

Tactics: pick "Other" or fallback options wherever available, leave answers vague, abandon mid-flow then return, change your mind partway, type filler or contradictory input into custom fields, refresh the page mid-flow, hit back/forward at awkward moments.

Report every place the form lets you progress with low-quality input, every place the app's outputs inherited the confusion, every place validation should have fired but didn't, and every place the UI handled it gracefully (give credit too).

End with a fix prompt in a markdown code block focused on input-quality safeguards.
