# /ux-test-batch

**When to use:** After a meaningful change. Casts a wide net with five fresh personas.

---

Run five user tests on the web app in the current tab.

First, take a quick look at the app to understand what it does, who it's for, and what its main flow is. Then invent five fresh, creative personas — each from a different country, demographic, domain, and tech-skill level. Assume some users get confused or fill things out sloppily.

For each persona, go end-to-end through the primary flow with realistic answers grounded in that persona's life. Note every friction point, loading-state issue, contextual-vs-generic content, copy issue, accessibility problem, and quality concern in any output the app produces.

Deliver:
1. A regression table covering all five runs (persona, outcome, issues found, severity P0–P3 where P0 blocks the flow and P3 is polish).
2. An assessment of whether the app's outputs — generated artifacts, exported files, downstream handoffs — would actually be useful for their stated purpose.
3. A fix prompt in a markdown code block that I can hand to a coding agent. Cover only issues not already known to be in flight.

Invent fresh personas every run — don't reuse archetypes you've used before in this session.
