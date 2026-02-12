# AI Morning Autopilot

**Purpose**: Runs at 7:00 AM automatically — gathers weather, calendar, emails, tasks → AI delivers a spoken morning briefing
**Trigger**: Time-based automation (7:00 AM daily)

## Setup as Automation
1. Shortcuts → **Automation** → **+**
2. **Time of Day** → 7:00 AM → Daily → **Run Immediately**

## Actions Flow

### Step 1: Gather Context
- **Get Current Weather** — temperature, conditions, forecast
- **Get Upcoming Calendar Events** — today's meetings (use "Calendar Events" where start date is today)
- **Count** → count of **Unread Emails** (Mail)
- **Get Reminders** → filter: due today, incomplete

### Step 2: AI Briefing
- **Use Model** (On-Device for speed) — Prompt:
  "You are my personal morning assistant. Here's my context for today:

  Weather: [weather]
  Today's meetings: [events]
  Unread emails: [email count]
  Tasks due today: [reminders]

  Give me a 30-second briefing:
  1. What should I focus on today?
  2. Any scheduling conflicts?
  3. Outfit suggestion based on weather
  4. One motivational thought to start the day

  Keep it concise and energetic."

### Step 3: Deliver
- **Speak Text** — reads the briefing aloud (great with AirPods or alarm routine)
- Optional: **Show Notification** with a summary

## Tips
- Pair with your alarm — set automation 5 min after your usual wake time
- Works even if phone is locked (automation runs automatically)
- On weekends, create a separate "Weekend Briefing" with relaxed tone
