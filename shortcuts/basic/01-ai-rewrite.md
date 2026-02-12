# AI Rewrite -- Share Sheet Shortcut

**Purpose**: Select text in ANY app -> Share -> AI rewrites it professionally
**Time to build**: 3 minutes
**Trigger**: Share Sheet (appears when you select text and tap Share)

---

## Prerequisites

- iPhone running iOS 18.1 or later
- Apple Intelligence enabled (Settings -> Apple Intelligence & Siri -> Apple Intelligence -> On)
- Shortcuts app installed (comes pre-installed)

---

## Steps to Build

### Step 1: Create a New Shortcut

1. Open the **Shortcuts** app on your iPhone
2. Tap the **+** button in the top-right corner to create a new shortcut
3. Tap the default name at the top of the screen (it will say something like "New Shortcut")
4. Type **"AI Rewrite"** as the shortcut name
5. Optionally, tap the icon to the left of the name to choose a custom icon and color (suggestion: pencil icon, blue color)

> [SCREENSHOT PLACEHOLDER: New shortcut screen with the name field highlighted at the top, showing "AI Rewrite" typed in. The + button and name field should be clearly visible.]

---

### Step 2: Add Action 1 -- Receive Input from Share Sheet

1. Tap the **"Add Action"** button (large blue button in the center)
2. In the search bar at the top, type **"Receive"**
3. From the results, select **"Receive [input] from [Share Sheet]"**
4. Once added, tap the blue **"input"** word in the action
5. A menu appears -- ensure **Text** is checked (you can uncheck Images, URLs, etc. if you only want text)
6. Tap **Done**

> [SCREENSHOT PLACEHOLDER: The search results showing "Receive input from Share Sheet" action. Below it, a second screenshot showing the input type selector with "Text" checked.]

**What this does**: This action tells your shortcut to accept text that you share from any app. When you select text and tap Share, this shortcut will appear as an option.

---

### Step 3: Add Action 2 -- Use Model (Apple Intelligence)

1. Tap the **"+"** button below the first action (or tap "Add Action" at the bottom)
2. Search for **"Use Model"**
3. Select the **"Use Model"** action -- this is the Apple Intelligence on-device AI action
4. Configure the action:
   - **Model**: Tap the model selector and choose **On-Device** (fastest, fully private, no data leaves your phone)
   - **Prompt**: Tap the prompt field and type:
     ```
     Rewrite this text to be clearer and more professional. Keep the same meaning but improve clarity, grammar, and tone:
     ```
   - After the colon and space, tap the prompt field and then tap **"Shortcut Input"** from the variable suggestions above the keyboard (this inserts the text you shared)

> [SCREENSHOT PLACEHOLDER: The "Use Model" action configured with the prompt text visible. The variable "Shortcut Input" should be shown as a blue pill/token at the end of the prompt. The model selector should show "On-Device".]

**What this does**: Apple Intelligence processes your text entirely on your device. No internet needed, no data sent to any server. The AI rewrites the text according to your prompt instructions.

---

### Step 4: Add Action 3 -- Show Result

1. Tap **"+"** below the Use Model action
2. Search for **"Show Result"**
3. Select **"Show Result"**
4. In the result field, tap and select the **output variable** from the Use Model action (it will appear as a blue pill labeled "Use Model" or "Result")

> [SCREENSHOT PLACEHOLDER: The "Show Result" action with the Use Model output variable inserted as a blue pill/token in the result field.]

**What this does**: After the AI processes your text, this action displays the rewritten version in a popup on your screen.

---

### Step 5: Enable Share Sheet Access

This is the critical step that makes the shortcut appear when you select text and tap Share.

1. Tap the **information button** (the small **i** icon inside a circle) at the bottom of the shortcut editor
2. A settings panel slides up
3. Toggle ON **"Show in Share Sheet"**
4. Tap **"Share Sheet Types"** (appears after you enable the toggle)
5. Ensure **Text** is selected (check the box next to Text)
6. Tap **Done** to close the settings panel

> [SCREENSHOT PLACEHOLDER: The shortcut info panel showing "Show in Share Sheet" toggled ON, and below it the "Share Sheet Types" section with "Text" checked.]

---

### Step 6: Save and Test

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

---

## Complete Action Summary

Your finished shortcut should look like this from top to bottom:

```
1. Receive [Text] from [Share Sheet]
2. Use Model
   Model: On-Device
   Prompt: "Rewrite this text to be clearer and more professional.
            Keep the same meaning but improve clarity, grammar,
            and tone: [Shortcut Input]"
3. Show Result [Use Model Result]
```

> [SCREENSHOT PLACEHOLDER: The complete shortcut showing all three actions stacked vertically in the shortcut editor.]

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

### Add Copy to Clipboard
Insert an additional action between Use Model and Show Result:
1. Search for **"Copy to Clipboard"**
2. Pass the Use Model output
3. Now the rewritten text is automatically copied -- just paste it anywhere

### Add a Tone Selector
For maximum flexibility:
1. Add a **"Choose from Menu"** action before Use Model
2. Add options: Professional, Casual, Funny, Concise
3. In each menu branch, set a different prompt in Use Model

---

## Troubleshooting

| Problem                              | Solution                                                                 |
|--------------------------------------|--------------------------------------------------------------------------|
| Shortcut doesn't appear in Share Sheet | Go to shortcut info (i button) and verify "Show in Share Sheet" is ON    |
| "Use Model" action not found          | Update to iOS 18.1+. Apple Intelligence must be enabled in Settings.     |
| AI output is empty or generic         | Try switching from On-Device to Private Cloud Compute for better results |
| Slow processing                       | On-Device model is fastest. If using cloud, check your internet connection|
| Shortcut receives wrong input type    | Tap "input" in the Receive action and ensure only "Text" is checked      |

---

## Tips

- This works in virtually every app on your iPhone: Mail, Messages, Safari, Notes, Twitter/X, WhatsApp, Slack, Discord, Reddit, and more -- any app that supports text selection and the Share Sheet
- On-Device processing means this works in airplane mode with zero latency concerns
- You can chain this with other shortcuts -- for example, rewrite text AND then create a new email with the rewritten version
- The shortcut respects your text language -- it works with English, Spanish, French, and other languages the Apple Intelligence model supports
