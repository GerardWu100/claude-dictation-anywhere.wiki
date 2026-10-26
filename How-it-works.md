# How it works

```
hold the shortcut ─► the app writes " " every 30 ms into a hidden `claude` session
                     Claude Code reads that as "Space is held" and records (/voice)
release ───────────► Claude Code puts the transcript in its prompt box, unsent
                   ─► the app presses Ctrl+G ("edit prompt in external editor")
                     the "editor" is a tiny script that hands over the text and clears the box
                   ─► the text is copied to the clipboard and typed at your cursor
```

- **The real program.** The app starts the `claude` already installed on your system, in a pseudo-terminal: a fake terminal a program can drive.
- **Lean flags.** It runs with `--safe-mode --strict-mcp-config --disable-slash-commands --tools ""`: no MCP servers, no skills, and no tools.
- **No prompt is sent,** so no tokens are used. Anthropic's docs say transcription itself doesn't consume messages or tokens either.
- **Your login stays inside Claude Code.** The app never reads credentials or calls Anthropic itself.
- **Memory.** The hidden session uses about 250 MB: about 140 MB of its own working memory, plus program code the system can drop under memory pressure. It quits after the idle time you set (default 15 minutes) and starts again on the next press, which takes about 2 seconds.
- **Updates.** Claude Code updates arrive through your normal installer. The hidden session switches to the new version when it next starts.
