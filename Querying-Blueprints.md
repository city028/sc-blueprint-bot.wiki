# Querying Blueprints

The blueprint database is pre-populated with all blueprints available in the game and can be enriched by org/guild members uploading their acquired blueprints to indicated that they have the blueprint (their Discord name is tagged to the blueprint) and is thus registered to the guild so that members of the guild can find who owns what blueprint.


There are two ways to search the blueprint database — the **query channel** for free-text searches, and **slash commands** for structured browsing. Both return Discord embeds and PDF attachments (also listing the names of the org members who own a particular blueprint).

---

## Query Channel

Type your search directly into the query channel (configured by a server admin). No slash commands needed — just type and send.

### Search by item name

Type any part of an item name:

```
S-38 Pistol
```
```
Geist Armor
```

A single match returns a full blueprint card embed with the complete parts list, fabrication time, base statistics, and a PDF attachment. Two or three matches return a card for each item and a PDF with the full details of all of them. Four or more matches show the top three and attach a compact table PDF listing all results.

### Search by category

Type a category name on its own:

```
Armor
```
```
Weapons
```

Returns all blueprints in that category as a compact table PDF.

### Search by material

Type a material name:

```
Titanite
```
```
Copper
```

Returns all blueprints that use that material, with quantities, as a compact table PDF.

### Quality analysis

Add **quality analysis** after any item name to get a detailed report showing how material quality affects each stat at Q300, Q500, and Q1000:

```
S-38 Pistol quality analysis
```

Returns a PDF with per-stat impact breakdowns and green/red colouring showing positive and negative effects.

> **Tip:** The search handles typos and partial matches gracefully. You do not need to type the exact item name.

---

## Slash Commands

Slash commands work in any channel and always respond **ephemerally** — only you see the result.


### `/blueprint-guild`

This command generates a PDF file (as this output can be a very long list and is larger then supported by Discord) listing all the Blueprints uploaded (via the upload channel in Discord) by org/guild members. This allows the answer to the question: "who can craft me a particular item I want?"

### `/blueprint-search`

Autocomplete search across all item names. Start typing and pick from the dropdown:

```
/blueprint-search item: Geist Armor Core
```

Returns a full blueprint card embed and PDF for the selected item.

Please note that the list of items is much longer than Discord can show so start typing the first letters of the item to refine the search

---

### `/blueprint-category`

Browse by category using a dropdown. Optionally narrow to a specific item within that category:

```
/blueprint-category category: Armor
```
→ Compact table PDF of all items in that category

```
/blueprint-category category: Weapons item: S-38
```
→ Full blueprint card for that specific item

---

### `/blueprint-material`

Find all blueprints that use a specific material. Autocomplete on material name:

```
/blueprint-material material: Titanium
```

Returns a compact table PDF listing every item that requires that material, with quantities.

---

### `/blueprint-show`

Shows all blueprints **you** have gathered, linked to your Discord account:

```
/blueprint-show
```

Returns a compact table PDF of your personal contributions to the database.

---

### `/blueprint-export`

Export every blueprint linked to your Discord account as a JSON file:

```
/blueprint-export
```

Useful for bootstrapping or re-syncing the [[Automatic detection of awarded blueprints]] desktop app.

---

### `/blueprint-crafters`

See who has crafted a specific item:

```
/blueprint-crafters category: Armor item: Geist Armor Core
```

Returns the full blueprint card plus a list of all Discord members who have uploaded that item.

---

### `/blueprint-missions`

Six subcommands for exploring mission reward data:

| Subcommand | What it does |
|---|---|
| `/blueprint-missions items` | Every item earnable as a mission reward, grouped by item |
| `/blueprint-missions missions` | Every mission, grouped by the item it rewards |
| `/blueprint-missions pool pool:` | Items available in a specific mission reward pool (autocomplete) |
| `/blueprint-missions faction faction:` | Items rewarded by a specific faction's missions (autocomplete) |
| `/blueprint-missions location system: [planet:]` | Items rewarded in a star system, optionally narrowed to a planet |
| `/blueprint-missions guild guild:` | Items rewarded by a specific trade guild's missions (autocomplete) |

---

### `/blueprint-stats`

Live summary of the entire database — total blueprints, categories, materials, and crafters:

```
/blueprint-stats
```

---

### `/blueprint-calc`

Enter your material quality levels (0–1000) and see enhanced stats compared to base stats:

```
/blueprint-calc item: Zenith Laser Sniper Rifle
```

After selecting the item, a form appears where you enter a quality value for each material. Leave a field blank to use Q1000 (maximum quality).

---

### `/blueprint-reverse-calc`

Work backwards from a target stat — enter the stat delta you want and the bot calculates the minimum material quality needed to achieve it:

```
/blueprint-reverse-calc item: P4-AR Rifle
```

Also asks how many items you want to craft and scales the material amounts accordingly.

---

## Reading the Results

### Blueprint card embed

| Field | Description |
|---|---|
| Item name | Full in-game name and category |
| Fabrication time | Time to craft one unit |
| Parts | Each part with its material, quantity, and SCU |
| Crafters | Discord members who have uploaded this blueprint |
| Base statistics | Weapon or armor stats at base quality |

### Compact table PDF

Used for multi-item results (category, material, show). Columns: **Item · Part · Material · Qty · Fab Time**. Sorted alphabetically by item name.

---

*SC Blueprint Bot is not affiliated with or endorsed by Cloud Imperium Games. Star Citizen is a trademark of Cloud Imperium Games.*
