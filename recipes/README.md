# Context-Aware AI Recipes

> Automations that use your phone's context (time, location, health data, notifications) to deliver proactive AI assistance.

---

## How Context-Aware AI Works

Your iPhone knows:
- **Where you are** (GPS)
- **What time it is**
- **Your schedule** (Calendar)
- **Your health data** (HealthKit)
- **Your Focus mode** (Work, Sleep, Driving)
- **NFC tags** you tap
- **Weather** at your location

By combining these signals with AI, your phone becomes a proactive assistant that anticipates your needs.

---

## Recipe Categories

### Morning & Evening Routines
- [Morning Autopilot](../shortcuts/autopilot/01-morning-autopilot.md) — 7 AM spoken briefing
- [Daily Reflection](../shortcuts/professional/04-daily-reflection.md) — 10 PM journal

### Health & Fitness
- [Fitness AI Coach](../shortcuts/autopilot/05-fitness-coach.md) — Health data + weather → workout plan

### Productivity
- [Meeting Notes → Actions](../shortcuts/advanced/02-meeting-to-actions.md) — Speech → Reminders
- [Smart Notification Triage](../shortcuts/advanced/04-notification-triage.md) — Auto-classify messages
- [Smart Expense Tracker](../shortcuts/advanced/07-smart-expense-tracker.md) — Receipt → spreadsheet

### Social & Communication
- [Smart Email Reply](../shortcuts/advanced/01-smart-email-reply.md) — Analyze → choose strategy → write
- [Smart Bill Splitter](../shortcuts/autopilot/06-smart-bill-splitter.md) — Photo → WhatsApp-ready split
- [Email Tone Adjuster](../shortcuts/professional/06-email-tone-adjuster.md) — Rewrite in any tone

### Learning & Growth
- [Feynman Simplifier](../shortcuts/professional/05-feynman-simplifier.md) — Learn any concept
- [Think It Through](../shortcuts/professional/01-think-it-through.md) — Decision framework
- [Idea Expander](../shortcuts/professional/03-idea-expander.md) — Raw idea → developed concept

### Travel & Navigation
- [Travel Companion](../shortcuts/autopilot/04-travel-companion.md) — Instant travel guide

### Visual AI
- [Screenshot Analyzer](../shortcuts/autopilot/02-screenshot-analyzer.md) — Extract, explain, summarize
- [Photo → Notes](../shortcuts/advanced/03-photo-to-notes.md) — Image description
- [Grocery from Recipe](../shortcuts/autopilot/03-grocery-from-recipe.md) — Recipe photo → shopping list

---

## Building Your Own Context-Aware Recipes

### Template
1. **Trigger**: What starts this? (Time / Location / NFC / Focus / Manual)
2. **Gather Context**: What data does the phone already have? (Weather, Calendar, Health, Location)
3. **AI Processing**: What should AI do with this context?
4. **Output**: How should the result be delivered? (Speak, Notification, Note, Clipboard, Reminder)

### Context Variables Available in Shortcuts
| Variable | How to Get It |
|----------|---------------|
| Weather | Get Current Weather |
| Calendar | Get Upcoming Calendar Events |
| Reminders | Get Reminders (filter: today, incomplete) |
| Health | Get Health Sample (steps, calories, etc.) |
| Location | Get Current Location |
| Time | Get Current Date |
| Battery | Get Battery Level |
| Wi-Fi Network | Get Network Details |
| Clipboard | Get Clipboard |

### Combine Multiple Contexts for Smarter AI
The more context you feed the AI, the better the response. Example:
- Weather + Calendar + Health = "It's rainy, you have no meetings, and you haven't exercised — perfect day for indoor yoga!"
