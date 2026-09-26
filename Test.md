# Test

The **Test** pane injects one chat line into the same alerts-then-TTS path as live chat.

Not required:

- **Start**.
- The HTTP API toggle.

![Test pane: Send a fake chat line and Flush chat](https://raw.githubusercontent.com/HardDie/ytmemchat_wails/main/docs/screenshots/test.png)

Open these Browser Sources first:

- [Chat](Chat-URL).
- [Overlay](Configuration#alerts-run-before-tts).

## Send

1. Type a message (`@jump` or `hello`).
2. Click **Send**, or press Enter.

What Send does:

- The author on the chat page is `test`.
- A token plus a name from [Commands](Commands) plays that clip on the overlay.
- That match skips TTS.
- Any other text can be spoken if TTS is on.

When Send is disabled:

- OBS HTTP is down (**OBS offline**).

The listener:

- Starts with the app.
- You do not need YouTube Start.

`POST /api/webhook`:

- Same path, author `webhook`.
- Needs the HTTP API toggle on [Configuration](Configuration#http-api).
- Send does not need that toggle.

## Flush chat

What **Flush chat** does:

- Removes every on-screen line on the chat page (`type: chat_flush`).
- Overlay alerts and TTS keep playing.
- New lines after a flush still appear.

Flush is also disabled while OBS HTTP is down.
