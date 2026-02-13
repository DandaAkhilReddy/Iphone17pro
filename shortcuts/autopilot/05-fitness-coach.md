# Fitness AI Coach

**Purpose**: Reads your health data + weather → suggests personalized workout, hydration, and motivation
**Trigger**: Time-based (5:00 PM daily) or manual

## Actions Flow

1. **Get Health Sample** — Type: Step Count, time period: today
2. **Get Health Sample** — Type: Active Energy, time period: today
3. **Get Current Weather**
4. **Get Current Date** — day of week
5. **Use Model** — Prompt:
   "You're my fitness coach. Here's today's data:

   - Steps so far: [steps]
   - Calories burned: [active energy]
   - Weather: [weather conditions], [temperature]
   - Day: [day of week]

   Based on this, provide:

   ## Evening Workout (15 minutes)
   [Specific exercises with sets/reps. Indoor if weather is bad. Adjust intensity based on how active I've already been today.]

   ## Hydration Check
   [How many glasses of water I should have had by now and a reminder]

   ## Motivation
   [One personalized motivational message based on my actual activity level — encouraging if low, celebratory if high]

   ## Tomorrow's Goal
   [One specific, achievable fitness goal for tomorrow]

   Keep it practical and encouraging. I'm in India, so consider the local climate."

6. **Show Content**
7. Optional: **Show Notification** — summary of workout plan

## Setup
- Ensure Health app has step and workout data (enable in Settings → Privacy → Health)
- Set as 5 PM automation for post-work workout reminder
