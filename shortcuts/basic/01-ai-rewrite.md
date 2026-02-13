# AI Rewrite -- Share Sheet Shortcut

**Purpose**: Select text in ANY app -> Share -> AI rewrites it professionally
**Time to build**: 3 minutes
**Trigger**: Share Sheet (appears when you select text and tap Share)

---

## Prerequisites

- iPhone running iOS 26 or later
- Apple Intelligence enabled (Settings -> Apple Intelligence & Siri -> Apple Intelligence -> On)
- Shortcuts app installed (comes pre-installed)

---

## Method A: Using Writing Tools (EASIEST)

This uses Apple's dedicated **Rewrite Text** action -- a single-purpose action that's simpler than Use Model.

### Step 1: Create a New Shortcut

1. Open the **Shortcuts** app on your iPhone
2. Tap the **+** button in the top-right corner to create a new shortcut
3. Tap the default name at the top of the screen (it will say something like "New Shortcut")
4. Type **"AI Rewrite"** as the shortcut name
5. Optionally, tap the icon to the left of the name to choose a custom icon and color (suggestion: pencil icon, blue color)

> [SCREENSHOT PLACEHOLDER: New shortcut screen with the name field highlighted at the top, showing "AI Rewrite" typed in.]

---

### Step 2: Enable Share Sheet Access

This step makes the shortcut appear when you select text and tap Share.

1. Tap the **ⓘ** (info icon) at the bottom of the shortcut editor
2. A settings panel slides up
3. Toggle **"Show in Share Sheet"** ON
4. Tap **"Share Sheet Types"** (appears after you enable the toggle)
5. Ensure **Text** is selected (check the box next to Text)
6. Tap **Done** to close the settings panel

> [SCREENSHOT PLACEHOLDER: The shortcut info panel showing "Show in Share Sheet" toggled ON, and below it the "Share Sheet Types" section with "Text" checked.]

**What this does**: When "Show in Share Sheet" is enabled, a **Shortcut Input** variable is automatically created. This variable holds whatever text you share into the shortcut.

---

### Step 3: Add Action 1 -- Rewrite Text

1. Tap **"Add Action"** (large blue button in the center)
2. In the search bar at the top, type **"Rewrite Text"**
3. From the results, select **"Rewrite Text"**
4. Once added, it automatically uses the **Shortcut Input** variable
5. Optionally, choose a tone: **Professional**, **Friendly**, or **Concise**

> [SCREENSHOT PLACEHOLDER: The "Rewrite Text" action added to the shortcut, with the Shortcut Input variable and tone selector visible.]

**What this does**: This is a dedicated Writing Tools action. It rewrites the shared text using Apple Intelligence -- no prompt engineering needed. Just pick a tone and go.

---

### Step 4: Add Action 2 -- Show Content

1. Tap the **"+"** button below the Rewrite Text action
2. Search for **"Show Content"**
3. Select **"Show Content"**
4. In the content field, tap and select the output variable from the Rewrite Text action (the rewritten text)

> [SCREENSHOT PLACEHOLDER: The "Show Content" action with the Rewrite Text output variable inserted.]

**What this does**: Displays the rewritten text in a popup on your screen.

---

### Step 5: Save and Test

1. Tap **Done** in the top-right corner to save the shortcut

**To test:**

1. Open the **Notes** app (or Safari, Mail, Messages -- any app)
2. Type or find some text. For example: "hey can u send me the report asap plz its urgent thx"
3. **Select the text** by long-pressing on it, then drag the selection handles to highlight all the text you want rewritten
4. Tap **Share** from the context menu (or the Share icon)
5. Scroll down in the Share Sheet -- you should see **"AI Rewrite"** listed under your shortcuts
6. Tap it
7. Wait 2-5 seconds -- Apple Intelligence processes the text
8. A popup appears with the rewritten version

> [SCREENSHOT PLACEHOLDER: Side-by-side comparison. Left: text selected in Notes with the Share menu visible showing "AI Rewrite". Right: the result popup showing the professionally rewritten text.]

**Expected result**: The messy text becomes something like: "Hi, could you please send me the report as soon as possible? It's urgent. Thank you."

### Complete Action Summary (Method A)

```
  (Share Sheet enabled via ⓘ → "Show in Share Sheet" ON)
1. Rewrite Text [Shortcut Input]
   Tone: Professional (or Friendly / Concise)
2. Show Content [Rewritten Text]
```

---

## Method B: Using Use Model (MORE FLEXIBLE)

This method gives you full control over the AI prompt -- useful when you want custom rewrite instructions beyond the preset tones.

### Step 1: Create a New Shortcut

1. Open the **Shortcuts** app on your iPhone
2. Tap the **+** button in the top-right corner
3. Type **"AI Rewrite"** as the shortcut name
4. Tap the icon to choose a custom appearance (suggestion: pencil icon, blue color)

---

### Step 2: Enable Share Sheet Access

1. Tap the **ⓘ** (info icon) at the bottom of the shortcut editor
2. Toggle **"Show in Share Sheet"** ON
3. Tap **"Share Sheet Types"** -> check **Text**
4. Tap **Done**

**Important**: This creates the **Shortcut Input** variable automatically. You will use this variable in the next step.

---

### Step 3: Add Action 1 -- Use Model (Apple Intelligence)

1. Tap **"Add Action"**
2. Search for **"Use Model"**
3. Select the **"Use Model"** action -- you will see 3 choices:
   - **On-Device** -- fastest, fully private, no data leaves your phone
   - **Cloud** (Private Cloud Compute) -- more powerful, encrypted
   - **ChatGPT** -- most powerful, needs ChatGPT app
