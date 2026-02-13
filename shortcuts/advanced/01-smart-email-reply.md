# Smart Email Reply

**Purpose**: AI analyzes incoming email → suggests strategies → writes reply based on your choice
**Complexity**: Medium (5 actions, 1 menu)
**AI Model**: Dual — On-Device for analysis, Cloud for writing

## How It Works
1. Select email text → Share → this shortcut
2. AI analyzes: What is the sender asking? What tone? 3 response strategies.
3. You pick a strategy from a menu
4. AI writes a professional reply using your chosen strategy
5. Reply copied to clipboard, ready to paste

## Actions Flow

### Action 1: Enable Share Sheet Input
- Tap ⓘ (info icon) at the bottom → toggle 'Show in Share Sheet' ON → select input types → Done. This creates the **Shortcut Input** variable automatically.

### Action 2: Use Model (Analysis — On-Device)
- Prompt: "Analyze this email. What is the sender asking? What tone are they using? List 3 possible response strategies, numbered 1-3, each in one sentence: [Shortcut Input]"

### Action 3: Show Alert
- Display the analysis so you can read it

### Action 4: Choose from Menu
- Options: "Strategy 1: Agree & Comply", "Strategy 2: Negotiate", "Strategy 3: Decline Politely"
- (You can customize these after seeing what AI suggests)

### Action 5: Use Model (Writing — Cloud (Private Cloud Compute))
- Prompt: "Write a professional email reply using the following strategy: [Chosen Item]. The original email was: [Shortcut Input]. Keep the reply concise, professional, and culturally appropriate for an Indian business context."

### Action 6: Copy to Clipboard

### Action 7: Show Content
- Display the generated reply

## Tips
- The first AI call (analysis) is fast on-device
- The second AI call (writing) uses Cloud for better quality
- Customize the 3 strategies based on your common email patterns
