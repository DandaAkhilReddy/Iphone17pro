# Summarize This -- Share Sheet Shortcut

**Purpose**: Share any text or URL -> get a 3-bullet-point summary instantly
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
3. Tap the name field at the top and type **"Summarize"**
4. Optionally, tap the icon to choose a custom appearance (suggestion: document icon, orange color)

> [SCREENSHOT PLACEHOLDER: New shortcut creation screen with "Summarize" typed as the name. A document icon with orange color selected.]

---

### Step 2: Add Action 1 -- Receive Input from Share Sheet

1. Tap **"Add Action"**
2. Search for **"Receive"**
3. Select **"Receive [input] from [Share Sheet]"**
4. Tap the blue **"input"** word in the action
5. Check BOTH of these types:
   - **Text** (for shared text from Notes, Messages, Mail, etc.)
   - **URLs** (for shared links from Safari, social media apps, etc.)
6. Tap **Done**

> [SCREENSHOT PLACEHOLDER: The "Receive input from Share Sheet" action with both "Text" and "URLs" checked in the input type selector.]

**What this does**: This makes the shortcut accept both plain text AND web links. When you share text, it gets summarized directly. When you share a URL, the shortcut will fetch the webpage content first, then summarize it.

---

### Step 3: Add Action 2 -- If (URL Detection and Handling)

This step handles the difference between receiving a URL (needs to fetch content first) and receiving plain text (can summarize directly).

#### Add the If Action

1. Tap **"+"** to add another action
2. Search for **"If"**
3. Select the **"If"** action
4. Configure the condition:
   - Tap the first field and select **"Shortcut Input"**
   - Tap the condition and select **"is URL"** (if this exact option is not available, select **"has any value"** and we will handle it differently -- see the Alternative Approach below)

> [SCREENSHOT PLACEHOLDER: The "If" action configured with "Shortcut Input" "is URL" as the condition.]

#### Inside the "If" Branch (URL path)

1. Inside the **"If"** branch (between "If" and "Otherwise"), tap **"+"**
2. Search for **"Get Contents of URL"**
3. Select **"Get Contents of URL"**
4. In the URL field, select **"Shortcut Input"** from the variable suggestions
5. This action fetches the full webpage content from the URL

> [SCREENSHOT PLACEHOLDER: The "Get Contents of URL" action placed inside the If branch, with "Shortcut Input" as the URL.]

**What this does**: When you share a Safari link, this action downloads the webpage content so the AI can read and summarize it.

#### The "Otherwise" Branch (Text path)

The **"Otherwise"** branch handles plain text. You do not need to add anything here -- the text passes through directly to the next action.

> [SCREENSHOT PLACEHOLDER: The complete If/Otherwise structure. The If branch contains "Get Contents of URL". The Otherwise branch is empty (text passes through).]

**Alternative Approach (Simpler)**: If the "is URL" condition is not available, you can skip the entire If action. Instead, just add **"Get Contents of URL"** action and set it to accept **"Shortcut Input"**. When the input is plain text (not a URL), this action will simply pass the text through without error. This simpler approach works in most cases.

---

### Step 4: Add Action 3 -- Use Model (Apple Intelligence)

1. After the **"End If"** marker, tap **"+"** to add another action
2. Search for **"Use Model"**
3. Select the **"Use Model"** action
4. Configure:
   - **Model**: **Private Cloud Compute** (recommended for summarization because articles and long text benefit from the more capable cloud model)
   - **Prompt**: Tap the prompt field and type:
     ```
     Summarize the following in exactly 3 concise bullet points. Each bullet should capture a key insight:
     ```
   - After the prompt text, you need to insert the correct variable:
     - If you used the If/Otherwise approach: Tap and select **"If Result"** (this automatically picks either the webpage content or the plain text, whichever branch ran)
     - If you used the simpler approach: Select the output from "Get Contents of URL"

