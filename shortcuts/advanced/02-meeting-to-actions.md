# Meeting Notes → Action Items → Reminders

**Purpose**: Speak meeting notes → AI extracts action items with deadlines → creates Reminders automatically
**Complexity**: High (6 actions with Repeat loop)

## Actions Flow

1. **Dictate Text** — record meeting notes by speaking
2. **Use Model** — "Transcribe and extract action items with deadlines. Format each as: TASK: [description] | DUE: [date] | ASSIGNEE: [person]"
3. **Split Text** — Split by newline to get individual items
4. **Repeat with Each Item**
   - **Use Model** — "Extract just the task description from: [Repeat Item]"
   - **Add New Reminder** — title: extracted task, due date: extracted date, list: "Meeting Actions"
5. **Show Notification** — "Created [count] action items from meeting"

## Tips
- Create a Reminders list called "Meeting Actions" first
- For better results, speak clearly: "Action item: John will submit the report by Friday March 21st"
- The AI is smart enough to handle natural speech — it extracts structure from chaos
