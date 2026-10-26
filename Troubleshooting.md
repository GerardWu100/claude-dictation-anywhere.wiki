# Troubleshooting

| You see | Likely cause | Fix |
|---|---|---|
| "Claude Code is not logged in" | The terminal Claude Code has no Claude.ai login | `claude`, then `/login` |
| "Recording never started" | Same as above, or `/voice` unavailable | Log in, then try `/voice` once in a normal `claude` session |
| "No input device has …" | Shortcut device unplugged or renamed | Click **Change…** and press the key again |
| Text copied but not typed | `ydotoold` not running (Linux) | Start it; check `ydotool type hello` |
| "Copying to the clipboard needs wl-clipboard" | No clipboard tool | Install `wl-clipboard` (Wayland) or `xclip` (X11) |
| Accents missing | Linux "type" mode types US-keyboard characters only | Set **Paste it** |
| No tray icon on GNOME | AppIndicator extension off | Enable "AppIndicator and KStatusNotifierItem Support" |
| It stopped working after a Claude Code update | Claude Code's screen or keys changed | Run `claude-dictation-anywhere --test 5` and open an issue with the output |

Logs:

- Linux: `~/.local/share/claude-dictation-anywhere/logs/`
- macOS: `~/Library/Application Support/claude-dictation-anywhere/logs/`
