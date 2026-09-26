# Text to speech

Text to speech reads a chat line aloud **in OBS**, on the overlay page.

Where it does not play:

- The ytmemchat window does not speak.
- The app does not play the line on the computer’s speakers by itself.

On first launch:

- TTS is off.
- A line that matched a [command](Setting-up-commands) is not spoken.

## What you need

- ytmemchat running
- [OBS Studio](https://obsproject.com/) on the **same computer**
  - With a Browser Source pointed at the **overlay** URL.
- A voice on this operating system
  - See below.

Why the chat source is not enough:

- Chat only draws messages.
- Speech is a separate page.

## 1. Add the overlay in OBS

On **Home**, copy **Overlay**.

With the default port:

```text
http://127.0.0.1:8080/obs/overlay
```

1. In OBS, add a **Browser Source**.
   - Or reuse the one from [Setting up commands](Setting-up-commands#3-add-the-overlay-in-obs).
2. Paste that URL.
   - No trailing slash.
   - Do not use `http://127.0.0.1:8080/`.
3. Set **Width** and **Height** large enough that the source stays in the scene.
   - Full canvas (`1920×1080`) matches command clips.
   - Speech itself draws nothing.
   - A hidden or zero-size source does not stay loaded.
4. Leave **Custom CSS** empty.
5. Turn on **Control audio via OBS**.
   - That puts overlay audio in the OBS mixer.
   - Raise that source if the stream is silent.
   - Mute it and speech stops on the stream.

While someone is speaking:

- The page is already transparent.
- Nothing is drawn.

The `v` query:

- The app adds it so OBS loads this build’s page.
- Do not type `v` yourself.

**Shutdown source when not visible** unloads the page when:

- This source is hidden.
- The current scene does not include it.

Speech for that moment is dropped.

Put the overlay on every scene that should talk, or leave the source visible.

**Refresh browser when scene becomes active**:

- Reloads the page.
- Cuts the line that is playing.

**WEB SOCKET DISCONNECTED** on a Home preview means:

- ytmemchat is not running.
- Or the URL / port does not match Configuration.

The overlay status banner can say the same thing.

Sources:

- One overlay source covers both TTS and command clips.
- Chat stays a second source: [Chat URL](Chat-URL).

## 2. Turn TTS on

1. Open **Configuration**.
2. Turn **Text to speech** on.
3. Pick a **Voice**, or leave **System default**.
4. Click **Save changes**.

![Configuration pane](https://raw.githubusercontent.com/HardDie/ytmemchat_wails/main/docs/screenshots/config.png)

| OS | Engine |
|---|---|
| macOS | built-in `say` |
| Windows | PowerShell `System.Speech` |
| Linux | `espeak` |

On Linux, if the voice list is empty:

- Install `espeak`.
- Use the package manager for your distro.

If a voice or engine is missing:

- That line fails only.
- Chat and commands still run.
- The failure is logged.
- The overlay stays quiet for that message.

Volume:

- There is no TTS volume field.
- Playback gain is `1`.
- Use the OBS mixer on this Browser Source to make it louder or quieter.

## What gets spoken

For each new chat line:

1. The text is always sent to the chat page.
2. If **Alerts** is on and the line matches a command, the overlay plays that clip.
   - It **does not** speak.
   - See [Setting up commands](Setting-up-commands#how-a-match-works).
3. Otherwise, if TTS is on, the **message text** is spoken.
   - The author name is not added.

Before the line is spoken:

- Emoji is removed.
- A line that is only emoji is not spoken.
- Extra spaces are collapsed.

If Alerts is off:

- `@jump` is ordinary text and can be read aloud.
- Turn alerts on when that token should play a clip instead.

The speech queue:

- Speech is one line at a time.
- The next line waits until the current one finishes.
- A busy chat can lag behind.

Command clips are outside that queue:

- A meme can play while someone is still being read.
- A meme does not wait for speech.

## Stop a line

What **Interrupt speech** on Home does:

- Stops the utterance that is playing.
- Lines already waiting still play afterward.
- It does not stop a command clip.

The same action is the global shortcut on Configuration.

The shortcut:

- Default is `Ctrl+Shift+I`.
- Control, not Command.
- It works while OBS is fullscreen.
- It works while this window is in the background.

On Linux:

- Needs X11.
- Not a pure Wayland session.

If the shortcut fails to register, Configuration and Home show the error.

Other ways to interrupt:

- `POST /api/interrupt` when **HTTP API** is on.
- The Home button does not need that toggle.

When you close ytmemchat:

- Overlay audio stops.
- The source shows that the socket is down until you open the app again.

## Try it

1. On **Test**, type `hello` and click **Send**.

What you should see:

- Author on the chat page is `test`.
- YouTube **Start** is not required.
- See [Test](Test).

The overlay speaks `hello` when both are true:

- TTS is on.
- The overlay source is running.

A real stream:

- Speaks only **new** lines after you click **Start**.
- History from before Start is not read.
