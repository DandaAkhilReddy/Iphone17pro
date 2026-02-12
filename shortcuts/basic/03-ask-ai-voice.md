# Ask AI -- Voice Assistant Shortcut

**Purpose**: Speak a question -> AI answers -> reads the response aloud
**Time to build**: 3 minutes
**Triggers**: Siri ("Hey Siri, Ask AI"), Action Button, Back Tap, Lock Screen Widget

---

## Prerequisites

- iPhone running iOS 18.1 or later
- Apple Intelligence enabled (Settings -> Apple Intelligence & Siri -> Apple Intelligence -> On)
- Shortcuts app installed (comes pre-installed)
- Microphone access enabled for Shortcuts (Settings -> Privacy & Security -> Microphone -> Shortcuts)

---

## Steps to Build

### Step 1: Create a New Shortcut

1. Open the **Shortcuts** app on your iPhone
2. Tap the **+** button in the top-right corner
3. Tap the name field at the top and type **"Ask AI"**
4. Optionally, tap the icon to choose a custom appearance (suggestion: microphone icon, purple color)

> [SCREENSHOT PLACEHOLDER: New shortcut creation screen with "Ask AI" typed as the name, showing a microphone icon in purple as the shortcut appearance.]

---

### Step 2: Add Action 1 -- Dictate Text

1. Tap **"Add Action"**
2. In the search bar, type **"Dictate"**
3. Select **"Dictate Text"** from the results
4. Once added, tap on the action to configure it:
   - **Stop Listening**: Tap this field and select **"After Pause"** (the microphone will automatically stop when you pause speaking -- this is the most natural option)
   - Alternative: Select **"After Short Pause"** for quicker cutoff, or **"On Tap"** if you prefer to manually stop recording

> [SCREENSHOT PLACEHOLDER: The "Dictate Text" action added to the shortcut, with the "Stop Listening" option expanded showing "After Pause" selected.]

**What this does**: When the shortcut runs, it immediately opens the microphone and converts your spoken words into text. You just speak your question naturally.

---

### Step 3: Add Action 2 -- Use Model (Apple Intelligence)

1. Tap **"+"** to add another action
2. Search for **"Use Model"**
3. Select the **"Use Model"** action
4. Configure:
   - **Model**: Choose based on your needs:
     - **On-Device**: Fastest response (1-3 seconds), works offline, completely private. Best for simple questions.
     - **Private Cloud Compute**: More capable, handles complex reasoning and longer answers. Requires internet. Data is processed securely on Apple servers and never stored.
   - **Prompt**: Tap the prompt field and type:
     ```
     Answer this question concisely and helpfully:
     ```
   - After the prompt text, tap to place your cursor, then select **"Dictated Text"** from the variable suggestions above the keyboard (this links to the output of Action 1)

> [SCREENSHOT PLACEHOLDER: The "Use Model" action configured with the prompt text and the blue "Dictated Text" variable pill at the end. Model selector showing "On-Device" or "Private Cloud Compute" options.]

**What this does**: Takes your spoken question (now converted to text) and sends it to Apple Intelligence for processing. The AI generates a helpful answer.

---

### Step 4: Add Action 3 -- Speak Text

1. Tap **"+"** to add another action
2. Search for **"Speak"**
3. Select **"Speak Text"** from the results
4. In the content field, select the output variable from the **Use Model** action (appears as a blue pill)
5. Tap the **disclosure arrow** (>) on the Speak Text action to reveal additional settings:
   - **Rate**: Set to **0.5** (this is slightly slower than default, making the spoken response clearer and easier to understand)
   - **Pitch**: Leave at default (1.0) or adjust to your preference
   - **Language**: Select **English** (or your preferred language)
   - **Voice**: The system default voice works well; you can change it if you prefer a specific Siri voice

> [SCREENSHOT PLACEHOLDER: The "Speak Text" action with the Use Model output variable. The expanded settings showing Rate at 0.5, Pitch at 1.0, and Language set to English.]

