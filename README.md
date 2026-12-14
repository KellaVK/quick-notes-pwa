# Quick Notes PWA

An offline-ready Progressive Web App styled after the iOS Notes app.

- **Live App:** https://kellavk.github.io/quick-notes-pwa/
- **Install (iPhone Safari):** Share → **Add to Home Screen**
- **Install (Android Chrome):** Menu → **Install app**

---

## Importing & Exporting Notes (`.json`)

Open Settings (`long-press ‹` or `long-press •••` on the Notes screen) → **Share routines**:
- **Export lists…** downloads/shares your current force lists and dummy notes in this exact JSON format.
- **Import lists…** appends any valid `lists` and/or `decoys` from a `.json` file to your saved notes.

### JSON Schema

```json
{
  "app": "forcebag",
  "version": 4,
  "lists": [
    {
      "name": "Things to Pack",
      "style": "numbered",
      "force": "Umbrella",
      "force2": "Compass",
      "items": [
        "Apple",
        "Backpack",
        "Umbrella",
        "Compass"
      ]
    },
    {
      "name": "Random Words",
      "style": "plain",
      "force": "Horizon",
      "items": [
        "Lantern",
        "Horizon",
        "Velvet"
      ]
    },
    {
      "name": "Weekend Ideas",
      "style": "bullet",
      "force": "Pottery",
      "items": [
        "Hiking",
        "Pottery",
        "Picnic"
      ]
    }
  ],
  "decoys": [
    {
      "title": "Groceries",
      "body": "Milk\nEggs\nSourdough",
      "pinned": true
    }
  ]
}
```

### Field Reference

#### `lists` (force lists)
- **`name`** (required, string): Title shown in the Notes list.
- **`items`** (required, array of strings): At least **2 unique items** after trimming whitespace and removing case/accent-insensitive duplicates. Use 100 unique items for `01`–`100` (`00 = 100`) routines.
- **`style`** (optional, string): How the list renders when opened and in its folder preview:
  - `"numbered"` *(default)* — `1. Item`, `2. Item`, …
  - `"plain"` — regular unnumbered lines (no prefix)
  - `"bullet"` — `• Item` bulleted lines
  - *(Legacy shorthand `"numbered": false` is also accepted and maps to `"plain"`.)*
- **`force`** (optional, string): Primary force item. Must match an entry in `items`; falls back to `items[0]` if omitted or missing.
- **`force2`** (optional, string): Second force item for **Force 2 Items** mode. Falls back to `items[1]` (or `items[0]`).

#### `decoys` (regular non-force notes)
- **`title`** (string): Note title (defaults to `"Untitled"` if omitted).
- **`body`** (string): Plain note text (use `\n` for line breaks).
- **`pinned`** (optional, boolean): Shows the note under **Pinned** when `true`.
