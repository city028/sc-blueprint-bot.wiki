# Uploading Blueprints

The upload feature lets any member contribute blueprint data to the server's database by posting a screenshot of a Star Citizen Fabrication Kiosk. The bot uses AI to extract all blueprint information automatically — no manual data entry required.

---

## What You Need

- A screenshot of the **Fabrication Kiosk** screen in Star Citizen
- Access to your server's **upload channel** (set up by a server admin via `/blueprint-config`)

---

## How to Upload

1. Open the Fabrication Kiosk for the item you want to add
2. Take a screenshot that clearly shows:
   - The item name
   - The parts list with materials and quantities
   - The fabrication time
   - The **STATISTICS** panel (if visible — shows base stats for weapons and armor)
3. Post the screenshot as an **image attachment** in the upload channel

The bot will process the image and respond within a few seconds.

---

## What Happens Next

On a **successful upload** the bot will:

1. Extract all blueprint data using AI (item name, parts, materials, quantities, fabrication time, base statistics)
2. Cross-check materials against a commodity database and flag any that could not be verified
3. Post a confirmation embed in the database channel showing:
   - Item name and category
   - Full parts list with materials and quantities
   - You, recorded as a crafter for the item
   - Any unverified material warnings
4. Auto-delete your original screenshot from the upload channel

> You are linked to the item by your Discord account, not just your display name — so the crafter list stays correct even if you rename yourself later. If someone else uploads the same item later, both crafters are recorded — no data is lost.

---

## Re-uploading an Existing Item

If you upload a screenshot for an item already in the database, the bot performs a **smart merge**:

- You are added to the crafters list, linked to your Discord account (no duplicates)
- Base statistics are updated if the new screenshot includes them
- The existing parts and material data is preserved

This means re-uploading is always safe — you will not overwrite anyone else's contribution.

---

## Tips for a Good Screenshot

- Make sure the item name is fully visible and not cut off
- Include the full parts list — scroll if needed and take multiple screenshots if the list is long
- Capture the STATISTICS panel if the item has one — this enables the quality calculator features
- Higher resolution screenshots give better extraction results
- The bot accepts JPEG and PNG files up to 20 MB

---

## Unverified Material Warnings

Occasionally the bot will flag a material as **unverified**. This means the extracted material name could not be matched confidently against the commodity database. The blueprint is still saved — the warning is informational. If you see a warning for a material you know is correct, it can be ignored.

---

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| Bot does not respond to the screenshot | Wrong channel — not the upload channel | Check with an admin which channel is configured for uploads |
| Bot responds with an error | Image too small, blurry, or not a Kiosk screenshot | Retake the screenshot with the full Kiosk UI visible |
| Item saves with wrong name | Item name was partially obscured in the screenshot | Re-upload with a cleaner screenshot |
| Confirmation appears in the wrong channel | `database_channel` misconfigured | Ask an admin to re-run `/blueprint-config` |

---

*SC Blueprint Bot is not affiliated with or endorsed by Cloud Imperium Games. Star Citizen is a trademark of Cloud Imperium Games.*
