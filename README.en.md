# FFXIV Dawntrail Hunt Discord Notifier

[한국어](./README.md)

A locally run program that sends a Discord webhook notification when it detects an A/S rank hunt mark in the Dawntrail zones.

- Shows the zone and map coordinates
- Attaches a map image with a pin

Note: this project is **a prototype that has not been fully tested yet**.
Please test it yourself before relying on it.

## Overview

```
Create a Discord webhook → Create the config file → Run the program → Register the ACT overlay
```

You need to complete **all** four steps to receive notifications.

---

## Step 1: Create a Discord webhook

Create a webhook in the Discord channel that should receive the notifications.

1. Click the gear (settings) icon next to the channel name

![Channel settings](./docs/01.png)

2. Click `Integrations` → `Webhooks`

![Integrations > Webhooks](./docs/02.png)

3. Click `New Webhook`

![New webhook](./docs/03.png)

4. Click `Copy Webhook URL` and keep it

![Copy webhook URL](./docs/04.png)

You will paste this URL into the config file in the next step.

---

## Step 2: Create the config file

Copy `config/local.config.example.json` to `config/local.config.json`.

![Config file example](./docs/05.png)

```json
{
  "server": {
    "host": "127.0.0.1",
    "port": 5059
  },
  "identity": {
    "detectedBy": "Name@World",
    "instanceLabel": ""
  },
  "discord": {
    "webhookUrl": "https://discord.com/api/webhooks/your_webhook_here"
  },
  "storage": {
    "recordsPath": "../data/records.jsonl",
    "imageOutputDir": "../data/images",
    "dedupeMinutes": 5
  }
}
```

Values you must change:

- `discord.webhookUrl`: the webhook URL copied in Step 1
- `identity.detectedBy`: the detector name shown in Discord (e.g. `Name@World`)

---

## Step 3: Run the program

```text
start-live.bat
```

When it starts correctly, the console shows something like:

```text
Starting live hunt notifier on port 5059...
Hunt notifier listening on http://127.0.0.1:5059
```

At this point **only the server is running**. You still need the next step to receive notifications.

On first start the server creates `data/ingest-token.txt` and `data/bridge-token.js`.
The overlay bridge uses this token to talk to the server, so **register or reload the overlay after the server has been started at least once**.
Do not edit the token files by hand or share them.

> For testing, use `start-test.bat`.

---

## Step 4: Register the ACT overlay

Register the bridge that forwards game logs from ACT to the program.

### 4-1. Add an overlay

Click `Plugins` → `OverlayPlugin.dll` → `New`

![New button](./docs/06.png)

### 4-2. Overlay settings

- Name: `Hunt_Discord` (any name works)
- Preset: `Custom`
- Type: `MiniParse`

Click `OK`

![Overlay creation dialog](./docs/07.png)

### 4-3. Point it at the bridge HTML

Click the `...` button to the right of the URL field

![URL file picker button](./docs/09.png)

Select `overlay/ingest-bridge.html` inside the release folder

![Selecting ingest-bridge.html](./docs/08.png)

Example path:

```text
file:///C:/Users/you/Downloads/ff14-discord-hunt-notify-win-x64-v0.1.0/overlay/ingest-bridge.html
```

### 4-4. Enable the overlay

Check the two options below.

- `Show overlay`: shows the overlay window on the game screen. You can uncheck it if you do not need it.
- `Enable overlay`: must be checked.

![Show / enable overlay checkboxes](./docs/10.png)

### 4-5. Check the connection

When everything works, the overlay shows:

```text
Bridge armed
Waiting for filtered log lines
```

![Bridge connected screen](./docs/11.png)

---

## Notification example

When a hunt mark is detected, Discord receives a notification like this.

![Discord notification example](./docs/12.png)

---

## Troubleshooting

### `Local ingest failed` is shown

This appears when the bridge's POST to the local server (`http://127.0.0.1:5059/ingest`) fails.

Common causes:

1. **`start-live.bat` is not running, or its console window was closed**
   Closing the program window also stops the server.
2. **Port or endpoint mismatch**
   The bridge sends to `127.0.0.1:5059/ingest` by default. If the server runs on another port, the request fails.
3. **The ACT overlay still points to an old folder**
   If you extracted a new release but the ACT URL still points to the old `overlay/ingest-bridge.html`, it may use a wrong endpoint setting.
4. **Another program holds port 5059**
   The bridge connects, but not to this server, so it may get a 404 or an unexpected response.
5. **`Token mismatch` or `HTTP 401` is shown**
   The overlay has not loaded the server's token yet. Start the server first, then click `Reload` in the ACT overlay settings.
   Also check that the overlay URL is the `overlay/ingest-bridge.html` in the same folder as the program that is running.

