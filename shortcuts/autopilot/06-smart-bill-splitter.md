# Smart Bill Splitter

**Purpose**: Photograph restaurant bill → AI extracts items and total → calculates per-person split → formatted for WhatsApp
**Trigger**: Share Sheet (Images) or Take Photo

## Actions Flow

1. **Take Photo** (or receive from Share Sheet — Tap ⓘ → toggle 'Show in Share Sheet' ON)
2. **Use Model** — Output format: **Dictionary**
   - Prompt: "Extract from this restaurant bill:
     {
       restaurant_name: string,
       items: [{name: string, price: number}],
       subtotal: number,
       tax: number,
       service_charge: number (0 if none),
       total: number,
       currency: string (default INR)
     }
     If any field is unclear, make your best estimate."
3. **Get Dictionary Value** — extract "total"
4. **Ask for Input** — "How many people are splitting?" (Number)
5. **Calculate** — total / number of people
6. **Text** — Format a WhatsApp-ready message:
   "Bill Split — [restaurant_name]

   Total: [total]
   Split [people] ways: [per_person] each

   Items:
   [list of items with prices]

   Tax: [tax]
   Service: [service_charge]

   Please pay [per_person]"
7. **Copy to Clipboard**
8. **Show Content**

## Tips
- Works with Indian restaurant bills (INR, GST, service charges)
- Paste directly into WhatsApp group
- For unequal splits, modify the prompt: "Some people had alcohol, some didn't. Group items by: vegetarian, non-vegetarian, drinks"
