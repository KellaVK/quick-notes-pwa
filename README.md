# Quick Notes PWA

An offline-ready Progressive Web App styled after the iOS Notes app.

- **Live App:** https://kellavk.github.io/quick-notes-pwa/
- **Install (iPhone Safari):** Share → **Add to Home Screen**
- **Install (Android Chrome):** Menu → **Install app**

---

## Uploading & Importing Lists (`.json` or `.txt`)

Open Settings (`long-press ‹` or `long-press •••` on the Notes screen):
- **Upload Forcing Lists (.json / .txt)…** adds lists under **Lists & force items** (used for forces).
- **Upload Dummy Lists / Notes (.json / .txt)…** adds lists and notes under **Dummy notes & lists (decoys)** so they appear alongside your forcing lists without forcing items.
- **Export all (lists + decoys)…** downloads/shares both your forcing lists and dummy notes/lists in JSON format.

### Plain Text (`.txt`) Upload Format
Upload any `.txt` file with one item per line (the filename becomes the note title), or put multiple lists in one `.txt` file using `# Title` headers:

```txt
# Travel Wishlist
Kyoto
Reykjavik
Amalfi Coast

# Weekend Errands
Dry cleaning
Hardware store
```

### JSON Schema

```json
{
  "app": "forcebag",
  "version": 5,
  "lists": [
    {
      "name": "Things to Pack",
      "style": "numbered",
      "force": "Umbrella",
      "force2": "Compass",
      "items": ["Apple", "Backpack", "Umbrella", "Compass"]
    }
  ],
  "decoys": [
    {
      "title": "Groceries",
      "style": "note",
      "body": "Milk\nEggs\nSourdough",
      "pinned": true
    },
    {
      "title": "Top 10 Books",
      "style": "numbered",
      "items": ["Dune", "1984", "The Hobbit"],
      "pinned": false
    }
  ]
}
```

### Field Reference

#### `lists` (forcing lists)
- **`name`** (required, string): Title shown in the Notes list.
- **`items`** (required, array of strings): At least **2 unique items** after trimming whitespace and removing duplicates. Use 100 unique items for `01`–`100` (`00 = 100`) routines.
- **`style`** (optional, string): `"numbered"` *(default)*, `"plain"`, or `"bullet"` (`"numbered": false` also maps to `"plain"`).
- **`force` / `force2`** (optional, string): Primary and secondary force items.

#### `decoys` (dummy notes & non-force dummy lists)
- **`title`** (or `name`, string): Note title.
- **`style`** (optional, string): `"note"` *(editable plain note, default for `body`)*, `"numbered"`, `"plain"`, or `"bullet"` *(default `"numbered"` when `items` is supplied)*.
- **`items`** or **`body`**: Array of lines (`items`) or newline-delimited string (`body`).
- **`pinned`** (optional, boolean): Shows under **Pinned** when `true`.
