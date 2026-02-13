# System-Wide On-Device AI for iPhone 17 Pro — Ultimate Guide

> **Turn your iPhone 17 Pro into a fully autonomous AI assistant that works everywhere — every app, every screen, every moment — completely offline and private.**

---

## Table of Contents

| Part | Topic | What You Get |
|------|-------|--------------|
| [Part 1](#part-1-foundation--get-ai-running) | Foundation | AI apps installed, Apple Intelligence enabled |
| [Part 2](#part-2-basic-shortcuts--system-wide-ai-access) | Basic Shortcuts | 4 core AI shortcuts usable in every app |
| [Part 3](#part-3-system-wide-triggers) | System-Wide Triggers | Hardware buttons, taps, voice, widgets |
| [Part 4](#part-4-advanced-techniques) | Advanced Techniques | AI pipelines, conditional logic, context-aware automation |
| [Part 5](#part-5-thinking-frameworks) | Thinking Frameworks | Decision-making, journaling, professional power tools |
| [Part 6](#part-6-ecosystem-power-ups) | Ecosystem Power-Ups | Watch, AirPods, CarPlay, iPad/Mac |
| [Part 7](#part-7-advanced-automation-recipes) | Automation Recipes | 6 ready-to-build AI workflows |

---

# Part 1: Foundation — Get AI Running

> **Goal**: Install on-device AI and enable Apple Intelligence so every subsequent step works.

---

## Step 1: Install On-Device AI Apps

You have three excellent options. Each has different strengths.

### Option A: RunAnywhere (Free)

| Detail | Info |
|--------|------|
| **Price** | Free |
| **Where** | App Store -- search **"RunAnywhere"** |
| **Best for** | Raw model access, experimentation |

**Setup steps:**

1. Open the **App Store** on your iPhone 17 Pro.
2. Search for **"RunAnywhere"** and tap **Get**.
3. Open RunAnywhere after installation.
4. Download your models:
   - **SmolLM2 360M** -- Fast responses, low memory usage, great for quick tasks.
   - **Llama 3.2 3B** -- Much more powerful and capable. The iPhone 17 Pro's A19 Pro chip and 12GB RAM handle this model easily with room to spare.
5. Optional but recommended:
   - **Whisper** -- On-device speech-to-text (dictation without internet).
   - **Piper TTS** -- On-device text-to-speech (AI reads answers aloud, fully offline).

### Option B: Private LLM (Free Tier / Paid $8)

| Detail | Info |
|--------|------|
| **Price** | Free tier available; full version $8 one-time |
| **Where** | App Store -- search **"Private LLM"** |
| **Best for** | Shortcuts integration, x-callback-url chaining, power users |

**Setup steps:**

1. Open the **App Store** and search **"Private LLM"**.
2. Download and open the app.
3. Browse the model library -- **60+ models** available:
   - **Llama 3.2** -- Meta's latest open model, excellent general-purpose reasoning.
   - **Gemma 2** -- Google's compact powerhouse, great at following instructions.
   - **Qwen 2.5** -- Alibaba's model, strong at multilingual tasks.
   - **Mistral** -- European-built, excellent at structured outputs.
   - **Phi-3** -- Microsoft's small-but-mighty model, punches above its weight.
4. Download at least one model (Llama 3.2 3B recommended as your primary).

**Why Private LLM stands out:**

- **x-callback-url support** -- Chain AI with 70+ other apps (Drafts, Obsidian, Bear, Scriptable, etc.).
- **Deep Siri Shortcuts integration** -- More shortcut actions than any other on-device AI app.
- **Community shortcuts** -- Hundreds of pre-built shortcuts shared by users that you can import directly.

### Option C: Locally AI (Free)

| Detail | Info |
|--------|------|
| **Price** | Free |
| **Where** | App Store -- search **"Locally AI"** |
| **Best for** | Easiest Siri voice integration, conversational AI |

**Setup steps:**

1. Open the **App Store** and search **"Locally AI"**.
2. Download and open the app.
3. Download a model:
   - **Llama 3.2** -- Best all-rounder.
   - **Gemma 3** -- Google's newest, improved reasoning.
   - **Qwen 3** -- Excellent multilingual support.
   - **DeepSeek R1** -- Strong at chain-of-thought reasoning and math.
4. **Built-in Siri integration**: Just say **"Hey, Locally AI"** to start a voice conversation with your on-device model. No shortcut setup required.

### Recommendation

> **Install Private LLM** (best Shortcuts integration for power users) **+ use Apple Intelligence** (already built into iPhone 17 Pro via iOS 26). This combination gives you:
> - The deepest automation capabilities (Private LLM).
> - Apple's polished, system-integrated AI for everyday tasks (Apple Intelligence).
> - Complete offline capability when needed.
> - Zero subscription costs.

---

## Step 2: Enable Apple Intelligence

Apple Intelligence is the backbone of system-wide AI on iPhone 17 Pro. It is built directly into iOS 26 and unlocks the most important automation action available.

**Setup steps:**

1. Open **Settings**.
2. Tap **Apple Intelligence & Siri**.
3. Tap **Turn On**.
4. Wait for the on-device model to download and initialize (this may take a few minutes on first setup).
5. Confirm it shows **"Apple Intelligence is On"**.

**What this unlocks:**

The **"Use Model"** action in Shortcuts -- this is the single most powerful AI tool on your phone. It lets any shortcut send text to AI and receive intelligent output.

### Three Model Tiers

| Tier | Speed | Privacy | Capability | Internet Required |
|------|-------|---------|------------|-------------------|
| **On-Device** | Fastest (instant) | 100% private, never leaves phone | Good for summaries, rewrites, quick tasks | No |
| **Private Cloud Compute** | Fast (1-3 sec) | Apple's servers, end-to-end encrypted, no data stored | More capable reasoning, longer context | Yes |
| **ChatGPT (GPT-5)** | Medium (2-5 sec) | OpenAI servers, Apple anonymizes requests | Most powerful, complex analysis | Yes |

**How the tiers work in practice:**

- iOS automatically routes simple tasks to On-Device.
- Complex tasks escalate to Private Cloud Compute.
- You can explicitly choose ChatGPT for maximum capability.
- **No ChatGPT subscription needed** -- Apple provides access as part of iOS 26.

---

# Part 2: Basic Shortcuts — System-Wide AI Access

> **Goal**: Create 4 core shortcuts that give you AI access in every app on your phone through the Share Sheet, Siri, and more.

---

## Step 3: Create Core Shortcuts

### Shortcut 1: "AI Rewrite" (Share Sheet)

**What it does**: Select any text in any app, share it, and AI rewrites it to be clearer and more professional.

**Build steps:**

1. Open the **Shortcuts** app.
2. Tap the **+** button (top right) to create a new shortcut.
3. Name it **"AI Rewrite"**.
4. Tap **"Add Action"** and configure the following actions in order:

| Step | Action | Configuration |
|------|--------|---------------|
| 1 | **ⓘ Share Sheet Setup** | Tap ⓘ (info icon) at the bottom of the shortcut editor → toggle **'Show in Share Sheet'** ON → select input type: **Text** → Done. This creates the **Shortcut Input** variable automatically. |
| 2 | **Use Model** | Tier: **On-Device** |
| 3 | *(Set the prompt)* | `Rewrite this text to be clearer and more professional: [Shortcut Input]` |
| 4 | **Show Content** | Display the AI output |

5. Save the shortcut.

> **Writing Tools alternative**: Instead of a full shortcut, you can select text in any app, tap the Writing Tools menu (sparkle icon), and use the built-in **Rewrite** action for quick rewrites — no shortcut needed.

**How to use it:**

- In **any app** (Messages, Safari, Mail, Notes, etc.):
  1. Select text.
  2. Tap **Share** (or the share icon).
  3. Tap **"AI Rewrite"**.
  4. The rewritten text appears instantly.

---

### Shortcut 2: "AI Translate"

**What it does**: Select text in any language, share it, and get an instant translation -- fully on device.

**Build steps:**

1. Open **Shortcuts** app -- tap **+**.
2. Name it **"AI Translate"**.
3. Add these actions in order:

| Step | Action | Configuration |
|------|--------|---------------|
| 1 | **ⓘ Share Sheet Setup** | Tap ⓘ (info icon) at the bottom of the shortcut editor → toggle **'Show in Share Sheet'** ON → select input type: **Text** → Done. This creates the **Shortcut Input** variable automatically. |
| 2 | **Use Model** | Tier: **On-Device** |
| 3 | *(Set the prompt)* | `Translate the following text to Telugu: [Shortcut Input]` |
| 4 | **Show Content** | Display the translation |

4. Save.

> **Tip**: Change "Telugu" to any language you need. You can also make this dynamic by adding a **"Choose from Menu"** action at the start that lets you pick the target language each time (English, Telugu, Hindi, Spanish, etc.).

---

### Shortcut 3: "Ask AI" (Voice)

**What it does**: Speak a question, AI processes it, and speaks the answer back to you. Completely hands-free.

**Build steps:**

1. Open **Shortcuts** app -- tap **+**.
2. Name it **"Ask AI"**.
3. Add these actions in order:

| Step | Action | Configuration |
|------|--------|---------------|
| 1 | **Dictate Text** | Uses the microphone to capture your spoken question |
| 2 | **Use Model** | Pass the dictated text as input |
| 3 | *(Set the prompt)* | `Answer this question clearly and concisely: [Dictated Text]` |
| 4 | **Speak Text** | Reads the AI answer aloud using Siri's voice |

4. Save the shortcut.

**How to trigger it:**

- Say **"Hey Siri, Ask AI"** -- Siri launches the shortcut, you speak your question, AI answers out loud.
- Or assign it to the Action Button (see Part 3).

---

### Shortcut 4: "Summarize This"

**What it does**: Share any text or URL and get a concise 3-bullet summary.

**Build steps:**

1. Open **Shortcuts** app -- tap **+**.
2. Name it **"Summarize"**.
3. Add these actions in order:

| Step | Action | Configuration |
|------|--------|---------------|
| 1 | **ⓘ Share Sheet Setup** | Tap ⓘ (info icon) at the bottom of the shortcut editor → toggle **'Show in Share Sheet'** ON → select input types: **Text, URLs, Articles** → Done. This creates the **Shortcut Input** variable automatically. |
| 2 | *(If URL)* | **Get Contents of URL** -- extracts the article text |
| 3 | **Use Model** | Tier: On-Device or Private Cloud Compute |
| 4 | *(Set the prompt)* | `Summarize this in exactly 3 concise bullet points. Focus on the key takeaways: [input]` |
| 5 | **Show Content** | Display the summary |

4. Save.

> **Writing Tools alternative**: For text content, you can also select the text and use the built-in **Summarize** Writing Tool (sparkle icon → Summarize) for a quick summary without needing this shortcut.

**Use cases:**

- Long articles in Safari -- share to Summarize.
- Lengthy emails in Mail -- share to Summarize.
- Pages of notes -- select all, share to Summarize.
- PDFs in Files -- share to Summarize.

---

# Part 3: System-Wide Triggers

> **Goal**: Make AI accessible from hardware buttons, gestures, voice, and your lock screen -- so it is always one tap or one word away.

---

## Step 4: Physical Triggers

### Action Button (iPhone 17 Pro)

The dedicated hardware button on the left side of your iPhone 17 Pro can launch any shortcut instantly.

**Setup:**

1. Open **Settings**.
2. Tap **Action Button**.
3. Swipe to **Shortcut**.
4. Select **"Ask AI"** (or any shortcut from Part 2).
5. Done.

**How it works:**

- Press and hold the Action Button from **any screen**, even the **lock screen**.
- The "Ask AI" shortcut launches.
- Speak your question.
- AI answers out loud.

> **This is the fastest way to access AI on any smartphone.** One physical button press, no unlocking, no app switching.

---

### Back Tap

Turn the back of your iPhone into two invisible AI buttons.

**Setup:**

1. Open **Settings**.
2. Go to **Accessibility** -- **Touch** -- **Back Tap**.
3. Configure:

| Gesture | Shortcut | Use Case |
|---------|----------|----------|
| **Double Tap** | AI Rewrite | Quickly rewrite selected text |
| **Triple Tap** | AI Translate | Quickly translate selected text |

**How it works:**

- Double-tap the back of your iPhone (through most cases) -- AI Rewrite runs.
- Triple-tap the back -- AI Translate runs.

> **Tip**: Back Tap works even when the phone is locked if the shortcut does not require unlocked access.

---

### Siri Voice Commands

Every shortcut you create **automatically registers with Siri** using its name. No additional setup required.

| Say This | What Happens |
|----------|--------------|
| "Hey Siri, **AI Rewrite**" | Launches the AI Rewrite shortcut |
| "Hey Siri, **AI Translate**" | Launches the AI Translate shortcut |
| "Hey Siri, **Ask AI**" | Launches voice Q&A |
| "Hey Siri, **Summarize**" | Launches the summarizer |

> You can also rename shortcuts to more natural phrases like "Hey Siri, make this sound professional" by renaming the shortcut to "Make this sound professional."

---

### Widgets

Place AI shortcuts directly on your Lock Screen and Home Screen for one-tap access.

**Lock Screen Widget:**

1. Long-press on your Lock Screen.
2. Tap **Customize**.
3. Tap the widget area below the time.
4. Add a **Shortcuts** widget.
5. Select your AI shortcut (e.g., "Ask AI").
6. Done -- AI is now on your lock screen.

**Home Screen Widget:**

1. Long-press on your Home Screen.
2. Tap **+** (top left).
3. Search for **Shortcuts**.
4. Choose the 2x2 or 4x2 widget size.
5. Configure it to show your AI shortcuts.
6. Place it where you want.

**Recommended widget layout:**

| Widget Slot | Shortcut |
|-------------|----------|
| Top-left | Ask AI |
| Top-right | Summarize |
| Bottom-left | AI Rewrite |
| Bottom-right | AI Translate |

---

# Part 4: Advanced Techniques

> **Goal**: Build multi-step AI pipelines, conditional logic, and context-aware automations that respond intelligently to your life.

---

## Step 5: Chain Multiple AI Calls (AI Pipelines)

A pipeline sends data through multiple AI steps, where each step refines or transforms the output.

### Pipeline 1: "Smart Email Reply"

**What it does**: Reads an incoming email, analyzes its tone and intent, lets you choose a reply strategy, writes the reply, and copies it to your clipboard.

**Build steps:**

1. Create a new shortcut: **"Smart Email Reply"**.
2. Add these actions:

| Step | Action | Details |
|------|--------|---------|
| 1 | **ⓘ Share Sheet Setup** | Tap ⓘ (info icon) at the bottom → toggle **'Show in Share Sheet'** ON → select input type: **Text** (the email body) → Done. Creates the **Shortcut Input** variable. |
| 2 | **Use Model** (AI Call 1) | Prompt: `Analyze this email. What is the sender's tone (friendly/formal/urgent/frustrated)? What do they want? Reply in this format: TONE: [tone] INTENT: [what they want]` Input: [Shortcut Input] |
| 3 | **Choose from Menu** | Title: "How should I reply?" Options: **Agree**, **Decline Politely**, **Ask for More Info**, **Delegate** |
| 4 | **Use Model** (AI Call 2) | Prompt: `Write a professional email reply. Original email analysis: [AI Call 1 output]. My chosen strategy: [Menu choice]. Keep it concise (under 100 words). Match appropriate formality.` |
| 5 | **Copy to Clipboard** | Copies the finished reply |
| 6 | **Show Notification** | "Reply copied to clipboard!" |

**Usage**: Open an email -- select the body text -- Share -- "Smart Email Reply" -- choose your strategy -- reply is on your clipboard, ready to paste.

---

### Pipeline 2: "Meeting Notes to Actions to Calendar"

**What it does**: You dictate meeting notes, AI extracts action items, and they are automatically created as Reminders with due dates.

**Build steps:**

| Step | Action | Details |
|------|--------|---------|
| 1 | **Dictate Text** | Speak your meeting notes freely |
| 2 | **Use Model** (AI Call 1) | Prompt: `Extract all action items from these meeting notes. For each, provide: TASK: [description] DUE: [date if mentioned, otherwise "No date"] PERSON: [who is responsible, or "Me"]` |
| 3 | **Split Text** | Split by line breaks |
| 4 | **Repeat with Each Item** | For each action item: |
| 4a | **Add New Reminder** | Title: the task, Due Date: extracted date, List: "Meeting Actions" |
| 5 | **Show Notification** | "[count] action items added to Reminders" |

---

### Pipeline 3: "Photo to AI Analysis to Notes"

**What it does**: Share any photo, AI describes what it sees, and the description is saved to Notes.

**Build steps:**

| Step | Action | Details |
|------|--------|---------|
| 1 | **ⓘ Share Sheet Setup** | Tap ⓘ (info icon) at the bottom → toggle **'Show in Share Sheet'** ON → select input type: **Images** → Done. Creates the **Shortcut Input** variable. |
| 2 | **Use Model** | Prompt: `Describe this image in detail. Include: what you see, any text visible, context or setting, and anything notable.` Input: [Image] |
| 3 | **Create Note** | Title: "AI Photo Analysis - [Current Date]", Body: AI description + the original photo |

---

## Step 6: Conditional AI Logic

Make shortcuts that think and decide what to do based on AI analysis.

### "Smart Notification Triage"

**What it does**: AI reads a notification/message and classifies it, then takes different actions depending on urgency.

**Build steps:**

| Step | Action | Details |
|------|--------|---------|
| 1 | **Receive Shortcut Input** | The message text (passed from automation or another shortcut) |
| 2 | **Use Model** | Output format: **Text**. Prompt: `Classify this message into exactly one category. Reply with ONLY the category name: URGENT - needs immediate response REPLY_NEEDED - should reply within a few hours INFORMATIONAL - no reply needed Message: [input]` |
| 3 | **If** AI output **contains** "URGENT" | **Show Alert** with the message + vibrate + play sound |
| 4 | **Otherwise If** contains "REPLY_NEEDED" | **Add to Reminders** -- "Reply to: [sender]" with 2-hour due date |
| 5 | **Otherwise** | **Do nothing** -- or log to a "FYI" note |

---

### "Language Auto-Detect and Translate"

**What it does**: AI detects what language text is written in, then translates to your preferred language.

**Build steps:**

| Step | Action | Details |
|------|--------|---------|
| 1 | **ⓘ Share Sheet Setup** | Tap ⓘ (info icon) at the bottom → toggle **'Show in Share Sheet'** ON → select input type: **Text** → Done. Creates the **Shortcut Input** variable. |
| 2 | **Use Model** (AI Call 1) | Output: **Text**. Prompt: `What language is this text written in? Reply with ONLY the language name (e.g., "Spanish", "Japanese", "Hindi"): [input]` |
| 3 | **Use Model** (AI Call 2) | Prompt: `Translate the following [detected language] text to English. Provide only the translation: [original input]` |
| 4 | **Show Content** | "Detected: [language]\n\nTranslation: [result]" |

---

## Step 7: Context-Aware AI

Make AI respond to your physical environment, time, location, and device state.

### NFC Tag Triggers

**Cost**: ~$5 for a pack of 10-25 NFC sticker tags on Amazon.

**Setup**: Settings -- Shortcuts -- Automation -- tap **+** -- select **NFC** -- scan the tag -- assign a shortcut.

| Tag Location | Shortcut Name | What It Does |
|-------------|---------------|--------------|
| **Desk** | "Work Mode Brief" | Summarizes unread emails + reads today's calendar + lists top 3 priorities |
| **Car dashboard** | "Drive Brief" | Reads your next appointment aloud + opens directions in Maps |
| **Bedside table** | "Morning Brief" | Weather forecast + first meeting of the day + any overnight urgent messages |
| **Kitchen** | "Kitchen AI" | Suggests recipes based on the day of the week + dietary preferences you have saved in a note |

**How to program an NFC tag:**

1. Open **Shortcuts** -- go to **Automation** tab.
2. Tap **+** -- **New Automation**.
3. Select **NFC**.
4. Tap **Scan** and hold your iPhone near the NFC sticker.
5. Name the tag (e.g., "Desk Tag").
6. Under "When I tap this NFC tag," add your shortcut actions or select a pre-built shortcut.
7. Toggle **"Run Immediately"** so it works without confirmation.
8. Save.

---

### Focus Mode Triggers

Automations that run when you enter or leave a Focus mode.

**Setup**: Shortcuts -- Automation -- **+** -- select a Focus mode trigger.

| Focus Mode | Trigger | Shortcut Action |
|------------|---------|----------------|
| **Work** (activated) | Entering Work focus | AI summarizes calendar + top emails + sets priority list |
| **Sleep** (activated) | Entering Sleep focus | AI generates a calming thought or gratitude prompt, saves to journal note |
| **Driving** (activated) | Entering Driving focus | AI reads next appointment + estimated travel time aloud |
| **Work** (deactivated) | Leaving Work focus | AI summarizes what you accomplished today (from completed reminders) |

---

### Location Triggers

**Setup**: Shortcuts -- Automation -- **+** -- **Arrive** or **Leave** a location.

| Trigger | Location | Shortcut Action |
|---------|----------|----------------|
| **Arrive** | Office | "Good morning! You have [X] meetings today. First one: [meeting] at [time]. Top priority: [reminder]." |
| **Leave** | Office | "End of day! You completed [X] tasks. Tomorrow's first meeting: [meeting]. Drive safe." |
| **Arrive** | Gym | "Workout time! Today's suggestion: [AI-generated workout]. Remember to hydrate." |
| **Arrive** | Home | "Welcome home! Here is your evening: [calendar events]. Any packages delivered: [notifications]." |

---

### Time-Based Triggers

**Setup**: Shortcuts -- Automation -- **+** -- **Time of Day**.

| Time | Shortcut | What It Does |
|------|----------|--------------|
| **7:00 AM** | Morning Briefing | Weather + calendar + priority tasks + motivational quote -- spoken aloud or shown as notification |
| **12:00 PM** | Midday Check | "You have [X] tasks remaining. Next meeting in [Y] minutes." |
| **6:00 PM** | Daily Review | AI summarizes completed tasks, highlights what is still pending, suggests tomorrow's priorities |
| **10:00 PM** | Evening Wind-Down | AI asks: "What went well today? What could be better?" Saves reflection to Notes |
| **11:00 PM** | Journal Prompt | AI generates a unique journaling prompt based on the day of the week |

---

## Step 8: Multi-App AI Workflows (x-callback-url)

Private LLM supports **x-callback-url**, which lets you chain AI processing between apps.

**How x-callback-url works:**

1. App A sends text to Private LLM via a URL scheme.
2. Private LLM processes it with AI.
3. Private LLM sends the result back to App A (or forward to App B).

**Example chain:**

```
Drafts (write text)
  → Private LLM (AI improves it)
    → Bear (saves improved text as a note)
```

**Compatible apps include**: Drafts, Bear, Obsidian, Scriptable, GoodNotes, Ulysses, Notion (via Shortcuts), and 60+ more.

**Setup in Shortcuts:**

| Step | Action | Details |
|------|--------|---------|
| 1 | **Open URLs** | `privatelm://process?text=[encoded text]&callback=[return URL]` |
| 2 | Private LLM processes | AI runs on the text |
| 3 | **Callback fires** | Result is sent to the callback app or next shortcut step |

> **Tip**: The Private LLM documentation and community forums have dozens of pre-built x-callback-url workflows you can copy.

---

## Step 9: "Use Model" Output Formats

iOS 26's "Use Model" action supports **6 output formats**. Choosing the right one unlocks powerful structured workflows.

| Format | Returns | Best For |
|--------|---------|----------|
| **Text** | Plain string | Summaries, rewrites, answers |
| **Boolean** | True or False | Yes/no decisions, filters, gates |
| **Number** | Integer or decimal | Scoring, counting, rating |
| **List** | Array of strings | Multiple items, bullet points, categories |
| **Dictionary** | Key-value pairs (JSON) | Structured data extraction, multi-field results |
| **Automatic** | AI chooses the best format | General use when you are unsure |

### Example: "AI Personal Scorer"

**What it does**: AI scores your writing across multiple dimensions and auto-rewrites if quality is low.

**Build steps:**

| Step | Action | Details |
|------|--------|---------|
| 1 | **Receive Shortcut Input** | Your draft text (via Share Sheet or another shortcut) |
| 2 | **Use Model** | Output: **Dictionary**. Prompt: `Score this text and return a JSON dictionary with these keys: "clarity" (1-10), "tone" ("professional"/"casual"/"aggressive"/"unclear"), "grammar_issues" (number of issues found), "suggestion" (one-line improvement tip)` |
| 3 | **Get Dictionary Value** | Key: "clarity" |
| 4 | **If** clarity < 7 | Run AI Rewrite automatically on the text |
| 5 | **Otherwise** | Show: "Score: [clarity]/10 -- [tone] tone -- [grammar_issues] grammar issues -- Tip: [suggestion]" |

---

### Example: "Smart Expense Tracker"

**What it does**: Take a photo of any receipt, AI extracts all the details, and logs them to a spreadsheet or note.

**Build steps:**

| Step | Action | Details |
|------|--------|---------|
| 1 | **Take Photo** | Capture the receipt |
| 2 | **Use Model** | Output: **Dictionary**. Prompt: `Extract receipt information and return a JSON dictionary: "store" (store name), "amount" (total amount as number), "date" (date in YYYY-MM-DD format), "category" (one of: Food, Transport, Shopping, Utilities, Entertainment, Health, Other), "items" (list of purchased items)` |
| 3 | **Get Dictionary Values** | Extract store, amount, date, category |
| 4 | **Add Row to Numbers** | Or append to a note: "[date] | [store] | [category] | $[amount]" |
| 5 | **Show Notification** | "Logged: $[amount] at [store] ([category])" |

---

# Part 5: Thinking Frameworks

> **Goal**: Build AI shortcuts that help you think better -- make decisions, challenge assumptions, expand ideas, and reflect on your day.

---

## Step 10: "Second Brain" Shortcuts

### "Think It Through" — Decision Helper

**What it does**: Give it any decision and AI provides structured analysis with pros, cons, blind spots, and a recommendation.

**Build steps:**

| Step | Action | Details |
|------|--------|---------|
| 1 | **Ask for Input** | Prompt: "What decision are you facing?" |
| 2 | **Use Model** | Prompt: `I need to make a decision: [input]. Analyze this thoroughly: 1. **PROS** (3-5 advantages) 2. **CONS** (3-5 disadvantages) 3. **BLIND SPOTS** (2-3 things I might not be considering) 4. **RECOMMENDATION** (your best advice in 2 sentences) Be direct and practical.` |
| 3 | **Show Content** | Display the analysis |
| 4 | *(Optional)* **Copy to Clipboard** | For saving to Notes later |

**Trigger**: "Hey Siri, Think It Through"

---

### "Devil's Advocate" — Tough Critic

**What it does**: Submit any idea, plan, or argument and AI ruthlessly finds weaknesses -- then suggests fixes.

**Build steps:**

| Step | Action | Details |
|------|--------|---------|
| 1 | **Ask for Input** | Prompt: "What idea or plan should I stress-test?" |
| 2 | **Use Model** | Prompt: `Act as a brutally honest critic. I'm going to share an idea and I need you to: 1. Find **5 weaknesses or flaws** in this idea 2. For each weakness, suggest a **specific fix** 3. Give a final **verdict**: Is this idea worth pursuing after fixes? Idea: [input] Be tough but constructive.` |
| 3 | **Show Content** | Display the critique |

---

### "Idea Expander" — Creative Development

**What it does**: Two-pass AI -- first develops the core concept thoroughly, then generates creative variations and unexpected angles.

**Build steps:**

| Step | Action | Details |
|------|--------|---------|
| 1 | **Ask for Input** | Prompt: "What is your idea or concept?" |
| 2 | **Use Model** (AI Call 1 -- Develop) | Prompt: `Take this initial idea and develop it fully: [input]. Flesh out the concept: Who is it for? How would it work? What makes it unique? What's the core value proposition? Write 3-4 detailed paragraphs.` |
| 3 | **Use Model** (AI Call 2 -- Expand) | Prompt: `Now take this developed concept and generate creative variations: [AI Call 1 output]. Provide: 1. **3 unexpected variations** (twist the idea in surprising directions) 2. **2 combination ideas** (merge it with unrelated fields) 3. **1 "10x version"** (make it 10 times more ambitious) Be creative and specific.` |
| 4 | **Show Content** | Display both the developed concept and variations |

---

### "Daily Reflection Journal" — Auto-Runs at 10 PM

**What it does**: Every night at 10 PM, prompts you with reflective questions and identifies patterns over time.

**Build steps:**

| Step | Action | Details |
|------|--------|---------|
| 1 | *(Automation trigger)* | **Time of Day**: 10:00 PM, daily |
| 2 | **Ask for Input** | "Rate your day 1-10 and share one highlight and one challenge." |
| 3 | **Use Model** | Prompt: `Based on this daily reflection: [input]. Provide: 1. **Acknowledgment** -- validate what went well (1 sentence) 2. **Insight** -- what can be learned from the challenge (1 sentence) 3. **Tomorrow's Focus** -- one specific thing to focus on tomorrow (1 sentence) 4. **Pattern Check** -- ask one question that helps identify recurring patterns Keep it warm, supportive, and concise.` |
| 4 | **Create Note** | Folder: "Journal", Title: "Reflection - [Current Date]", Body: User input + AI reflection |
| 5 | **Show Content** | Display the AI reflection |

---

### "Feynman Simplifier" — Learn Anything

**What it does**: Explains any concept at two levels (age-12 and college) and generates test questions -- based on Richard Feynman's teaching method.

**Build steps:**

| Step | Action | Details |
|------|--------|---------|
| 1 | **Ask for Input** | Prompt: "What concept do you want to understand?" |
| 2 | **Use Model** | Prompt: `Explain this concept using the Feynman Technique: [input]. Provide two explanations: **SIMPLE (Age 12):** Explain it like I'm 12 years old. Use everyday analogies, no jargon. Make it vivid and memorable. **ADVANCED (College Level):** Now explain it at a college level with proper terminology, nuances, and how it connects to related concepts. **TEST YOURSELF:** - 3 questions to check understanding (increasing difficulty) - 1 real-world application example` |
| 3 | **Show Content** | Display the full explanation |

---

## Step 11: Professional Power Shortcuts

### "Email Tone Adjuster"

**What it does**: Paste an email draft, choose a tone, and AI rewrites it in that tone.

**Build steps:**

| Step | Action | Details |
|------|--------|---------|
| 1 | **ⓘ Share Sheet Setup** | Tap ⓘ (info icon) at the bottom → toggle **'Show in Share Sheet'** ON → select input type: **Text** (the email draft) → Done. Creates the **Shortcut Input** variable. |
| 2 | **Choose from Menu** | Title: "Choose tone". Options: **Professional**, **Friendly**, **Assertive**, **Diplomatic**, **Casual** |
| 3 | **Use Model** | Prompt: `Rewrite this email in a [chosen tone] tone. Keep the same meaning and key information but adjust the language, word choice, and style to match the tone perfectly. Original email: [input]` |
| 4 | **Copy to Clipboard** | Ready to paste |
| 5 | **Show Notification** | "[Tone] version copied!" |

> **Writing Tools alternative**: For quick tone adjustments, select your email text and use the built-in Writing Tools (sparkle icon): **Rewrite** adjusts tone to Professional, **Friendly**, or **Concise** directly in any text field — no shortcut needed.

---

### "Code Reviewer"

**What it does**: Share code and AI finds bugs, security issues, and performance problems with severity ratings.

**Build steps:**

| Step | Action | Details |
|------|--------|---------|
| 1 | **ⓘ Share Sheet Setup** | Tap ⓘ (info icon) at the bottom → toggle **'Show in Share Sheet'** ON → select input type: **Text** (the code to review) → Done. Creates the **Shortcut Input** variable. |
| 2 | **Use Model** | Use **ChatGPT (GPT-5)** tier for best results. Prompt: `Review this code thoroughly. For each issue found, use this format: [SEVERITY: Critical/High/Medium/Low] ISSUE: [description] LINE: [approximate location] FIX: [specific fix] Check for: 1. Bugs and logic errors 2. Security vulnerabilities 3. Performance problems 4. Code style issues End with an overall quality score (1-10) and top 3 priorities.` |
| 3 | **Show Content** | Display the code review |

---

### "Interview Prep"

**What it does**: Give it a job title and company, and AI generates a complete interview preparation kit.

**Build steps:**

| Step | Action | Details |
|------|--------|---------|
| 1 | **Ask for Input** | "What role and company? (e.g., 'Software Engineer at Google')" |
| 2 | **Use Model** | Prompt: `Prepare me for an interview for: [input]. Generate: **10 LIKELY QUESTIONS:** [10 technical and behavioral questions they would probably ask] **3 STAR BEHAVIORAL PROMPTS:** [3 behavioral questions with STAR format templates: Situation, Task, Action, Result] **2 QUESTIONS TO ASK THEM:** [2 impressive questions that show research and genuine interest] **ELEVATOR PITCH:** [A 30-second pitch for why I am the right fit -- fill in blanks for me to customize] Make everything specific to the role and company, not generic.` |
| 3 | **Create Note** | Title: "Interview Prep - [input] - [Date]" |
| 4 | **Show Content** | Display the prep kit |

---

### "LinkedIn Post Generator"

**What it does**: Give it a topic or experience and AI writes a LinkedIn post in the proven hook-story-lesson format.

**Build steps:**

| Step | Action | Details |
|------|--------|---------|
| 1 | **Ask for Input** | "What do you want to post about?" |
| 2 | **Use Model** | Prompt: `Write a LinkedIn post about: [input]. Use the hook-story-lesson format: 1. **HOOK** (first line that stops scrolling -- bold, surprising, or contrarian) 2. **STORY** (brief personal anecdote or observation, 3-5 short paragraphs) 3. **LESSON** (clear takeaway, actionable insight) 4. **CALL TO ACTION** (question to drive engagement) Rules: - Under 200 words total - Short paragraphs (1-2 sentences each) - Conversational tone - End with 3-5 relevant hashtags` |
| 3 | **Copy to Clipboard** | Ready to paste into LinkedIn |
| 4 | **Show Content** | Preview the post |

---

# Part 6: Ecosystem Power-Ups

> **Goal**: Extend your AI shortcuts beyond your iPhone to every Apple device you own.

---

## Apple Watch

Your AI shortcuts work on your wrist.

**How to use:**

1. Raise your wrist.
2. Say **"Hey Siri, Ask AI"** (or any shortcut name).
3. Speak your question.
4. The answer appears on your watch screen and/or is spoken aloud.

**Setup for quick access:**

- Open the **Watch** app on your iPhone.
- Go to **Complications** (for your watch face).
- Add a **Shortcuts** complication.
- Select your most-used AI shortcut.
- Now it is one tap on your wrist.

**Best Watch AI uses:**

| Use Case | Shortcut | Why It Works on Watch |
|----------|----------|-----------------------|
| Quick questions | Ask AI | Speak and hear answers |
| Grocery check | Summarize | "Hey Siri, Summarize my grocery list" |
| Meeting prep | Morning Brief | Glance at your schedule |
| Translations | AI Translate | Travel situations |

---

## AirPods

Completely hands-free AI while walking, driving, or cooking.

**How to use:**

1. With AirPods Pro in your ears, **squeeze the stem** to activate Siri.
2. Say your shortcut name: **"Ask AI"**.
3. Speak your question.
4. AI answer is read directly into your ears.

**Best AirPods AI uses:**

- Walking: "Hey Siri, Think It Through -- should I take that job offer?"
- Driving: "Hey Siri, Summarize my emails"
- Cooking: "Hey Siri, Ask AI -- how long should I bake salmon at 400 degrees?"
- Working out: "Hey Siri, Ask AI -- motivate me to finish this set"

> **Tip**: AirPods Pro's Adaptive Audio will lower music volume when AI speaks, then bring it back automatically.

---

## CarPlay

AI shortcuts integrate directly into your car's display.

**How to use:**

1. Connect to CarPlay (wired or wireless).
2. Use Siri (steering wheel button or "Hey Siri").
3. Say any shortcut name.

**Best CarPlay AI uses:**

| Command | What Happens |
|---------|--------------|
| "Hey Siri, Morning Brief" | AI reads your schedule and weather while you drive |
| "Hey Siri, Summarize my emails" | AI reads a summary of unread emails |
| "Hey Siri, Ask AI" | General Q&A while driving |
| "Hey Siri, AI Translate" | Translate phrases when traveling |

> **Safety**: All interactions are voice-only in CarPlay. No screen interaction needed.

---

## iPad and Mac Continuity

Every shortcut syncs across all your Apple devices via iCloud.

**What syncs automatically:**

- All shortcuts you create on iPhone appear on iPad and Mac.
- Automations are device-specific (set up separately on each device).
- Siri voice commands work on all devices.

**Setup:**

1. Ensure all devices are signed into the **same Apple ID**.
2. On each device: **Settings** -- **Shortcuts** -- enable **iCloud Sync**.
3. All your AI shortcuts appear everywhere.

**Mac-specific benefits:**

- Run AI shortcuts from the **menu bar**.
- Use **Keyboard Shortcuts** to trigger AI shortcuts (System Settings -- Keyboard -- Shortcuts).
- Right-click selected text -- **Services** -- your AI shortcuts appear.
- Assign AI shortcuts to **Hot Corners** (System Settings -- Desktop & Dock -- Hot Corners).

**iPad-specific benefits:**

- Stage Manager: Run AI shortcuts alongside other apps.
- Apple Pencil: Scribble text, then share to AI shortcuts.
- Split View: AI results on one side, your work on the other.

---

# Part 7: Advanced Automation Recipes

> **Goal**: Six complete, ready-to-build AI workflows that combine everything from Parts 1-6.

---

## Recipe 1: "AI Morning Autopilot" (7 AM Daily)

**What it does**: Every morning at 7 AM, AI gathers weather, calendar, emails, and reminders, then creates a comprehensive briefing spoken aloud.

**Automation Setup:**

| Setting | Value |
|---------|-------|
| **Trigger** | Time of Day: 7:00 AM |
| **Repeat** | Daily |
| **Run Immediately** | Yes (no confirmation) |

**Shortcut Actions:**

| Step | Action | Details |
|------|--------|---------|
| 1 | **Get Current Weather** | Gets today's forecast |
| 2 | **Find Calendar Events** | Filter: Today's events |
| 3 | **Find Reminders** | Filter: Due today, not completed |
| 4 | **Get Contents of URL** | Optional: Fetch a news RSS feed |
| 5 | **Use Model** | Prompt: `Create a morning briefing from this data: WEATHER: [weather] CALENDAR: [events] TASKS: [reminders] Format it as a natural, spoken briefing. Start with a greeting based on the weather. Highlight the most important meeting. List top 3 priority tasks. End with one motivational sentence. Keep it under 30 seconds when read aloud.` |
| 6 | **Speak Text** | AI reads the briefing aloud (wakes you up with information) |
| 7 | **Create Note** | Save the briefing to a "Daily Briefings" folder for reference |

---

## Recipe 2: "AI Screenshot Analyzer"

**What it does**: Take a screenshot of anything -- an error message, a conversation, a document -- and AI explains what it sees.

**Shortcut Actions:**

| Step | Action | Details |
|------|--------|---------|
| 1 | **ⓘ Share Sheet Setup** | Tap ⓘ (info icon) at the bottom → toggle **'Show in Share Sheet'** ON → select input type: **Images** → Done. Creates the **Shortcut Input** variable. |
| 2 | **Choose from Menu** | Title: "What should I do?" Options: |
| | | **Extract Text** -- pull all text from the image |
| | | **Explain Error** -- diagnose an error message |
| | | **Summarize** -- summarize a conversation or document |
| | | **Translate** -- translate text in the image |
| 3 | **Use Model** | Prompt varies by choice: |
| | *Extract Text* | `Extract all visible text from this image. Format it cleanly with proper line breaks.` |
| | *Explain Error* | `This is a screenshot of an error. Explain: 1) What the error means in plain English 2) Why it probably happened 3) How to fix it step by step` |
| | *Summarize* | `Summarize the content visible in this screenshot in 3-5 bullet points.` |
| | *Translate* | `Extract any text from this image and translate it to English.` |
| 4 | **Show Content** | Display the analysis |
| 5 | **Copy to Clipboard** | For easy pasting |

**How to trigger**: Take a screenshot -- tap the preview thumbnail -- Share -- "AI Screenshot Analyzer."

---

## Recipe 3: "Grocery List from Recipe Photo"

**What it does**: Take a photo of any recipe (from a cookbook, website, or handwritten note) and AI extracts all ingredients, groups them by grocery store category, and adds them to your Reminders shopping list.

**Shortcut Actions:**

| Step | Action | Details |
|------|--------|---------|
| 1 | **Take Photo** or **ⓘ Share Sheet** | Capture the recipe (if using Share Sheet: tap ⓘ → toggle **'Show in Share Sheet'** ON → select **Images**) |
| 2 | **Use Model** | Output: **Dictionary**. Prompt: `Extract all ingredients from this recipe photo. Return a JSON dictionary where keys are grocery store categories and values are arrays of ingredients: { "Produce": ["2 tomatoes", "1 onion"], "Dairy": ["1 cup milk", "200g cheese"], "Meat": ["500g chicken breast"], "Pantry": ["2 tbsp olive oil", "1 tsp salt"], "Frozen": [...], "Bakery": [...] } Include quantities. Omit empty categories.` |
| 3 | **Get Dictionary Value** | Iterate through each category |
| 4 | **Repeat with Each Item** (category) | For each category and its items: |
| 4a | **Repeat with Each Item** (item) | For each ingredient: |
| 4b | **Add New Reminder** | Title: "[item]", List: "Grocery List", Notes: "Category: [category]" |
| 5 | **Show Notification** | "Added [count] ingredients to your Grocery List!" |

---

## Recipe 4: "AI Travel Companion"

**What it does**: Enter a destination and AI generates a complete travel brief with top places, food recommendations, cultural tips, useful phrases, and emergency numbers.

**Shortcut Actions:**

| Step | Action | Details |
|------|--------|---------|
| 1 | **Ask for Input** | "Where are you traveling to?" |
| 2 | **Choose from Menu** | "Trip type?" -- **Weekend Getaway**, **Week-long Vacation**, **Business Trip** |
| 3 | **Use Model** | Use **ChatGPT (GPT-5)** tier for best results. Prompt: `Create a travel brief for: [destination] ([trip type]). Include: **TOP 5 PLACES TO VISIT:** [name, why it's special, best time to visit, approximate cost] **FOOD RECOMMENDATIONS:** [5 must-try dishes/restaurants, price range, dietary notes] **CULTURAL TIPS:** [5 do's and don'ts, dress code, tipping customs, greeting etiquette] **USEFUL PHRASES:** [10 essential phrases in the local language with pronunciation] **EMERGENCY INFO:** [emergency number, nearest embassy/consulate, hospital, tourist police] **BUDGET ESTIMATE:** [daily budget breakdown: accommodation, food, transport, activities] Format it cleanly with headers and bullet points.` |
| 4 | **Create Note** | Title: "Travel Guide - [destination]", Folder: "Travel" |
| 5 | **Show Content** | Display the travel brief |

---

## Recipe 5: "Fitness AI Coach"

**What it does**: Pulls your health data and current weather, then generates a personalized workout suggestion with hydration reminders and motivation.

**Shortcut Actions:**

| Step | Action | Details |
|------|--------|---------|
| 1 | **Find Health Samples** | Type: Steps (today), Active Energy (today), Workouts (last 7 days) |
| 2 | **Get Current Weather** | Temperature and conditions |
| 3 | **Choose from Menu** | "Available time?" -- **15 minutes**, **30 minutes**, **45 minutes**, **60 minutes** |
| 4 | **Choose from Menu** | "Equipment?" -- **None (bodyweight)**, **Dumbbells**, **Full gym** |
| 5 | **Use Model** | Prompt: `Create a workout plan based on: HEALTH DATA: Steps today: [steps], Active calories: [calories], Recent workouts: [last 7 days] WEATHER: [temperature], [conditions] TIME: [chosen duration] EQUIPMENT: [chosen equipment] Provide: **TODAY'S WORKOUT:** - Warm-up (2-3 min) - Main workout (exercises, sets, reps, rest periods) - Cool-down (2-3 min) **HYDRATION REMINDER:** How much water to drink based on weather and workout intensity **MOTIVATION:** One powerful sentence to get me moving Consider the weather (suggest indoor if bad weather), avoid muscle groups worked recently, and scale intensity based on recent activity level.` |
| 6 | **Show Content** | Display the workout |
| 7 | **Set Reminder** | "Drink water!" in 30 minutes |

---

## Recipe 6: "Smart Bill Splitter"

**What it does**: Take a photo of a restaurant bill, AI extracts all items and prices, calculates per-person shares, and formats it for easy sharing via WhatsApp or Messages.

**Shortcut Actions:**

| Step | Action | Details |
|------|--------|---------|
| 1 | **Take Photo** | Capture the bill |
| 2 | **Ask for Input** | "How many people?" |
| 3 | **Ask for Input** | "Tip percentage? (e.g., 15, 18, 20)" |
| 4 | **Use Model** | Output: **Dictionary**. Prompt: `Extract all items and prices from this restaurant bill photo. Return a JSON dictionary: { "restaurant": "name if visible", "items": [{"name": "item", "price": 0.00}], "subtotal": 0.00, "tax": 0.00, "total": 0.00 } Be precise with prices.` |
| 5 | **Calculate** | Per-person share: (total + tip) / number of people |
| 6 | **Use Model** (AI Call 2) | Prompt: `Format this bill split for sharing in a group chat: Restaurant: [restaurant] Items: [items list] Subtotal: [subtotal] Tax: [tax] Tip ([tip]%): [tip amount] TOTAL: [total with tip] Split [number] ways = [per-person amount] each Use clean formatting with emojis for a WhatsApp/iMessage group chat. Make it clear and easy to read.` |
| 7 | **Copy to Clipboard** | Ready to paste |
| 8 | **Share Sheet** | Option to send directly via Messages/WhatsApp |

---

# Summary

---

## Cost Breakdown

| Item | Cost | Required? |
|------|------|-----------|
| iPhone 17 Pro | (you already have it) | Yes |
| Apple Intelligence | **$0** (built into iOS 26) | Yes |
| RunAnywhere app | **$0** (free) | Optional |
| Private LLM (free tier) | **$0** | Recommended |
| Private LLM (full version) | **$8** one-time | Optional |
| Locally AI app | **$0** (free) | Optional |
| NFC tag stickers | **~$5** for a pack | Optional |
| Siri Shortcuts app | **$0** (built into iOS) | Yes |
| ChatGPT subscription | **$0** (Apple provides access) | Already included |
| **TOTAL** | **$0** | |

> **Everything in this guide costs $0.** The optional $8 for Private LLM full version and ~$5 for NFC tags are nice-to-haves, not requirements. Every shortcut, automation, and AI feature described here works with free tools and built-in iOS features.

---

## Verification Checklist

Use this checklist to confirm everything is set up correctly.

### Foundation
- [ ] On-device AI app installed (Private LLM, RunAnywhere, or Locally AI)
- [ ] At least one AI model downloaded (Llama 3.2 3B recommended)
- [ ] Apple Intelligence enabled (Settings -- Apple Intelligence & Siri -- On)
- [ ] "Use Model" action appears when building shortcuts

### Core Shortcuts
- [ ] "AI Rewrite" shortcut created and shows in Share Sheet
- [ ] "AI Translate" shortcut created and shows in Share Sheet
- [ ] "Ask AI" shortcut created and responds to "Hey Siri, Ask AI"
- [ ] "Summarize" shortcut created and shows in Share Sheet

### Triggers
- [ ] Action Button assigned to an AI shortcut
- [ ] Back Tap configured (Double Tap and/or Triple Tap)
- [ ] Siri responds to shortcut names
- [ ] At least one widget placed (Lock Screen or Home Screen)

### Advanced (Optional)
- [ ] At least one AI pipeline shortcut built (e.g., Smart Email Reply)
- [ ] At least one time-based automation set up (e.g., Morning Briefing)
- [ ] At least one context trigger configured (NFC, Focus, or Location)
- [ ] Shortcuts syncing across devices via iCloud

---

## Key Sources

| Resource | Link |
|----------|------|
| Apple Shortcuts User Guide | [https://support.apple.com/guide/shortcuts/welcome/ios](https://support.apple.com/guide/shortcuts/welcome/ios) |
| Apple Intelligence Overview | [https://www.apple.com/apple-intelligence/](https://www.apple.com/apple-intelligence/) |
| Private LLM (App Store) | [https://apps.apple.com/app/private-llm-local-ai-chatbot/id6448106860](https://apps.apple.com/app/private-llm-local-ai-chatbot/id6448106860) |
| RunAnywhere (App Store) | Search "RunAnywhere" in App Store |
| Locally AI (App Store) | Search "Locally AI" in App Store |
| Apple Shortcuts Automation Guide | [https://support.apple.com/guide/shortcuts/create-a-new-personal-automation-apdfbdbd7123/ios](https://support.apple.com/guide/shortcuts/create-a-new-personal-automation-apdfbdbd7123/ios) |
| NFC Tags (Amazon) | Search "NFC tags iPhone" on Amazon (~$5 for 10-25 pack) |
| Apple Back Tap Accessibility | [https://support.apple.com/en-us/111768](https://support.apple.com/en-us/111768) |
| Apple Action Button Guide | [https://support.apple.com/en-us/111769](https://support.apple.com/en-us/111769) |
| Private LLM x-callback-url Docs | Available in-app under Settings -- Documentation |

---

> **You now have a complete, system-wide AI assistant running on your iPhone 17 Pro. It works in every app, responds to your voice, your touch, your location, and your schedule. It costs nothing. And everything stays private on your device.**
