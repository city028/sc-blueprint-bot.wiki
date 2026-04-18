# Server Setup Guide

This guide walks a Discord server admin through inviting the SC Blueprint Bot, granting the correct permissions, and configuring it for their server.

---

## Prerequisites

Before you start, decide which channels you want the bot to use. You can use existing channels or create new ones — the bot will work with any text channels you choose. You will need three:

| Channel | Purpose | Required bot permissions |
|---|---|---|
| **Upload channel** | Where members post Fabrication Kiosk screenshots for the bot to process | View Channel, Read Message History, Manage Messages *(to auto-delete the screenshot after processing)* |
| **Query channel** | Where members type blueprint search queries | View Channel, Send Messages, Embed Links, Attach Files, Read Message History |
| **Database channel** | Where the bot posts upload confirmations and results (bot output only — you may want to restrict member posting here) | View Channel, Send Messages, Embed Links, Attach Files |

> ⚠️ **Locked-down servers:** If your server uses restrictive default permissions or channel-level overrides, you must explicitly grant the above permissions to the bot's role on each channel. The most common symptom of a missing permission is the bot silently ignoring uploads or queries — check the bot's channel permissions first before troubleshooting elsewhere.

---

## Step 1 — Get the invite link

Ask the bot owner for the invite URL, or generate one yourself if you are self-hosting:

1. Go to [discord.com/developers/applications](https://discord.com/developers/applications)
2. Open your bot application → **OAuth2** → **URL Generator**
3. Under **Scopes**, tick **both**:
   - ✅ `bot`
   - ✅ `applications.commands`

   > ⚠️ **Both scopes are required.** `bot` adds the bot to your server. `applications.commands` grants it permission to register slash commands. If `applications.commands` is missing, the bot will join but none of the `/blueprint-*` commands will appear.

4. Under **Bot Permissions**, tick:
   - ✅ View Channels
   - ✅ Send Messages
   - ✅ Embed Links
   - ✅ Attach Files
   - ✅ Read Message History
   - ✅ Manage Messages *(needed to auto-delete the original upload screenshot after processing)*

5. Copy the generated URL at the bottom of the page.

---

## Step 2 — Invite the bot

1. Open the invite URL in your browser
2. Select your server from the dropdown
3. Click **Authorise**
4. Complete the CAPTCHA if prompted

You should see the bot join your server. The `/blueprint-*` slash commands will appear in the command list within a few seconds.

> If the slash commands do **not** appear after a minute, the `applications.commands` scope was likely missing from your invite URL. Kick the bot, regenerate the invite URL with both scopes ticked, and re-invite.

---

## Step 3 — Configure channels

Run the `/blueprint-config` command (requires **Manage Server** permission):

```
/blueprint-config upload_channel:#your-upload query_channel:#your-query database_channel:#your-database
```

Pick your three channels using the channel pickers — Discord will show a dropdown of available text channels as you type.

The bot will reply with an ephemeral (only-visible-to-you) confirmation showing the three channels that were saved:

> **Blueprint Channel Configuration Updated**
> Upload Channel: #your-upload ✓
> Query Channel: #your-query ✓
> Database Channel: #your-database ✓
> *Configured by YourName*

The configuration is saved to the database immediately — no restart required.

---

## Step 4 — Verify the setup

**Test the query channel:**
Type any item name in your query channel, for example:
```
S-38 Pistol
```
The bot should reply with a blueprint embed and PDF attachment.

**Test the upload channel:**
Post a screenshot of a Star Citizen Fabrication Kiosk in your upload channel. The bot should:
1. Process the image (may take a few seconds)
2. Post a confirmation embed in your database channel
3. Auto-delete the original screenshot

**Test slash commands:**
Run `/blueprint-stats` — it should return a live summary of the blueprint database.

---

## Step 5 — Check your configuration at any time

Run `/blueprint-config` with no parameters to view the current channel settings:

```
/blueprint-config
```

The bot will show which channels are configured and when they were last updated.

---

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| No `/blueprint-*` commands appear | `applications.commands` scope missing from invite | Kick bot, re-invite with both scopes |
| Bot joins but does nothing in any channel | Channels not configured yet | Run `/blueprint-config` |
| Bot doesn't respond in upload/query channel | Wrong channels configured | Run `/blueprint-config` to check and update |
| Upload works but confirmation goes to wrong channel | `database_channel` misconfigured | Re-run `/blueprint-config database_channel:#correct-channel` |
| `/blueprint-config` not visible to you | You don't have Manage Server permission | Ask a server admin to run it, or grant yourself the permission |

---

## Updating channel configuration

You can change any channel at any time by running `/blueprint-config` again — only supply the parameters you want to change. For example, to update just the upload channel:

```
/blueprint-config upload_channel:#new-upload-channel
```

The other two channels remain unchanged.

---

*SC Blueprint Bot is not affiliated with or endorsed by Cloud Imperium Games. Star Citizen is a trademark of Cloud Imperium Games.*
