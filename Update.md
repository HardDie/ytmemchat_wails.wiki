# Update

The **Update** pane asks GitHub if a newer tagged build exists.

It does not check on startup.

![Update pane: Check, Download, Quit and install](https://raw.githubusercontent.com/HardDie/ytmemchat_wails/main/docs/screenshots/update.png)

1. **Check** reads [GitHub Releases](https://github.com/HardDie/ytmemchat_wails/releases) (`releases/latest`).
2. **Download** fetches this OS’s archive.
   - It checks SHA-256 against `SHA256SUMS.txt`.
3. **Quit and install** quits ytmemchat.
   - It replaces the binary or macOS `.app`.
   - It starts the new build.

A `dev` or commit-stamped sidebar version:

- Is not treated as “behind” a tag.
- You can still download the latest archive.

If the install folder is not writable:

1. Use **Open GitHub**.
2. Replace the app yourself.

macOS builds:

- Are unsigned.
- A new `.app` may need [Running on macOS](Running-on-macOS) again.

Chat and overlay stop when the window quits.
