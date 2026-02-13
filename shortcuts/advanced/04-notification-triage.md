# Smart Notification Triage

**Purpose**: AI classifies incoming messages as URGENT / REPLY_NEEDED / INFORMATIONAL and takes action
**Complexity**: High (conditional branching)

## Actions Flow

1. **Enable Share Sheet Input** — Tap ⓘ (info icon) at the bottom → toggle 'Show in Share Sheet' ON → select input types → Done. This creates the **Shortcut Input** variable automatically.
2. **Use Model** (On-Device, fast) — "Classify this message as exactly one of: URGENT, REPLY_NEEDED, or INFORMATIONAL. Return only the single word classification."
   - Output format: **Text**
3. **If** result contains "URGENT"
   - **Show Alert** with critical sound
   - **Set Volume** to maximum briefly
4. **Otherwise If** result contains "REPLY_NEEDED"
   - **Use Model** — "Draft a brief, helpful reply to this message: [original input]"
   - **Copy to Clipboard**
   - **Show Notification** — "Draft reply copied! Paste to respond."
5. **Otherwise** (INFORMATIONAL)
   - Do nothing, or optionally log to a Note

## Tips
- Set this as a Personal Automation triggered by specific app notifications
- Use Boolean output format for even faster classification
- The On-Device model is fast enough for real-time triage
