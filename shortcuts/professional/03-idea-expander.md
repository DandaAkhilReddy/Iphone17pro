# Idea Expander — Two-Pass AI

**Purpose**: Raw idea → developed concept → 5 creative variations you haven't thought of
**Complexity**: Medium (2 chained AI calls)

## Actions
1. **Ask for Input** — "What's your rough idea?"
2. **Use Model (Pass 1)** — "Take this raw idea and develop it into a clear concept:
   - Target audience
   - Unique value proposition
   - Potential challenges (top 3)
   - First 3 concrete steps to start

   Idea: [input]"
3. **Use Model (Pass 2)** — "Now take this developed concept and generate 5 creative variations or pivots that the original person probably hasn't considered. Make them surprising but practical: [Pass 1 output]"
4. **Create Note** — saves both the developed concept and variations
5. **Show Content**
