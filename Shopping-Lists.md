# Shopping Lists

The `/blueprint-list` command group lets you build private shopping lists of blueprint items, track quantities, and instantly see the total materials you need to gather — all without leaving Discord.

All responses are **ephemeral** — only you can see them. Nothing is ever posted publicly.

---

## Quick Start

**1. Add an item to your default list:**
```
/blueprint-list add item: S-38 Pistol
```

**2. Add more items** — use the autocomplete, type any part of the name:
```
/blueprint-list add item: Geist Armor Core quantity: 2
```

**3. See your aggregated material totals:**
```
/blueprint-list post
```

This shows a private summary with every item you need to craft and the combined materials required across all of them.

---

## All Commands

| Command | What it does |
|---|---|
| `/blueprint-list add` | Add an item to a list. If it is already there, the quantity adds on top. |
| `/blueprint-list remove` | Remove a single item from a list. |
| `/blueprint-list view` | See all items in a list with their quantities. |
| `/blueprint-list lists` | See all your lists and how many items are in each. |
| `/blueprint-list post` | Show your list with aggregated material totals (private). |
| `/blueprint-list clear` | Remove all items from a list (asks for confirmation first). |
| `/blueprint-list delete` | Delete an entire list. The `default` list cannot be deleted, only cleared. |

---

## Working with Multiple Lists

By default, items go into a list called `default`. You can create as many named lists as you like using the `list:` parameter — the list is created automatically on first use, no separate setup needed.

**Example — building an armor set shopping list:**
```
/blueprint-list add item: Geist Armor Core    list: armor-set
/blueprint-list add item: Geist Armor Arms    list: armor-set
/blueprint-list add item: Geist Armor Legs    list: armor-set
/blueprint-list add item: Geist Armor Helmet  list: armor-set
/blueprint-list post list: armor-set
```

**See all your lists:**
```
/blueprint-list lists
```

**Delete a list you no longer need:**
```
/blueprint-list delete list: armor-set
```

> The `default` list cannot be deleted — use `/blueprint-list clear` to empty it instead.

---

## Understanding the Post Summary

`/blueprint-list post` aggregates materials across all items in your list, multiplied by quantity.

- **SCU-based materials** (raw commodities such as Titanium, Carbon, Copper) are totalled in SCU.
- **Unit-based materials** (components and sub-parts) are shown as a unit count.
- Items with no blueprint data in the database are listed separately under ⚠️.

**Example output for a two-item list:**

```
📦 Items
Geist Armor Core ×1
S-38 Pistol ×2

⛏️ Total Materials Required
Titanium: 4.50 SCU
Copper: 2.00 SCU
Inert Materials: ×6
```

---

## Tips

- **Autocomplete everywhere** — the `item:` field autocompletes from the full blueprint database. You do not need to type the exact name.
- **Quantity accumulates** — adding the same item twice increases the quantity rather than creating a duplicate entry.
- **Lists are per-server** — your lists on one Discord server are completely separate from lists on another server.
- **Lists are private** — no one else can see, edit, or delete your lists.

---

*SC Blueprint Bot is not affiliated with or endorsed by Cloud Imperium Games. Star Citizen is a trademark of Cloud Imperium Games.*
