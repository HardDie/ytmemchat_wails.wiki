# Chat URL

Copy the **Chat** URL from Home into an OBS **Browser Source**.

With the default port:

```text
http://127.0.0.1:8080/obs/chat
```

Do not use:

- A trailing slash. `/obs/chat/` is a 404.
- The index URL (`http://127.0.0.1:8080/`) as an OBS source.

Size the source to the chat area:

- A sidebar such as `400×800`.
- Full canvas `1920×1080`.

How to add parameters:

- Put them after `?`.
- Join them with `&`.
- Restart or refresh the Browser Source after you change the URL.

## Parameters

| Parameter | Default | Values | What it changes |
|---|---|---|---|
| `transparent` | off (dark `#18181b` page background) | `1` or `true` | Makes the page background transparent so gameplay shows through. Message rows still have a light frosted panel. |
| `fontSize` | `16px` | A CSS size **with a unit**, for example `20px` or `1.25rem` | Message text size (author name and body). Avatars stay 32px. |
| `textColor` | `efeff1` (light gray) | Hex, with or without `#` | Message body color. Author names stay the accent purple; they are not this parameter. |
| `cap` | `100` | Positive integer, or `0` / `none` / `off` / `unlimited` | How many newest chat rows to keep. `0` and the named values mean no cap. |

Ignored values:

- `transparent=0`.
- Empty values.
- Unknown names.

`v` is not one of these.

Why the app adds it:

- So OBS loads the page for the running build.
- So OBS loads `script.js` for the running build.

The value:

- The release tag.
- Or the commit while developing.

Leave it off the Browser Source URL.

If `v` is missing or old, the request is redirected to the current one.

Values that stay:

- `cap`
- `transparent`
- `fontSize`
- `textColor`

## Examples

Dark panel (default), larger type:

```text
http://127.0.0.1:8080/obs/chat?fontSize=22px
```

Over gameplay, white text:

```text
http://127.0.0.1:8080/obs/chat?transparent=1&textColor=ffffff
```

All three:

```text
http://127.0.0.1:8080/obs/chat?transparent=1&fontSize=20px&textColor=ffe08a
```

Keep every line (no cap):

```text
http://127.0.0.1:8080/obs/chat?cap=none
```

Both color forms are valid:

- `textColor=fff`
- `textColor=#ffffff`

## OBS notes

The URL field:

- Put this URL in the Browser Source **URL** field.
- Leave **Custom CSS** empty unless you are adding extra rules.
- OBS already uses a transparent body in its default CSS.

The page fill:

- `transparent=1` drops ytmemchat’s own dark page fill.
- Without it, the source is an opaque rectangle even if OBS CSS is transparent.

After you edit the URL:

- Click **Refresh cache of current page** if the old look sticks.

Flush chat:

- Test pane **Flush chat** sends `type: chat_flush` on the chat socket.
- On-screen lines are removed.
- Overlay alerts stay.
- See [Test](Test).

## Overlay URL

```text
http://127.0.0.1:8080/obs/overlay
```

The page is already transparent.

Setup pages:

- [Setting up commands](Setting-up-commands).
- [Text to speech](Text-to-speech).

| Parameter | Default | Values | What it changes |
|---|---|---|---|
| `debugAudio` | off | `1` or `true` | Shows a green square while TTS or command audio plays. Off: nothing on screen for sound-only alerts. |

The `v` query on this page:

- The app adds the same `v`.
- Do not put it in the Browser Source URL.

Then continue with:

- [Getting Started](Getting-Started) (Start chat).
- [Configuration](Configuration) (port and overlay).