**What this does**: Reads the AI's answer out loud using the device's text-to-speech engine. You hear the answer without needing to look at your phone.

---

### Step 5: Save the Shortcut

1. Tap **Done** in the top-right corner to save the shortcut

> [SCREENSHOT PLACEHOLDER: The complete shortcut showing all three actions stacked vertically: Dictate Text -> Use Model -> Speak Text.]

---

## Complete Action Summary

Your finished shortcut should look like this from top to bottom:

```
1. Dictate Text
   Stop Listening: After Pause
2. Use Model
   Model: On-Device (or Private Cloud Compute)
   Prompt: "Answer this question concisely and helpfully: [Dictated Text]"
3. Speak Text [Use Model Result]
   Rate: 0.5
   Language: English
```

---

## Make It Accessible Everywhere

The real power of this shortcut is how you trigger it. Set it up so you can ask AI a question without ever opening an app.

### Option A: Action Button (iPhone 15 Pro / 16 series)

The Action Button is the physical button on the left side of iPhone 15 Pro, 15 Pro Max, and all iPhone 16 models.

1. Open **Settings**
2. Tap **Action Button** (or search for it)
3. Swipe through the options until you see **Shortcut**
4. Tap **"Choose a Shortcut"**
5. Select **"Ask AI"** from your shortcuts list
6. Exit Settings

> [SCREENSHOT PLACEHOLDER: The Action Button settings screen showing the Shortcut option selected, with "Ask AI" chosen as the shortcut.]

**How to use**: Press and hold the Action Button -> microphone activates -> speak your question -> release -> hear the AI answer. One physical button press for instant AI.

### Option B: Siri Voice Command

This requires zero setup. Siri automatically recognizes your shortcut names.

1. Say: **"Hey Siri, Ask AI"** (or just **"Ask AI"** if you have attention-based Siri activation)
2. The shortcut launches, the microphone opens
3. Speak your question
4. Hear the answer

> [SCREENSHOT PLACEHOLDER: The Siri interface showing the "Ask AI" shortcut being triggered by voice command, with the Dictate Text microphone active.]

**Tip**: You can also type to Siri (Settings -> Apple Intelligence & Siri -> Type to Siri) and use this shortcut via text input.

### Option C: Back Tap

Turn the back of your iPhone into a button.

1. Open **Settings**
2. Go to **Accessibility** -> **Touch** -> **Back Tap**
3. Choose either **Double Tap** or **Triple Tap** (triple tap is recommended to avoid accidental triggers)
4. Scroll down to the **Shortcuts** section
5. Select **"Ask AI"**

> [SCREENSHOT PLACEHOLDER: The Back Tap settings screen showing Triple Tap configured to run the "Ask AI" shortcut.]

**How to use**: Tap the back of your iPhone three times (quick taps) -> microphone opens -> speak -> hear the answer.

### Option D: Lock Screen Widget

Access AI directly from your Lock Screen without unlocking your phone.

1. **Long-press** on your Lock Screen
2. Tap **Customize**
3. Select the **Lock Screen** view
4. Tap the widget area (below the time, or in the bottom widget row)
5. Search for **Shortcuts**
6. Add a Shortcuts widget
7. Tap the widget to configure it -> select **"Ask AI"**
8. Tap **Done** twice to save

> [SCREENSHOT PLACEHOLDER: The Lock Screen customization view showing a Shortcuts widget being added, with "Ask AI" selected as the shortcut to display.]

**How to use**: From your Lock Screen, tap the Ask AI widget -> authenticate if needed -> microphone opens -> speak -> hear the answer.

### Option E: Home Screen Icon

Add a dedicated icon to your Home Screen.

1. Open **Shortcuts** app
2. Find the **"Ask AI"** shortcut
3. Long-press on it -> tap **Share**
4. Select **"Add to Home Screen"**
5. Customize the icon name and appearance if desired
6. Tap **Add**