4. Select **On-Device** (recommended for rewrites)
5. In the prompt field, type:
   ```
   Rewrite this text to be clearer and more professional. Keep the same meaning but improve clarity, grammar, and tone:
   ```
6. After the colon and space, tap the prompt field and then tap **"Shortcut Input"** from the variable suggestions above the keyboard (this inserts the text you shared)

> [SCREENSHOT PLACEHOLDER: The "Use Model" action configured with the prompt text visible. The variable "Shortcut Input" should be shown as a blue pill/token at the end of the prompt. The model selector should show "On-Device".]

**What this does**: Apple Intelligence processes your text entirely on your device. No internet needed, no data sent to any server. The AI rewrites the text according to your prompt instructions.

---

### Step 4: Add Action 2 -- Show Content

1. Tap **"+"** below the Use Model action
2. Search for **"Show Content"**
3. Select **"Show Content"**
4. In the content field, tap and select the **Response** variable from the Use Model action (it appears as a blue pill labeled "Response")

> [SCREENSHOT PLACEHOLDER: The "Show Content" action with the Response variable inserted as a blue pill/token in the content field.]

**What this does**: After the AI processes your text, this action displays the rewritten version in a popup on your screen.

---

### Step 5: Save and Test

1. Tap **Done** in the top-right corner to save the shortcut
2. Test it the same way as Method A (select text in any app -> Share -> "AI Rewrite")

### Complete Action Summary (Method B)

```
  (Share Sheet enabled via ⓘ → "Show in Share Sheet" ON)
1. Use Model
   Model: On-Device
   Prompt: "Rewrite this text to be clearer and more professional.
            Keep the same meaning but improve clarity, grammar,
            and tone: [Shortcut Input]"
2. Show Content [Response]
```

> [SCREENSHOT PLACEHOLDER: The complete shortcut showing both actions stacked vertically in the shortcut editor.]

---

## Customization Ideas

### Change the Tone
Modify the prompt in the Use Model action to get different styles:

| Tone        | Prompt modification                                                        |
|-------------|---------------------------------------------------------------------------|
| Casual      | "Rewrite this to sound casual and friendly"                               |
| Funny       | "Rewrite this to be humorous while keeping the core message"              |
| Formal      | "Rewrite this in a formal business tone suitable for a corporate email"   |
| Concise     | "Rewrite this to be as short as possible while keeping the meaning"       |
| Empathetic  | "Rewrite this to sound warm, understanding, and empathetic"               |

> **Tip**: If you just want a simple tone change (Professional, Friendly, or Concise), use **Method A** with the Rewrite Text action -- it's faster and requires no prompt writing.

### Add Copy to Clipboard
Insert an additional action between Use Model and Show Content:
1. Search for **"Copy to Clipboard"**
2. Pass the **Response** variable (Use Model output)
3. Now the rewritten text is automatically copied -- just paste it anywhere

### Add a Tone Selector
For maximum flexibility:
1. Add a **"Choose from Menu"** action before Use Model
2. Add options: Professional, Casual, Funny, Concise
3. In each menu branch, set a different prompt in Use Model

---

## Other Writing Tools Actions You Can Use

Apple Intelligence includes several dedicated Writing Tools actions that are simpler alternatives to Use Model for specific tasks:

| Action Name (search for this) | What It Does |
|-------------------------------|-------------|
| **Rewrite Text** | Rewrites text in a chosen tone (Professional/Friendly/Concise) |
| **Proofread Text** | Fixes grammar and spelling errors |
| **Make Text Concise** | Shortens text while keeping the meaning |
| **Adjust Tone of Text** | Changes the tone of text |
| **Summarize Text** | Creates a summary |
| **Make List from Text** | Converts text into a list |
| **Make Table from Text** | Converts text into a table |

These are single-purpose actions -- much easier than writing custom prompts with Use Model.

---

## Troubleshooting

| Problem                              | Solution                                                                 |
|--------------------------------------|--------------------------------------------------------------------------|
| Shortcut doesn't appear in Share Sheet | Tap ⓘ at the bottom of the shortcut editor and verify "Show in Share Sheet" is ON |
| "Use Model" action not found          | Update to iOS 26. Apple Intelligence must be enabled in Settings.        |
| "Rewrite Text" action not found       | Update to iOS 26. This is a Writing Tools action added in iOS 26.        |
| AI output is empty or generic         | Try switching from On-Device to Cloud (Private Cloud Compute) for better results |
| Slow processing                       | On-Device model is fastest. If using Cloud, check your internet connection |
| "Shortcut Input" variable not showing | Make sure you enabled "Show in Share Sheet" via ⓘ first -- this creates the variable |

---

## Tips

- **Method A vs Method B**: Use Method A (Rewrite Text) for quick, simple tone changes. Use Method B (Use Model) when you need custom rewrite instructions (e.g., "rewrite for a 5-year-old audience" or "rewrite in Shakespearean English")
- This works in virtually every app on your iPhone: Mail, Messages, Safari, Notes, Twitter/X, WhatsApp, Slack, Discord, Reddit, and more -- any app that supports text selection and the Share Sheet
- On-Device processing means this works in airplane mode with zero latency concerns
- You can chain this with other shortcuts -- for example, rewrite text AND then create a new email with the rewritten version
- The shortcut respects your text language -- it works with English, Spanish, French, and other languages the Apple Intelligence model supports
