# AI Screenshot Analyzer

**Purpose**: Share any screenshot → AI extracts text, explains errors, or summarizes conversations
**Trigger**: Share Sheet (Images)

## Actions Flow

1. **Receive Input** — Image from Share Sheet. Tap ⓘ → toggle 'Show in Share Sheet' ON
2. **Use Model** — Prompt:
   "Analyze this screenshot. Do ALL of the following that apply:

   1. **Text Extraction**: If there's text, transcribe ALL of it accurately
   2. **Error Diagnosis**: If it shows an error message, explain what it means and suggest 3 ways to fix it
   3. **Conversation Summary**: If it's a chat/message thread, summarize the key points and any action items
   4. **UI Description**: If it's an app interface, describe what's shown and any notable settings
   5. **Code Analysis**: If it contains code, identify the language and explain what it does

   Be thorough but concise."
3. **Copy to Clipboard**
4. **Show Content**

## Use Cases
- Screenshot an error message → instant fix suggestions
- Screenshot a long WhatsApp thread → quick summary
- Screenshot code from a tutorial → explanation
- Screenshot a settings page → remember what was configured
- Screenshot a receipt or ticket → text extraction
