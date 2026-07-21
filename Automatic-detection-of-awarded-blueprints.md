# Automatic Blueprint Detection (SC Log Monitor)

**SC Log Monitor** is a free companion app for Windows that watches your Star Citizen game log while you play and automatically records every blueprint you're awarded — no screenshots, no manual typing. It works entirely on its own, and can optionally sync straight into this bot so the rest of your org sees your blueprints too.

- [Download SC Log Monitor](https://github.com/city028/sc-log-monitor/releases/latest)
- [SC Log Monitor project page](https://github.com/city028/sc-log-monitor)

---

## What It Does

- Runs quietly in your Windows system tray — no window cluttering your screen
- Watches Star Citizen's `Game.log` file in real time while you play
- The moment the game awards you a blueprint, it's recorded automatically with a timestamp
- Works fully **standalone** — your blueprints are saved to a local file you can browse any time, Discord account not required
- **Optional:** pair it with this bot so your blueprints upload automatically and become visible to your org

---

## Getting It

1. Go to the [Releases page](https://github.com/city028/sc-log-monitor/releases/latest)
2. Download `SC-Log-Monitor.exe`
3. Put it anywhere you like (Desktop, a dedicated folder — doesn't matter)
4. Double-click to run — nothing to install

The app creates its settings automatically on first run. Everything is configured through its **Settings** window — no files to edit by hand.

---

## Standalone Mode (no Discord needed)

Just download and run it. By default the app will:

- Watch your game log for blueprint drops while you play
- Save every blueprint it detects, with a timestamp, to a local `blueprints.json` file (in your Documents folder)
- Back up that file automatically before every update, so you never lose your record
- Show a live count of blueprints detected this session in the tray icon

This is enough for most players who just want a running record of what they've earned — the Discord side of the app can be left blank entirely.

---

## Syncing to Your Discord Org (optional)

If your org uses this bot, you can pair the app so every blueprint you're awarded uploads automatically and shows up credited to you — same as if you'd posted a screenshot yourself, minus the screenshot.

**Before you start:** your server needs to have desktop sync turned on. If `/blueprint-link` (below) tells you the server hasn't set it up, ask a server admin to run `/blueprint-sync-setup` once.

### Linking your account

1. Ask a server admin for the **Webhook URL** and **Guild Token** for your server (these are created once by `/blueprint-sync-setup` and are the same for everyone in the org)
2. In the SC Log Monitor tray menu, open **Settings → Discord**
3. Enter the Webhook URL and Guild Token
4. In your Discord server, run `/blueprint-link` — the bot replies with a one-time code that expires in **10 minutes**
5. Paste that code into the **Link Token** field and click **Link Account**
6. Within about a minute your Discord ID fills in automatically, confirming the link worked
7. Click **Save** — you're done. Every blueprint you're awarded from now on uploads automatically.

> Moving to a different server, or something not working? Click **Reset Discord Settings** in the app and repeat the steps above with the new server's details. Your local blueprint record is never affected by re-linking.

---

## Prefer Not to Link the App? Upload the File Manually

Don't want to set up the webhook link at all? You can still get your blueprints into the bot without it — just post your `blueprints.json` file (from SC Log Monitor's output folder) as an attachment directly into your server's upload channel, the same channel used for screenshots. The bot reads it, registers each entry under your Discord account (since it goes by who actually posted the message, not anything inside the file), and deletes the message afterwards. No webhook, no link code — just drag and drop the file whenever you want to sync.

---

## Already Have Blueprints Recorded in the Bot?

If you'd previously uploaded blueprints via screenshot (or want a copy of what the bot already has for you), run:

```
/blueprint-export
```

This gives you a JSON file of every blueprint linked to your Discord account, in the same format SC Log Monitor uses — so you can drop it in as your local record, or use it to bootstrap a fresh install. Going the other way, the app's tray menu has a **Sync to Discord** option that resends everything in your local file, useful if you ever need to re-upload after a linking issue.

---

## Tips

- **Try standalone first** if you're not sure — you can always add Discord syncing later, nothing is lost by waiting
- **Your local file is always yours** — it's a plain JSON file in your Documents folder, browsable any time, independent of whether Discord sync is on
- **Windows only** — there's currently no Mac or Linux version
- **10-minute window** — the code from `/blueprint-link` expires quickly; if linking fails, just run the command again for a fresh code

---

## Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| App says uploads are blocked | Webhook URL, Guild Token, or Discord ID missing in Settings | Fill in all three Discord fields and re-link if needed |
| Linking never completes | The `/blueprint-link` code expired (10-min limit) | Run `/blueprint-link` again and paste the new code promptly |
| `/blueprint-link` says desktop sync isn't set up | Server admin hasn't run `/blueprint-sync-setup` yet | Ask an admin to run it once |
| Blueprints not appearing after switching servers | Still linked to the old server's credentials | Click **Reset Discord Settings**, then re-link with the new server's Webhook URL and Guild Token |

---

*SC Blueprint Bot and SC Log Monitor are not affiliated with or endorsed by Cloud Imperium Games. Star Citizen is a trademark of Cloud Imperium Games.*