> [SCREENSHOT PLACEHOLDER: The "Use Model" action placed after "End If". The prompt is visible with the "If Result" variable inserted at the end. Model set to "Private Cloud Compute".]

**What this does**: Apple Intelligence reads the full content (whether it was shared text or a fetched webpage) and distills it into exactly 3 bullet points highlighting the most important information.

---

### Step 5: Add Action 4 -- Show Result

1. Tap **"+"** to add another action
2. Search for **"Show Result"**
3. Select **"Show Result"**
4. In the result field, select the output variable from the **Use Model** action

> [SCREENSHOT PLACEHOLDER: The "Show Result" action with the Use Model output variable inserted.]

**What this does**: Displays the 3-bullet-point summary in a clean popup on your screen.

---

### Step 6: Enable Share Sheet Access

1. Tap the **information button** (the **i** icon in a circle) at the bottom of the shortcut editor
2. Toggle ON **"Show in Share Sheet"**
3. Tap **"Share Sheet Types"**
4. Check BOTH:
   - **Text**
   - **URLs**
5. Tap **Done**

> [SCREENSHOT PLACEHOLDER: The shortcut info panel with "Show in Share Sheet" toggled ON, and both "Text" and "URLs" checked under Share Sheet Types.]

---

### Step 7: Save and Test

1. Tap **Done** in the top-right corner to save the shortcut

> [SCREENSHOT PLACEHOLDER: The complete shortcut showing all actions in order: Receive Input -> If (is URL) -> Get Contents of URL -> Otherwise -> End If -> Use Model -> Show Result.]

---

## Complete Action Summary

Your finished shortcut should look like this from top to bottom:

```
1. Receive [Text, URLs] from [Share Sheet]
2. If [Shortcut Input] is URL
     3. Get Contents of URL [Shortcut Input]
   Otherwise
     (text passes through)
   End If
4. Use Model
   Model: Private Cloud Compute
   Prompt: "Summarize the following in exactly 3 concise bullet
            points. Each bullet should capture a key insight:
            [If Result]"
5. Show Result [Use Model Result]
```

---

## Testing

### Test 1: Summarize a Web Article

1. Open **Safari**
2. Navigate to any news article or blog post
3. Tap the **Share** button (square with upward arrow, bottom of screen)
4. Scroll down in the Share Sheet and tap **"Summarize"**
5. Wait 5-10 seconds (the shortcut fetches the page and processes it)
6. A popup shows 3 bullet points summarizing the article

> [SCREENSHOT PLACEHOLDER: Left: Safari showing a news article with the Share button highlighted. Right: The summary popup showing 3 bullet points.]

### Test 2: Summarize Selected Text

1. Open **Notes** and find a long note (or type a few paragraphs)
2. Long-press to select text, then drag handles to select a large block
3. Tap **Share** from the context menu
4. Tap **"Summarize"**
5. The summary appears almost instantly (no URL fetching needed)

> [SCREENSHOT PLACEHOLDER: Notes app with text selected, Share menu visible, and the resulting summary popup.]

### Test 3: Summarize an Email

1. Open **Mail**
2. Open a long email
3. Tap the **Share** button (or select text and share)
4. Tap **"Summarize"**
5. Get the key points without reading the whole email

---

## Usage Scenarios

Here is where this shortcut excels in everyday life:

| Scenario                  | How to use                                                   | What you get                                         |
|---------------------------|--------------------------------------------------------------|------------------------------------------------------|
| **Safari articles**       | Share button on any article                                  | 3 key points from the article                        |
| **News roundup**          | Share multiple articles one by one                           | Quick understanding of each story                    |
| **Long emails**           | Share an email from Mail                                     | Key points and action items                          |
| **Message threads**       | Select text in Messages and share                            | Summary of a long conversation                       |
| **PDFs**                  | Share a PDF from Files app                                   | AI summarizes the document content                   |
| **Research papers**       | Share a link to a paper                                      | Grasp the main findings quickly                      |
| **Meeting notes**         | Share text from Notes                                        | Distilled action items                               |
| **Social media threads**  | Share a long Twitter/X thread URL                            | Key points from the thread                           |
| **Reddit posts**          | Share a Reddit post URL                                      | Summary of the post and top discussion points        |
| **Product reviews**       | Share an Amazon or review page URL                           | Quick verdict without reading all reviews            |

