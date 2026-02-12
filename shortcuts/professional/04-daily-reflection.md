# Daily Reflection Journal

**Purpose**: Auto-runs at 10 PM — asks about your day, AI generates reflective questions and insights
**Trigger**: Time-based automation (10:00 PM daily)

## Setup as Automation
1. Shortcuts → **Automation** tab → **+**
2. **Time of Day** → 10:00 PM → Daily → **Run Immediately**

## Actions
1. **Ask for Input** — "What happened today? (Speak or type freely)"
2. **Use Model** — "Based on this day summary: [input]

   Ask 3 deep reflective questions that would help this person grow.

   Also identify:
   - 1 pattern you notice (connecting this to general life patterns)
   - 1 thing to be grateful for (even small things)
   - 1 specific thing to do differently tomorrow"
3. **Get Current Date** — formatted as "EEEE, MMMM d, yyyy"
4. **Append to Note** — Note title: "AI Journal 2026"
   - Format: "## [Date]\n\n**My day:** [input]\n\n**AI Reflection:**\n[AI output]\n\n---"

## Tips
- After a month, create a second shortcut: "Analyze my Journal" that reads the note and asks AI to find patterns across multiple entries
- The journal builds into a powerful self-awareness tool over time
