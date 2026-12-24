# Clipwall Releases

Official release builds and issue tracker for **Clipwall** — a modern clipboard workspace for macOS.

## Download

Get the latest build from [Releases](https://github.com/li0near/clipwall-releases/releases).

- **Requirements:** Apple Silicon Mac running macOS 27+.
- **Installation:** Unzip `Clipwall-*.zip` and move `Clipwall.app` into `/Applications`.
- **First launch (ad-hoc signed builds):** Current preview builds are ad-hoc signed and not notarized. If macOS blocks the first launch, open **System Settings → Privacy & Security** and click **Open Anyway**, or run:
  ```bash
  xattr -dr com.apple.quarantine /Applications/Clipwall.app
  ```

## User Guide

Read the interactive [Clipwall User Guide](https://li0near.github.io/clipwall-releases/) (English / 简体中文) for keyboard shortcuts, search filters, Paste Queue, floating pins, and drag actions.

## Report an Issue

Found a bug or have feedback? [Open an issue](https://github.com/li0near/clipwall-releases/issues/new/choose) and include your Clipwall version and macOS version.
