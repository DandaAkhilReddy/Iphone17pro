# Grocery List from Recipe Photo

**Purpose**: Photograph a recipe (book, magazine, screen) → AI extracts ingredients as a categorized grocery list → adds to Reminders
**Trigger**: Share Sheet (Images) or Take Photo

## Actions Flow

1. **Take Photo** (or Receive Image from Share Sheet — Tap ⓘ → toggle 'Show in Share Sheet' ON)
2. **Use Model** — Output format: **List**
   - Prompt: "Extract ALL ingredients from this recipe image. Format as a grocery shopping list grouped by category:

   PRODUCE:
   - item (quantity)

   DAIRY:
   - item (quantity)

   SPICES & SEASONINGS:
   - item (quantity)

   GRAINS & STAPLES:
   - item (quantity)

   OTHER:
   - item (quantity)

   Include exact quantities. Convert any non-metric measurements to metric. Use Indian grocery terms where applicable (e.g., 'atta' not 'whole wheat flour', 'dahi' not 'yogurt')."

3. **Split Text** by newline
4. **Repeat with Each Item**
   - **If** item is not empty and doesn't start with a category header
   - **Add New Reminder** — Title: [item], List: "Grocery"
5. **Show Notification** — "Added [count] items to Grocery list"

## Setup
- Create a Reminders list called **"Grocery"** first
- Works with photos of printed recipes, handwritten recipes, and on-screen recipes
