# Think It Through — Decision Helper

**Purpose**: Get structured analysis of any decision: pros, cons, blind spots, and recommendation
**Trigger**: Siri ("Hey Siri, Think It Through") or Home Screen widget

## Actions
1. **Ask for Input** — "What decision are you facing?"
2. **Use Model** (Private Cloud Compute) — Prompt:
   "For this decision: [input], provide a structured analysis:

   ## Arguments FOR (3 strongest)
   1.
   2.
   3.

   ## Arguments AGAINST (3 strongest)
   1.
   2.
   3.

   ## Blind Spots (2 things you're probably not considering)
   1.
   2.

   ## Recommendation
   [Clear recommended approach with reasoning]"
3. **Create Note** — Title: "Decision: [input excerpt]", Folder: "AI Decisions"
4. **Show Content**
