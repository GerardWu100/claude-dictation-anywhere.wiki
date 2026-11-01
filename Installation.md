# Installation

## 1. Claude Code, logged in

Install [Claude Code](https://claude.com/claude-code), then sign in with a **Claude.ai account**:

```bash
claude
```

Type `/login`, finish in the browser, then `/exit`. Dictation does not work with an API key, Bedrock, or Vertex.

## 2. The app

```bash
uv tool install git+https://github.com/GerardWu100/claude-dictation-anywhere
claude-dictation-anywhere
```

The settings page opens in your browser on the first run, and a microphone appears in the tray or menu bar.

To get a newer version later:

```bash
uv tool upgrade claude-dictation-anywhere
```

Then quit the app from its tray menu and start it again.

To start it without a terminal, add it to the app search once:

```bash
claude-dictation-anywhere --install-launcher
```

On Linux it then appears in the app search. On macOS this builds `~/Applications/Claude Dictation Anywhere.app`, which Spotlight finds, and which has its own permissions, so allow them once more. The macOS app is new and has not yet been checked on a real Mac.

## 3. Linux extras

| Need | Why | Arch | Debian / Ubuntu |
|---|---|---|---|
| `input` group | read the shortcut key | `sudo usermod -aG input $USER` (log out and in) | same |
| `ydotool` + `ydotoold` | type the text | `sudo pacman -S ydotool` | `sudo apt install ydotool` |
| `wl-clipboard` or `xclip` | copy to the clipboard | `sudo pacman -S wl-clipboard` | `sudo apt install wl-clipboard` |
| AppIndicator extension (GNOME) | show the tray icon | usually preinstalled | `gnome-shell-extension-appindicator` |

`ydotoold` has to be running (for example `systemctl --user enable --now ydotool`, depending on your distribution). The settings page warns if it is not.

## 4. macOS extras

Under **System Settings → Privacy & Security**, allow the app that starts `claude-dictation-anywhere` (its own app, or your terminal) in:

- **Accessibility**: to type the text;
- **Input Monitoring**: to see the shortcut;
- **Microphone**: so Claude Code can record. The app asks on its first start; until you answer, Claude Code freezes at "keep holding…".

The settings page names the app to turn on and opens the right page in System Settings.

## 5. Check it

```bash
claude-dictation-anywhere --test 5
```

Speak for 5 seconds. It prints what it heard and types nothing. This sends one real dictation.