---

## Customization Ideas

### Change the Summary Length

Modify the prompt in the Use Model action:

| Style                   | Prompt modification                                                            |
|-------------------------|--------------------------------------------------------------------------------|
| Shorter (1 line)        | "Summarize this in one sentence:"                                              |
| Standard (3 bullets)    | "Summarize in exactly 3 concise bullet points:"                                |
| Detailed (5 bullets)    | "Summarize in exactly 5 detailed bullet points:"                               |
| With action items       | "Summarize in 3 bullet points, then list any action items I need to take:"     |
| ELI5                    | "Explain this simply as if I'm 5 years old, in 3 sentences:"                  |
| Key takeaways + opinion | "List 3 key takeaways and give your assessment of the overall quality/argument:"|

### Add Copy to Clipboard

Insert this action between Use Model and Show Result:

1. Tap **"+"** between the two actions
2. Search for **"Copy to Clipboard"**
3. Pass the Use Model output

Now the summary is automatically copied, and you can paste it into Notes, Messages, or an email.

### Add "Save to Notes" Option

After Show Result, add these actions:

1. **"Choose from Menu"**: Options: "Save to Notes" / "Done"
2. In the "Save to Notes" branch:
   - Add **"Create Note"** action
   - Set the body to the Use Model output
   - Set the folder to a "Summaries" folder (create one in Notes first)

This lets you build a personal knowledge base of summaries.

### Add Share Option

After Show Result, add:

1. **"Share"** action
2. Pass the Use Model output
3. This opens the Share Sheet with the summary, letting you send it via Messages, Mail, AirDrop, etc.

---

## Troubleshooting

| Problem                                    | Solution                                                                    |
|--------------------------------------------|-----------------------------------------------------------------------------|
| "Get Contents of URL" returns empty/error   | Some websites block automated fetching. Try sharing the text directly instead of the URL. |
| Summary is too generic or misses key points | Switch from On-Device to **Private Cloud Compute** for better comprehension |
| Shortcut doesn't appear in Share Sheet      | Check info panel: "Show in Share Sheet" must be ON, both Text and URLs checked |
| Takes too long to process                   | URL fetching + AI processing can take 5-10 seconds. This is normal for long articles. |
| "Use Model" action not found                | Requires iOS 18.1+ with Apple Intelligence enabled in Settings              |
| Summary is not in bullet point format       | Rephrase prompt: add "Format as a bulleted list with a dash before each point" |
| URL content is paywalled                    | The shortcut cannot bypass paywalls. Share the text content directly if you have access. |
| If condition not detecting URLs properly    | Use the simpler approach: skip If/Otherwise and just use Get Contents of URL directly |

---

## Tips

- **Best model choice for summarization**: Private Cloud Compute is strongly recommended over On-Device for this shortcut. Summarization requires understanding and compressing long content, which benefits from the more powerful cloud model.
- **For longer content, change "3 bullet points" to "5 bullet points"** to capture more nuance.
- **Add a "Copy to Clipboard" action** to easily paste the summary into another app -- great for forwarding key points to a colleague.
- **Try this prompt for work emails**: "Summarize this and list any action items I need to take" -- this turns your inbox into a task list.
- **Pair with "AI Rewrite"**: Summarize a long article, then rewrite the summary in a different tone for a presentation or social media post.
- **Speed trick**: If you find URL fetching too slow, try selecting and sharing the text content directly (especially for articles you are already viewing) instead of sharing the URL.
- **Privacy note**: When using Private Cloud Compute, your data is processed on Apple's secure servers using end-to-end encryption. Apple does not store your data or use it for training. The On-Device model keeps everything entirely on your iPhone.
