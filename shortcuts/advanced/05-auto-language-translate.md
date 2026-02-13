# Auto-Detect Language & Translate

**Purpose**: Automatically detects the language of selected text, then translates intelligently
**Complexity**: Medium (2 AI calls + conditional)

## Actions Flow

1. **Enable Share Sheet Input** — Tap ⓘ (info icon) at the bottom → toggle 'Show in Share Sheet' ON → select input types → Done. This creates the **Shortcut Input** variable automatically.
2. **Use Model** (On-Device) — "What language is this text written in? Reply with only the language name in English, nothing else: [input]"
3. **If** result contains "Telugu"
   - **Use Model** — "Translate this Telugu text to English: [input]"
4. **If** result contains "Hindi"
   - **Use Model** — "Translate this Hindi text to English: [input]"
5. **If** result contains "English"
   - **Choose from Menu** — Telugu / Hindi / Spanish / French
   - **Use Model** — "Translate this English text to [chosen language]: [input]"
6. **Otherwise**
   - **Use Model** — "Translate this text to English: [input]"
7. **Copy to Clipboard** + **Show Content**