### `Bridge connected` but no notification arrives

Ingest succeeded, but the server decided the event is not a notification target.

- `no-hunt-match`: the mob is not in the hunt whitelist
- `duplicate`: the hunt was already notified recently (duplicate suppression)
- `event-not-enabled`: that event type is disabled

In this case the bridge itself is fine; check the settings or detection conditions.

### How to check

Check the state from PowerShell:

```powershell
Invoke-RestMethod 'http://127.0.0.1:5059/health' | ConvertTo-Json -Depth 5
Invoke-RestMethod 'http://127.0.0.1:5059/debug/recent' | ConvertTo-Json -Depth 6
```

How to read the results:

- `/health` does not respond → the server is not running
- `/health` responds + overlay shows `Local ingest failed` → ACT overlay URL / port / old folder problem
- events appear in `/debug/recent` → ingest is working
- only `no-hunt-match` appears in `/debug/recent` → the bridge is fine; it is a detection condition issue

---

## For developers

The rest of this document covers structure, testing and development notes.

### Data flow

1. A custom OverlayPlugin overlay collects game logs
2. The local Node server parses `03 / 04 / 25 / 40 / 261` log lines
3. It matches them against the hunt table to decide whether it is an A/S rank
4. It converts world coordinates to in-game map coordinates
5. It sends text and a pinned map image to the Discord webhook

### Features

- Detection based on an A/S rank BNpcNameID whitelist
- Test mode using regular mobs / NPCs
- Discord webhook notifications
- Records zone name / map coordinates / world coordinates
- Official map backgrounds for the six Dawntrail zones
- Local debug endpoints

### Supported maps

- Urqopacha
- Kozama'uka
- Yak T'el
- Shaaloani
- Heritage Found
- Living Memory

### Folder layout

- `src/server.mjs`: HTTP server entry point
- `src/lib/parser.mjs`: ACT log parser
- `src/lib/hunts.mjs`: hunt matching logic
- `src/lib/projector.mjs`: world coordinates → map / pixel coordinates
- `src/lib/png-renderer.mjs`: map image rendering
- `src/lib/discord.mjs`: Discord webhook delivery
- `overlay/ingest-bridge.html`: custom overlay loaded by OverlayPlugin
- `config/local.config.example.json`: config template for real use
- `config/hunts.as-whitelist.json`: A/S rank BNpcNameID whitelist
- `config/tracked-targets.outrunner.json`: example targets for testing with regular mobs

### Testing

Simulated events:

`/simulate/spawn` is only available when the server is started with `--enable-simulate`. It is disabled in normal runs (`start-live.bat`, `start-test.bat`).

```powershell
node src/server.mjs --config config/example.config.json --hunts config/hunts.sample.json --enable-simulate
```

`/ingest` and `/simulate/spawn` only accept requests with an `X-Hunt-Token` header (value from `data/ingest-token.txt`) and `Content-Type: application/json`.

```powershell
$token = (Get-Content data/ingest-token.txt -Raw).Trim()
Invoke-WebRequest http://127.0.0.1:5055/simulate/spawn `
  -Method POST `
  -ContentType 'application/json' `
  -Headers @{ 'X-Hunt-Token' = $token } `
  -InFile samples/simulated_spawn.json
```

Regular mob test targets: Outrunner, Necrosis
→ `config/tracked-targets.outrunner.json`

### Debug commands

```powershell
# State
powershell -ExecutionPolicy Bypass -File scripts/debug-local-state.ps1

# Player position
powershell -ExecutionPolicy Bypass -File scripts/debug-player.ps1

# Health check
Invoke-WebRequest http://127.0.0.1:5059/health | Select-Object -Expand Content
```

### Config overview

Based on `config/local.config.example.json`:

- `server`: local server address / port
- `identity`: detector name, instance label
- `discord`: webhook settings
- `storage`: record file / image output folder / duplicate suppression window
- `parser`: ACT log field indexes
- `maps`: per-map coordinate conversion settings

### Hunt detection

`config/hunts.as-whitelist.json` contains the A/S rank BNpcNameID whitelist.

The mob name shown in Discord comes from **the live log's `name` value**, not from a fixed table.

### Map assets

Download the official Dawntrail map backgrounds:

```powershell
powershell -ExecutionPolicy Bypass -File scripts/download-official-dawntrail-maps.ps1
```

Saved to: `maps/official`

### Notes

- Everything runs locally.
- It is meant to run alongside ACT / OverlayPlugin.
- Local sensitive files such as `config/local.config.json` and `data/` are excluded from git.
- The local server rejects `/ingest` requests without the token and sends no CORS headers on `/debug/*` responses, so other web pages open in your browser cannot send fake notifications or read debug data.
