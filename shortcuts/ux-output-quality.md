# /ux-output-quality

**When to use:** Auditing whatever artifacts the app generates.

---

Pick three completed records / outputs from the app in the current tab with the most varied content. For each, open or export whatever artifacts the app produces (files, PDFs, summaries, dashboards, emails, code, etc.) and read them in full.

Evaluate as if you were the intended downstream consumer receiving these cold (a human reader, another tool, an AI agent, a teammate — whatever the app targets):
- Is the content specific enough to act on without follow-up?
- Are constraints, scope, and edge cases clear?
- Is there contradiction between outputs?
- Is anything generic boilerplate vs. truly grounded in the input?
- Would a downstream AI tool (Lovable, Claude Code, Codex, AI Studio) be able to use this productively?

Deliver a per-output quality matrix and a fix prompt in a markdown code block focused on output generation quality.
