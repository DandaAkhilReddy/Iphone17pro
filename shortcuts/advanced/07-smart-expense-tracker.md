# Smart Expense Tracker

**Purpose**: Photograph a receipt → AI extracts store, amount, date, category → auto-logs to spreadsheet
**Complexity**: Medium (Dictionary output + spreadsheet)

## Actions Flow

1. **Enable Share Sheet Input** — Tap ⓘ (info icon) at the bottom → toggle 'Show in Share Sheet' ON → select input types → Done. This creates the **Shortcut Input** variable automatically.
2. **Use Model** — Output format: **Dictionary**
   - Prompt: "Extract from this receipt image and return JSON: {store_name: string, total_amount: number, date: string (DD/MM/YYYY format), category: one of [Food, Transport, Shopping, Bills, Entertainment, Health, Other], items_count: number}"
3. **Get Dictionary Value** — extract each field
4. **Add Row to Numbers Spreadsheet** (or append to a Note)
   - Columns: Date | Store | Amount | Category | Items
5. **Show Notification** — "Logged ₹[amount] at [store] under [category]"

## Setup
- Create a Numbers spreadsheet called "Expenses 2026" with columns: Date, Store, Amount (₹), Category, Items
- Or use Apple Notes: append a formatted line to a running expense note

## Tips
- Indian receipts: AI handles ₹ amounts and Indian date formats (DD/MM/YYYY)
- For GST tracking, modify prompt to also extract: {gst_amount, gstin_number}
- Run monthly: Create a second shortcut that summarizes your expense note using AI
