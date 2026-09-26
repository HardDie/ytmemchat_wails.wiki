# Home

ytmemchat reads YouTube live chat.

It drives an OBS overlay:

- On-stream messages.
- Meme alerts.
- Text-to-speech.

## Start

[Getting Started](Getting-Started) covers:

- Paste a stream ID.
- Watch chat.
- No API key.

[Running on macOS](Running-on-macOS) covers:

- Open the unsigned `.app`.
- Gatekeeper.

## OBS

[Chat URL](Chat-URL) covers:

- OBS Browser Source query parameters.
- `transparent`, `fontSize`, `textColor`, `cap`.
- `v` is added by the app.

## Setup

[Configuration](Configuration) covers:

- Every settings field.
- Alerts run before TTS.

[Setting up commands](Setting-up-commands) covers:

- Alerts on.
- Media folder.
- Overlay Browser Source.

[Commands](Commands) covers:

- Edit `commands.yaml`.
- Name, file, volume, scale.

[Text to speech](Text-to-speech) covers:

- Voice.
- The overlay source OBS must load.

[YouTube API key](YouTube-API-key) covers:

- What the Google token is.
- How to create one.
- Default quota.
- Home shows spent units when a key is set.

## Tools

[Test](Test) covers:

- Send a fake chat line.
- Flush OBS chat.

[Update](Update) covers:

- Check GitHub Releases.
- Replace this install.

## Contributing

[Contributing](Contributing) covers:

- Make targets.
- Tests.
- Package docs.
