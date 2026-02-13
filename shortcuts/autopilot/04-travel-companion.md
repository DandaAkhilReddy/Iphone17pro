# AI Travel Companion

**Purpose**: Enter a destination → instant travel guide with must-see places, food, cultural tips, and emergency info
**Trigger**: Siri ("Hey Siri, Travel Companion") or Home Screen widget

## Actions Flow

1. **Ask for Input** — "Where are you going?"
2. **Ask for Input** (optional) — "How many days?" (default: 3)
3. **Use Model** (Private Cloud Compute) — Prompt:
   "Create a practical travel guide for [destination] for a [days]-day trip. I'm traveling from India.

   ## Top 5 Must-See Places
   [Name, why it's special, best time to visit, entry fee if applicable]

   ## Food Recommendations
   - 3 must-try local dishes
   - 1 vegetarian-friendly restaurant
   - 1 budget option
   - 1 special experience restaurant

   ## Cultural Do's and Don'ts
   - 3 things TO do (that tourists often miss)
   - 3 things NOT to do (that could offend or cause problems)

   ## Useful Phrases
   [10 essential phrases in the local language with pronunciation]

   ## Practical Info
   - Emergency number
   - Embassy/Consulate contact
   - Tipping customs
   - Local SIM/connectivity tips
   - Currency and typical costs (converted to INR)

   ## Packing Essentials
   [5 items specific to this destination that travelers often forget]"

4. **Create Note** — Title: "Travel: [destination]", Folder: "Travel"
5. **Show Content**
