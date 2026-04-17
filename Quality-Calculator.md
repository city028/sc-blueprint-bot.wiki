# Quality Calculator

Star Citizen blueprints use crafted materials with a quality rating between 0 and 1000. Higher quality materials produce better stats — but by how much? The quality calculator commands let you explore this relationship without having to craft anything.

There are two calculator commands:

| Command | What it does |
|---|---|
| `/blueprint-calc` | Give it your material quality levels → see the resulting stats |
| `/blueprint-reverse-calc` | Give it your target stats → see the minimum quality needed to reach them |

---

## Understanding Material Quality

When you craft a blueprint, each material slot accepts a quality rating from **0** (lowest) to **1000** (highest). The quality of each material influences the final item's stats through a modifier system — different stats respond to different materials, and the effect can be positive or negative depending on the stat.

Quality tiers used in reports:
- **Q300** — low quality (easy to source, budget crafting)
- **Q500** — mid quality (balanced)
- **Q1000** — maximum quality (best possible stats)

---

## `/blueprint-calc` — Forward Calculator

**Use this when:** you know what quality materials you have and want to see what stats you will get.

### How to use it

1. Run `/blueprint-calc item:` and select an item from the autocomplete
2. A form appears with one field per unique material the item requires
3. Enter a quality value (0–1000) for each material — leave a field blank to use **Q1000**
4. Submit the form

The bot replies with a table showing:

| Column | Description |
|---|---|
| **Stat** | The stat name (e.g. Health, Damage, Fire Rate) |
| **Base** | The stat value at minimum quality |
| **Enhanced** | The stat value at your entered quality levels |
| **Delta** | The difference — how much your quality improves or worsens the stat |

### Example

You have Titanium at Q750 and Copper at Q500 for an armor piece. Run `/blueprint-calc`, enter those values, and instantly see whether your materials are worth using or if you should hold out for better quality.

---

## `/blueprint-reverse-calc` — Reverse Calculator

**Use this when:** you have a target stat in mind and want to know what quality materials you need to reach it.

### How to use it

1. Run `/blueprint-reverse-calc item:` and select an item from the autocomplete
2. A form appears with one field per stat (e.g. Health delta %, Damage delta %)
3. Enter the **delta** you want to achieve for each stat — leave fields blank to skip stats you do not care about
4. For items with many stats, the form splits across two steps — a button appears to continue to the next set
5. After the stats form, enter how many items you want to craft

The bot replies with a table showing, for each material:
- The **minimum quality** needed to hit all your targets simultaneously
- The **total amount** of that material required (scaled by your craft quantity)

### Reading the delta values

Deltas are shown as percentages (or RPM for fire rate). A delta of **+6%** means that stat is 6% better than base. A delta of **-24%** means it is 24% worse.

Each stat field shows the valid range in the placeholder — entering a value outside that range is rejected with a clear error message.

### Example

You want your armor to have at least +10% health. Run `/blueprint-reverse-calc`, enter `+10` in the Health delta field, leave the rest blank, and the bot tells you the minimum material quality needed and exactly how much of each material to source.

---

## Tips

- **Items with no stats** (e.g. ship components without tracked stats) will not have quality calculator options
- **Leave fields blank** in `/blueprint-calc` to default to Q1000 — useful for quickly checking maximum possible stats
- **Craft quantity scaling** in `/blueprint-reverse-calc` multiplies all material amounts by the number of items — useful for planning bulk crafting sessions
- The quality system only affects stats — it does not change fabrication time or part structure

---

*SC Blueprint Bot is not affiliated with or endorsed by Cloud Imperium Games. Star Citizen is a trademark of Cloud Imperium Games.*
