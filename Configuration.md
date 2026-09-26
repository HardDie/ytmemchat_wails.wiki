# Configuration

Every setting on the **Configuration** pane is stored on this machine.

How saving works:

- Chat and overlay URLs stay on **Home**.
- Click **Save changes** to persist.
- **Start** on Home also saves the form first.

Until you turn them on:

- Alerts and TTS stay off.
- Chat still works with both off.
- See [Getting Started](Getting-Started).

![Configuration pane](https://raw.githubusercontent.com/HardDie/ytmemchat_wails/main/docs/screenshots/config.png)

## Alerts run before TTS

Each new chat line is handled in this order:

1. The line is always sent to the **chat** page (`/obs/chat`).
2. If **Alerts** is on and the text matches a command, the **overlay** plays that media.
   - TTS is skipped for that line.
3. If there was no alert match and **Text to speech** is on, the overlay speaks the line.

What `@jump` does:

- The message shows in chat.
- The jump clip plays.
- The message is **not** read aloud.

A line with no matching command can be spoken.

Step-by-step pages:

- [Setting up commands](Setting-up-commands).
- [Text to speech](Text-to-speech).

Alerts and TTS both play on the overlay page.

Where they do not play:

- The operator window.

Add an OBS **Browser Source** for:

```text
http://127.0.0.1:8080/obs/overlay
```

Also:

- Sound-only TTS and command audio draw nothing.
- Chat Browser Source query parameters are on [Chat URL](Chat-URL).

---

## Connection

### Stream / video ID

What to paste:

- Required to **Start**.
- The YouTube video ID.
- `v=` in the watch URL.
- Or the last segment of a `/live/…` URL.
- Not the full URL.
- The video must be live with chat enabled when you Start.

**Find latest** (same row) does this:

- Replaces the ID with that channel’s current live stream.
- Or the next upcoming one if nothing is live.
- Skips VODs.

What it needs:

- A [YouTube API key](YouTube-API-key).
- A video ID already in the field.
- Any recent video from the channel is enough.

It does not save until you click Save or Start.

### YouTube API key

The field:

- Optional.
- Empty uses the public live chat page.

[YouTube API key](YouTube-API-key) covers:

- What this token is.
- How to create one.
- The default quota.

With a key, **Home** shows spent units today:

- This app’s count.
- `liveChatMessages.list` is 5 units.

Where the key is stored:

- The OS keychain, when that vault works.
- Otherwise the settings file.

### HTTP port

The port:

- Local listen port for OBS pages.
- Default `8080`.
- You can enter `8080` or `:8080`.
- Saving a different port restarts the listener.
- Copy the new URLs from Home.

---

## Alerts

When Alerts is off:

- That is the first-launch state.
- Command matching is skipped.
- Every line can go to TTS if TTS is on.

When on, extra fields appear:

### Command token

The token:

- A single character that marks a command in chat.
- Default `@`.

What matches:

- Token `@` and command name `jump` match `@jump`.
- Also `please @jump now`.
- The word right after the first token is the command name.
- Matching is case-insensitive.
- `@Jump` is `jump`.

If the name is missing from `commands.yaml`:

- That is not an alert.
- TTS may still speak the line.

### Media folder

The folder:

- Directory of those files.
- Served at `/obs/media/`.
- The overlay loads `/obs/media/<file>`.
- If this folder is empty, media URLs 404.

`commands.yaml`:

- The path is `<media folder>/commands.yaml`.
- The Commands pane creates that file when you save the first command.
- See [Commands](Commands).

### Use custom commands.yaml path

The custom path:

- Off by default.
- Turn it on to pick a YAML file outside the media folder.
- Browse still picks an existing `.yaml` or `.yml`.
- A missing custom file fails Start.
- Unchecking this and saving returns to the file inside the media folder.
- The old custom file stays on disk.

Files in the media tree:

- Typical files are sound (`mp3`, `wav`), video (`webm`, `mp4`), or a GIF.
- Keep files inside this tree.
- The picker rejects paths outside it.

---

## Text to speech

When TTS is on or off:

- Off on first launch.
- When on, lines that **did not** match an alert are synthesized.
- They are played on the overlay.

### Voice

The voice:

- The operating-system voice.
- The list comes from this machine.
- Leave empty for the OS default.

| OS | Engine |
|---|---|
| macOS | built-in `say` |
| Windows | PowerShell `System.Speech` |
| Linux | `espeak` (install it if the list is empty) |

Before speech:

- Emoji is stripped.
- A line that is only emoji is not spoken.

Where speech plays:

- In OBS.
- Not on the ytmemchat host speakers.

If Alerts is off:

- Every chat line can be spoken.
- That includes `@jump` as ordinary text.
- Turn alerts on first if commands should play media instead of being read.

---

## Interrupt shortcut

What it stops:

- **Only the TTS line that is playing**.

What keeps going:

- Queued speech.
- A meme alert that is already playing.

The default:

- On by default.
- Combination is `Ctrl+Shift+I`.
- That is Control, not Command.
- So it does not steal macOS app shortcuts.

### Key combination

1. Click **Set**.
2. Press a shortcut that includes at least one modifier:
   - Ctrl
   - Cmd
   - Alt
   - Shift
3. Save to apply.

While recording:

- Escape cancels.
- **Default** restores `Ctrl+Shift+I`.

Where the shortcut works:

- It is global.
- OBS can be fullscreen.
- This window can be in the background.

On Linux:

- Needs X11.
- Not a pure Wayland session.

If registration fails, Configuration and Home show the error.

The same action elsewhere:

- **Interrupt speech** on Home.
- `POST /api/interrupt` when the HTTP API is on.

---

## HTTP API

On first launch:

- The HTTP API is off.

When on:

- The local server exposes operator endpoints.
- Those endpoints are not for OBS.

```bash
curl -X POST http://127.0.0.1:8080/api/webhook \
     -H 'Content-Type: application/json' \
     -d '{"message": "@jump"}'

curl -X POST http://127.0.0.1:8080/api/interrupt
```

`/api/webhook`:

- Injects a fake chat line.
- Uses the same alerts-then-TTS path.
- The author is `webhook`.
- YouTube Start is not required.

The **Test** pane Send button:

- Uses the same path.
- The author is `test`.
- Does **not** need this toggle.

---

## Settings file

The pane footer shows the JSON path.

Typical locations:

| OS | Path |
|---|---|
| macOS | `~/Library/Application Support/ytmemchat/config.json` |
| Windows | `%AppData%\ytmemchat\config.json` |
| Linux | `~/.config/ytmemchat/config.json` |

The file:

- Do not put secrets in the git repo.
- Mode is `0600`.
- It can hold the API key.
