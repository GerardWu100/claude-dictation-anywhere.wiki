# FAQ

**Is it really free?**
It uses the dictation included with your Claude subscription. Anthropic's docs say transcription doesn't consume Claude messages or tokens and doesn't count toward `/usage`. The app never sends a prompt.

**How does it compare with Wispr Flow?**
Wispr Flow is a polished paid app: Pro is about \$15 a month, and the free tier is capped at 2,000 words a week. It lists Mac, Windows, iPhone, and Android, but no Linux app. Claude Dictation Anywhere costs nothing beyond a Claude subscription and runs on Linux. It is a small, unofficial tool without Wispr's extra features.

**Where does my audio go?**
To Anthropic, exactly as when you use `/voice` inside Claude Code, under your account's data settings. Transcript history stays on your computer.

**Can this get my Claude account in trouble?**
The app uses only the official, unmodified `claude` program, with your login inside it, and sends one ordinary dictation per key press. It never reads your token or calls Anthropic directly. Anthropic's consumer terms limit automated access, though, and Anthropic hasn't endorsed this use, so use your own judgment.

**Does it bundle Claude Code?**
No. It finds the `claude` on your system: on PATH or in the usual install folders. You can also set a path in `settings.toml`.

**Windows?**
Not yet.
