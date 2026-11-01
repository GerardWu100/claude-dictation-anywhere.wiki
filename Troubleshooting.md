# Troubleshooting

| You see | Likely cause | Fix |
|---|---|---|
| "Claude Code is not logged in" | The terminal Claude Code has no Claude.ai login, or it expired | `claude`, then `/login`, then `/exit`. Check with `claude auth status`. The next press uses it; no restart needed |
| "Could not reach its voice service" | Network or VPN, or a sign-in the server refuses | Check the network or VPN and press again. If it keeps failing, run `/login`. The app tries once per press and never retries by itself |
| "Recording never started" | `/voice` unavailable | Try `/voice` once in a normal `claude` session |
| The app seems not to have your fix | The app search and `claude-dictation-anywhere` run the installed copy, not a clone | `uv tool upgrade claude-dictation-anywhere`, then restart the app |
| "No input device has …" | Shortcut device unplugged or renamed | Click **Change…** and press the key again |
| "Not delivered" on the settings page | The text could not be typed; the reason is on the card. It is never typed twice | Press **Copy**. On Linux, check that `ydotoold` runs |
| "Copying to the clipboard needs wl-clipboard" | No clipboard tool | Install `wl-clipboard` (Wayland) or `xclip` (X11) |
| "characters Linux typing cannot enter" | Linux "type" mode types US-keyboard characters only, so text with accents or other alphabets is not typed at all | Set **Paste it** (not in most terminals) |
| The G of Ctrl + Alt + G also acts in the app | The key reaches apps unless hidden (Linux) | Turn on **Stop the shortcut doing its normal job** |
| No tray icon on GNOME | AppIndicator extension off | Enable "AppIndicator and KStatusNotifierItem Support" |
| It stopped working after a Claude Code update | Claude Code's screen or keys changed | Run `claude-dictation-anywhere --test 5` and open an issue with the output |

Logs:

- Linux: `~/.local/share/claude-dictation-anywhere/logs/`
- macOS: `~/Library/Application Support/claude-dictation-anywhere/logs/`
