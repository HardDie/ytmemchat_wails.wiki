# Getting Started

This is the simplest way to run ytmemchat:

- Paste a live stream ID.
- Leave everything else alone.
- Watch chat.

On first launch:

- You do not need a YouTube API key.
- Alerts and text-to-speech are off.

The desktop window is only the operator console.

Who loads the chat page:

- OBS.
- A browser.

## What you need

- ytmemchat
  - A [GitHub Release](https://github.com/HardDie/ytmemchat_wails/releases) for your OS, or a binary you built.
  - On macOS the release is unsigned. See [Running on macOS](Running-on-macOS).
- A YouTube video that is **live right now**
  - Live chat must be enabled.
- Optional: [OBS Studio](https://obsproject.com/)
  - Use it if you want that chat on stream.

## 1. Open the app

1. Unpack the release and start ytmemchat.

What opens:

- The window opens on **Home**.
- The local chat server starts with the app.
- It starts even before you click Start.

macOS may block the first launch. See [Running on macOS](Running-on-macOS).

![Home pane: Start/Stop, interrupt, and OBS Browser Source URLs](https://raw.githubusercontent.com/HardDie/ytmemchat_wails/main/docs/screenshots/home.png)

## 2. Paste the stream ID

1. Open **Configuration**.
2. In **Stream / video ID**, paste only the video ID.
   - Not the full URL.

| Watch URL | Stream ID |
|---|---|
| `https://www.youtube.com/watch?v=AbCdEf12345` | `AbCdEf12345` |
| `https://www.youtube.com/live/AbCdEf12345` | `AbCdEf12345` |

3. Leave **YouTube API key** empty.
4. Leave **Alerts** and **Text to speech** off.
5. Leave **HTTP port** at `8080` unless that port is already in use.
6. Click **Save changes**.

![Configuration pane: Connection card with Stream / video ID](https://raw.githubusercontent.com/HardDie/ytmemchat_wails/main/docs/screenshots/config.png)

The screenshot above is a populated demo.

On first launch:

- **Alerts** is Off.
- You will not see `commands.yaml` until you turn alerts on later.

Skip **Find latest** for this setup. It needs an API key.

## 3. Open the chat page

1. On **Home**, copy the **Chat** URL.

With the default port:

```text
http://127.0.0.1:8080/obs/chat
```

Ways to open it:

- In a browser, to preview.
- As an OBS **Browser Source**.

Size the source to the chat area:

- A sidebar such as `400×800`.
- Full canvas `1920×1080`.

To drop the dark background when the source sits over gameplay, use:

```text
http://127.0.0.1:8080/obs/chat?transparent=1
```

Other notes:

- Font size, text color, and other chat query parameters are on [Chat URL](Chat-URL).
- You can ignore the **Overlay** URL for this guide.
- Do not use the index URL (`http://127.0.0.1:8080/`) as an OBS source.

## 4. Start live chat

1. On **Home**, click **Start**.

The badge:

- Moves from **Connecting** to **Connected**.
- The detail line reads **No API key**.

Which lines show up:

- New messages appear on the chat page as viewers send them.
- ytmemchat does not replay history.
- Lines that were already in chat before you clicked Start stay off the overlay.

## Which messages you will see

Without an API key (token), ytmemchat reads the **public** live chat page.

That feed:

- Is the same feed an anonymous viewer gets in the browser.

YouTube does not put every line on that page.

What that means:

- If YouTube marks a message as spam or otherwise “bad”, it never reaches ytmemchat.
- It will not appear in our chat overlay.
- That is YouTube filtering the public feed.
- The overlay is not dropping a message.

A fuller feed:

- Studio chat can show more lines.
- A [YouTube API key](YouTube-API-key) can too.

Limits on this path:

- Some messages you see as the channel owner can be missing here.
- A new Google key has a small daily limit.
- It is still enough for **Find latest**.
- See [YouTube API key](YouTube-API-key#default-quota-why-a-long-stream-may-run-out).

## If Start fails

| What you see | What to check |
|---|---|
| **Stream ID is required to Start** | Save a video ID on Configuration first. |
| **This video is not a current live stream with chat**, or `failed to extract chat continuation` | The video must be **live now** with chat on. Upcoming premieres, ended streams, and VODs do not work. |
| Chat page is empty after **Connected** | Only **new** messages are shown. Send a test line from another account, or wait for a viewer. |
| Chat shows **WEB SOCKET DISCONNECTED** | ytmemchat is not running, or the Browser Source URL / port is wrong. |
| A message you saw in YouTube Studio never appears | See [Which messages you will see](#which-messages-you-will-see). |

## Next

Where to go from here:

- Meme alerts: [Setting up commands](Setting-up-commands).
- Speech needs the overlay source: [Text to speech](Text-to-speech).
- API key and the interrupt shortcut: [Configuration](Configuration).
- Edit alert clips: [Commands](Commands).
- Send a fake line or flush OBS chat, without YouTube Start: [Test](Test).