> [SCREENSHOT PLACEHOLDER: The Home Screen showing the "Ask AI" shortcut icon alongside other app icons.]

---

## Testing the Shortcut

### Quick Test

1. Open the Shortcuts app
2. Tap the **"Ask AI"** shortcut card to run it
3. The microphone activates -- speak a question, such as: "What is the capital of France?"
4. Wait for the AI to process (2-5 seconds)
5. Listen as the answer is spoken aloud: "The capital of France is Paris."

### Real-World Test Scenarios

| Scenario            | Example question                                    | Expected behavior                                     |
|---------------------|-----------------------------------------------------|-------------------------------------------------------|
| Quick fact          | "What year was the iPhone released?"                | "The iPhone was first released in 2007."              |
| Math                | "What is 15% of 230?"                               | "15% of 230 is 34.5."                                |
| Cooking help        | "How many cups in a liter?"                         | "There are approximately 4.23 cups in a liter."      |
| Definition          | "What does 'ephemeral' mean?"                       | Provides a concise definition                         |
| Recommendation      | "Should I bring an umbrella if it's 60% chance rain?" | Provides practical advice                           |

---

## Customization Ideas

### Add a Visual Response Too

If you also want to SEE the answer (not just hear it), add a **"Show Result"** action after Speak Text:

1. Tap **"+"** after the Speak Text action
2. Search for **"Show Result"**
3. Pass the Use Model output
4. Now the shortcut speaks AND displays the answer

### Change the AI's Personality

Modify the prompt in the Use Model action:

| Personality      | Prompt                                                                    |
|------------------|---------------------------------------------------------------------------|
| Concise expert   | "Answer this question in one sentence:"                                   |
| Detailed teacher | "Explain this thoroughly as if teaching a student:"                       |
| Friendly buddy   | "Answer this casually like a knowledgeable friend:"                       |
| Trivia host      | "Answer this with an interesting related fun fact:"                       |

### Add Follow-Up Capability

To ask multiple questions in a row:

1. Wrap Actions 1-3 inside a **"Repeat"** action
2. Set repeat count to 3 (or whatever number you want)
3. Each iteration: dictate -> AI answers -> speaks -> loops back for next question

---

## Troubleshooting

| Problem                              | Solution                                                                   |
|--------------------------------------|----------------------------------------------------------------------------|
| Microphone doesn't activate          | Check Settings -> Privacy & Security -> Microphone -> ensure Shortcuts is ON |
| Dictation is inaccurate              | Speak clearly and at a moderate pace; reduce background noise              |
| AI answer is too long/verbose        | Change prompt to: "Answer in one sentence:"                               |
| Speak Text voice sounds robotic      | Go to Settings -> Accessibility -> Spoken Content -> Voices and download a premium voice |
| Action Button not working            | Ensure you are pressing and HOLDING (not just tapping). Check Settings -> Action Button. |
| Back Tap too sensitive               | Switch from Double Tap to Triple Tap to avoid accidental triggers          |
| Shortcut runs slowly                 | Switch model from Private Cloud Compute to On-Device for faster responses  |

---

## Tips

- **Hands-free with AirPods**: This shortcut is perfect with AirPods. Say "Hey Siri, Ask AI" -> speak your question -> hear the answer in your ears. Completely hands-free, no phone interaction needed.
- **Driving mode**: Works great with CarPlay or just Siri while driving. Keep your eyes on the road and ask AI anything.
- **Cooking companion**: Set up Back Tap, then tap your phone with your elbow while your hands are dirty. Ask about ingredient substitutions, cooking times, or unit conversions.
- **Exercise buddy**: While running with AirPods, use Siri trigger to ask AI questions without stopping or touching your phone.
- **The Dictate Text action supports multiple languages automatically** -- it detects what language you are speaking and transcribes accordingly.
- **Battery impact**: Minimal. On-Device processing uses the Neural Engine, which is highly power-efficient.
