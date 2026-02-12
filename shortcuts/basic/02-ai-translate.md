# AI Translate -- Share Sheet Shortcut

**Purpose**: Select text in any language -> Share -> get an instant translation
**Time to build**: 3 minutes
**Trigger**: Share Sheet

---

## Prerequisites

- iPhone running iOS 18.1 or later
- Apple Intelligence enabled (Settings -> Apple Intelligence & Siri -> Apple Intelligence -> On)
- Shortcuts app installed (comes pre-installed)

---

## Steps to Build

### Step 1: Create a New Shortcut

1. Open the **Shortcuts** app on your iPhone
2. Tap the **+** button in the top-right corner
3. Tap the name field at the top and type **"AI Translate"**
4. Optionally, tap the icon to choose a custom appearance (suggestion: globe icon, green color)

> [SCREENSHOT PLACEHOLDER: New shortcut creation screen with "AI Translate" typed as the name. A globe icon and green color selected for the shortcut appearance.]

---

### Step 2: Add Action 1 -- Receive Input from Share Sheet

1. Tap **"Add Action"**
2. Search for **"Receive"**
3. Select **"Receive [input] from [Share Sheet]"**
4. Tap the blue **"input"** word in the action
5. Check **Text** (this is the type of content the shortcut will accept)
6. Tap **Done**

> [SCREENSHOT PLACEHOLDER: The "Receive input from Share Sheet" action added to the shortcut, with the input type set to "Text".]

**What this does**: Accepts any text you share from Safari, Messages, Notes, Mail, or any other app.

---

### Step 3: Add Action 2 -- Use Model (Apple Intelligence)

1. Tap **"+"** to add another action
2. Search for **"Use Model"**
3. Select the **"Use Model"** action
4. Configure:
   - **Model**: **On-Device** (works offline, fast, private)
   - **Prompt**: Tap the prompt field and type:
     ```
     Translate the following text to Telugu. Provide only the translation, nothing else:
     ```
   - After the prompt text, tap to place your cursor, then select **"Shortcut Input"** from the variable suggestions above the keyboard

> [SCREENSHOT PLACEHOLDER: The "Use Model" action with the prompt "Translate the following text to Telugu. Provide only the translation, nothing else:" followed by the blue "Shortcut Input" variable pill. Model set to "On-Device".]

**What this does**: The on-device Apple Intelligence model translates your selected text into the specified language. By saying "Provide only the translation, nothing else," you prevent the AI from adding explanations or notes.

---

### Step 4: Add Action 3 -- Copy to Clipboard

1. Tap **"+"** to add another action
2. Search for **"Copy to Clipboard"**
3. Select **"Copy to Clipboard"**
4. In the content field, select the output variable from the **Use Model** action (appears as a blue pill)

> [SCREENSHOT PLACEHOLDER: The "Copy to Clipboard" action with the Use Model result variable inserted.]

**What this does**: Automatically copies the translation to your clipboard so you can immediately paste it into a text field, message, or document without any extra steps.

---

### Step 5: Add Action 4 -- Show Result

1. Tap **"+"** to add another action
2. Search for **"Show Result"**
3. Select **"Show Result"**
4. In the result field, select the output variable from the **Use Model** action

> [SCREENSHOT PLACEHOLDER: The "Show Result" action displaying the Use Model output variable.]

**What this does**: Displays the translation on screen in a popup so you can read it immediately.

---

### Step 6: Enable Share Sheet Access

1. Tap the **information button** (the **i** icon in a circle) at the bottom of the shortcut editor
2. Toggle ON **"Show in Share Sheet"**
3. Tap **"Share Sheet Types"**
4. Check **Text**
5. Tap **Done**

> [SCREENSHOT PLACEHOLDER: The shortcut info panel with "Show in Share Sheet" enabled and "Text" selected under Share Sheet Types.]

---

### Step 7: Save and Test

1. Tap **Done** in the top-right corner to save

**To test:**

1. Open **Safari** and navigate to any webpage with English text (or any language)
2. Long-press on a paragraph to select text
3. Drag the selection handles to highlight the text you want translated
4. Tap **Share** from the context menu
5. Scroll to find **"AI Translate"** and tap it
6. Wait 2-5 seconds for processing
7. The translation appears in a popup, AND it is already copied to your clipboard
8. Open any app and **paste** -- the translation is ready

> [SCREENSHOT PLACEHOLDER: Left side shows selected text in Safari with Share menu. Right side shows the translation result popup in Telugu script.]

---

## Complete Action Summary

Your finished shortcut should look like this from top to bottom:

```
1. Receive [Text] from [Share Sheet]
2. Use Model
   Model: On-Device
   Prompt: "Translate the following text to Telugu. Provide
            only the translation, nothing else: [Shortcut Input]"
3. Copy to Clipboard [Use Model Result]
4. Show Result [Use Model Result]
```

> [SCREENSHOT PLACEHOLDER: The complete shortcut with all four actions visible in the editor, stacked vertically.]

---

## Customization: Single Language vs. Multi-Language

### Option A: Single Language (Simple)

The version above translates to one fixed language (Telugu). To change the language, just edit the prompt:
- "Translate the following text to **Hindi**..."
- "Translate the following text to **Spanish**..."
- "Translate the following text to **Japanese**..."
- "Translate the following text to **French**..."

### Option B: Multi-Language Selector (Advanced, 2 extra minutes)

This version lets you choose the target language each time you run the shortcut.

**Replace Steps 2-3 with the following:**

#### Action 2: Choose from Menu

1. Delete or skip the original Use Model action for now
2. Search for **"Choose from Menu"**
3. Select **"Choose from Menu"**
4. Tap **"Prompt"** and type: **"Translate to:"**
5. Add menu options by tapping each option field:
   - Option 1: **Telugu**
   - Option 2: **Hindi**
   - Option 3: **Spanish**
   - Option 4: **French**
   - Option 5: **Japanese**
   - (Tap **"Add New Option"** for more languages)

> [SCREENSHOT PLACEHOLDER: The "Choose from Menu" action with the prompt "Translate to:" and five language options listed.]

#### Inside Each Menu Branch: Use Model

The Choose from Menu action creates branches -- one for each option. In EACH branch:

1. Add a **"Use Model"** action
2. Set Model to **On-Device**
3. Set the Prompt to include the specific language for that branch:

**Telugu branch:**
```
Translate the following text to Telugu. Provide only the translation, nothing else: [Shortcut Input]
```

**Hindi branch:**
```
Translate the following text to Hindi. Provide only the translation, nothing else: [Shortcut Input]
```

**Spanish branch:**
```
Translate the following text to Spanish. Provide only the translation, nothing else: [Shortcut Input]
```

(Repeat for each language)

> [SCREENSHOT PLACEHOLDER: The expanded menu branches showing a Use Model action inside the "Telugu" branch with the appropriate prompt.]

4. After the **"End Menu"** marker, add **Copy to Clipboard** and **Show Result** as before, using the output from whichever branch ran.

**How it works when you run it**: You share text -> a popup asks "Translate to:" with your language options -> you tap one -> AI translates -> result shown and copied.

---

## Supported Languages

The Apple Intelligence on-device model supports many languages. Here are some commonly requested ones:

| Language    | Prompt phrase                  |
|-------------|-------------------------------|
| Telugu      | "Translate to Telugu"          |
| Hindi       | "Translate to Hindi"           |
| Tamil       | "Translate to Tamil"           |
| Kannada     | "Translate to Kannada"         |
| Malayalam   | "Translate to Malayalam"       |
| Spanish     | "Translate to Spanish"         |
| French      | "Translate to French"          |
| German      | "Translate to German"          |
| Japanese    | "Translate to Japanese"        |
| Korean      | "Translate to Korean"          |
| Chinese     | "Translate to Simplified Chinese" |
| Arabic      | "Translate to Arabic"          |
| Portuguese  | "Translate to Portuguese"      |

---

## Troubleshooting

| Problem                                 | Solution                                                                  |
|-----------------------------------------|---------------------------------------------------------------------------|
| Translation is inaccurate or partial     | Switch from On-Device to **Private Cloud Compute** for better quality     |
| Output includes extra explanation        | Make sure your prompt says "Provide only the translation, nothing else"   |
| Shortcut not showing in Share Sheet      | Check info panel: "Show in Share Sheet" must be ON, "Text" must be checked|
| "Use Model" action is missing            | Requires iOS 18.1+ with Apple Intelligence enabled                        |
| Translation of long text is cut off      | Break text into smaller chunks, or use Private Cloud Compute model        |
| Menu branches not working (multi-lang)   | Ensure each branch has its own complete Use Model action                  |

---

## Tips

- **Works offline**: The On-Device model does not require an internet connection, making this perfect for travel
- **Speed**: On-Device translations typically complete in 2-3 seconds
- **For better translation quality** of long paragraphs, technical content, or rare languages, switch the model from On-Device to **Private Cloud Compute** -- this sends data to Apple's secure cloud servers for more powerful processing
- **Quick paste workflow**: Since Copy to Clipboard is included, you can share text, get the translation, then immediately paste it into a reply -- great for messaging apps
- **Pair with the AI Rewrite shortcut**: Translate first, then run AI Rewrite on the translation to polish the tone
