# Frequently Asked Questions

---

## Setup

**The bot joined my server but no `/blueprint-*` commands appear.**

The invite URL is missing the `applications.commands` scope. Kick the bot, generate a new invite URL with both `bot` and `applications.commands` scopes ticked, and re-invite. See the [[Server Setup]] guide for step-by-step instructions.

---

**The commands appeared but the bot ignores everything I post.**

The bot only monitors specific channels — the upload channel and the query channel. These must be configured by a server admin using `/blueprint-config`. Run `/blueprint-config` with no parameters to see which channels are currently set.

---

**I ran `/blueprint-config` but the command is not visible to me.**

`/blueprint-config` requires the **Manage Server** permission. Ask a server admin to run it, or have them grant you that permission first.

---

## Uploading

**I posted a screenshot but the bot did not respond.**

Check that you posted in the correct upload channel — not the query channel or any other channel. If you are unsure which channel is the upload channel, ask a server admin to run `/blueprint-config` to display the current configuration.

---

**The bot processed my screenshot but some materials are flagged as unverified.**

The bot cross-checks extracted material names against a commodity database. An unverified flag means the match was not confident enough to confirm automatically. The blueprint is still saved — the warning is informational only. If you know the material name is correct, you can safely ignore the warning.

---

**I uploaded an item that is already in the database. Did I overwrite anything?**

No. Re-uploading an existing item performs a smart merge — you are added to the crafters list, base statistics are updated if your screenshot includes them, and all existing data is preserved. It is always safe to re-upload.

---

**The bot deleted my screenshot. Is that intentional?**

Yes. After a successful upload the bot auto-deletes the original screenshot to keep the upload channel clean. The blueprint data has already been saved — the screenshot itself is no longer needed.

---

**Do I have to upload a screenshot every time I get a blueprint?**

No. You can install the SC Log Monitor companion app on Windows, which watches your game log and detects blueprint awards automatically — no screenshots needed. It can optionally sync straight into this bot too. See [[Automatic detection of awarded blueprints]] for setup instructions.

---

## Searching

**My search returned no results even though I know the item exists.**

Try a shorter or different part of the name. The search handles partial matches and minor typos, but very short queries (one or two characters) may not return results. If the item was recently uploaded, try `/blueprint-stats` to confirm the database is populated.

---

**What is SCU?**

SCU (Standard Cargo Unit) is the unit of volume used in Star Citizen for raw commodity materials. Blueprint parts that use raw commodities show their quantities in SCU. Manufactured components show unit quantities instead.

---

**Can I search from any channel?**

Slash commands (`/blueprint-search`, `/blueprint-category`, etc.) work in any channel and only you can see the response. Free-text searches only work in the designated query channel.

---

## Shopping Lists

**My shopping list items show no material data in `/blueprint-list post`.**

The item slug in your list must match an item name in the blueprint database exactly. This can happen if you typed the item name manually rather than using the autocomplete. Remove the item and re-add it using the autocomplete dropdown to ensure the name matches.

---

**Can I share my shopping list with other members?**

Shopping lists are private — only you can see them. There is no built-in sharing feature at this time.

---

**Is there a limit on how many lists or items I can have?**

Not currently. Reasonable limits may be introduced in a future update.

---

## Privacy

**What data does the bot store about me?**

The bot stores your Discord user ID to link you as a crafter when you upload a blueprint and to associate shopping lists with your account. Your display name is not stored permanently — it is looked up live from Discord when needed, so it stays correct even if you rename yourself. No other personal data is collected.

For full details see the [Privacy Policy](https://city028.github.io/sc-blueprint-bot/privacy.html).

---

**Can I request deletion of my data?**

Yes. Contact the server admin or bot owner and request removal of your account link from the crafters list and deletion of your shopping lists.

---

*SC Blueprint Bot is not affiliated with or endorsed by Cloud Imperium Games. Star Citizen is a trademark of Cloud Imperium Games.*
