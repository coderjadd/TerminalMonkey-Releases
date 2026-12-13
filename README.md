# TerminalMonkey

A lightweight Windows desktop app for Codex chats and PowerShell terminals.

**[Download TerminalMonkey.exe](https://github.com/coderjadd/TerminalMonkey-Releases/releases/latest/download/TerminalMonkey.exe)** · [Release notes and checksums](https://github.com/coderjadd/TerminalMonkey-Releases/releases/latest)

Run the single executable on 64-bit Windows 10 (1809+) or Windows 11 with .NET Framework 4.8 and WebView2. The executable does not have a Windows publisher certificate. Only download it from this repository. Use /login to check for Codex or Claude Code and sign in on your own device.

## Working with tabs

- Press Ctrl+T for a new chat. Ctrl+Shift+Enter switches between split and single-pane layouts.
- A gray ring means idle. Blue means working, orange means input is needed, green means a Codex turn completed and red indicates an error. Bold tabs have unread replies.
- Click a queued question or press Shift+Left to answer. Esc collapses the answer panel.
- Ctrl+2 opens PowerShell. Ctrl+1 returns to the native chat. CLI activity detection is approximate.

## Updates

The app checks this repository at startup and every six hours. It verifies the release signature and executable hash before staging an update for your next launch. Open chats stay open. Type /status in a native chat to check your version. The .update file is for the app. You only need the .exe.
