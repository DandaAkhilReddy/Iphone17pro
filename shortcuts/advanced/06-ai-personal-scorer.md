# AI Personal Scorer

**Purpose**: AI reviews your writing and returns structured scores — auto-rewrites if quality is low
**Complexity**: High (Dictionary output + conditional)

## Actions Flow

1. **Enable Share Sheet Input** — Tap ⓘ (info icon) at the bottom → toggle 'Show in Share Sheet' ON → select input types → Done. This creates the **Shortcut Input** variable automatically.
2. **Use Model** — Output format: **Dictionary**
   - Prompt: "Analyze this text and return a JSON object with: clarity (number 1-10), tone (one of: formal, casual, aggressive, neutral), grammar_issues (number), suggested_improvement (text with specific fix)"
3. **Get Dictionary Value** — get "clarity"
4. **If** clarity < 5
   - **Use Model** — "Rewrite this text to significantly improve clarity while keeping the same message: [original input]"
   - **Show Alert** — "Your text scored [clarity]/10. Here's an improved version."
   - **Copy to Clipboard** — improved text
5. **If** tone = "aggressive"
   - **Show Alert** — "Warning: Your text has an aggressive tone. Consider softening it before sending."
6. **Otherwise**
   - **Show Content** — "Score: [clarity]/10 | Tone: [tone] | Grammar issues: [count]"

## Tips
- Use Dictionary output format — it's incredibly powerful for structured responses
- Great for reviewing emails before sending
- Combine with Email Tone Adjuster for a full writing pipeline
