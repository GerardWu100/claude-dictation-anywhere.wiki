# How it works

```
hold the shortcut ─► the app writes " " every 30 ms into a hidden `claude` session
                     Claude Code reads that as "Space is held" and records (/voice)
release ───────────► Claude Code puts the transcript in its prompt box, unsent
                   ─► once its footer says the text is final,
                      the app presses Ctrl+G ("edit prompt in external editor")
                     the "editor" is a tiny script that hands over the text and clears the box
                   ─► the text is copied to the clipboard and typed at your cursor
```

- **The real program.** The app starts the `claude` already installed on your system, in a pseudo-terminal: a fake terminal a program can drive.
- **Lean flags.** It runs with `--safe-mode --strict-mcp-config --disable-slash-commands --tools ""`: no MCP servers, no skills, and no tools.
- **No prompt is sent,** so no tokens are used. Anthropic's docs say transcription itself doesn't consume messages or tokens either.
- **Your login stays inside Claude Code.** The app never reads credentials or calls Anthropic itself.
- **One attempt per press.** If Claude Code refuses or cannot connect, the app stops sending Spaces for that press and says why. It never retries around a refusal.
- **Memory.** The hidden session uses about 250 MB: about 140 MB of its own working memory, plus program code the system can drop under memory pressure. By default it keeps running, so every press records at once. You can have it quit after a set number of idle minutes; the next press then waits 1-3 seconds, and words spoken meanwhile are lost.
- **Updates.** Claude Code updates arrive through your normal installer. The hidden session switches to the new version when it next starts.
