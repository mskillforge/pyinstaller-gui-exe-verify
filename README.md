# pyinstaller-gui-exe-verify

An [Agent Skill](https://github.com/anthropics/skills) for verifying that a PyInstaller-packaged Windows GUI application **actually starts** — catching the silent startup crashes that `exit code 0` builds hide.

## What it does

- **Boot-check packaged EXEs**: launch the built exe, capture stdout/stderr, and detect the classic "build succeeded but app dies at import time" failures (missing hidden import, missing data file, DLL conflict, antivirus quarantine)
- **One-file vs one-dir diagnosis**: knows the temp-extraction directory trap for `onefile` builds (`sys._MEIPASS`), why console-less GUI apps swallow tracebacks, and how to capture them anyway
- **Spec hygiene**: flags `console=True` in a GUI release build, missing `--hidden-import` entries, UPX breakage, and resource paths that only work in dev
- **AV/EDR false-positive triage**: distinguishes signature-based quarantine from real crashes, and the safe rebuild order

## Why

PyInstaller GUI builds fail differently from console apps: with `console=False` the traceback is written nowhere, the process exits with a code that CI treats as success, and the developer only finds out when a customer double-clicks and nothing happens. This skill encodes the verification loop — instrumented boot capture, log-file assertions, retry-on-AV-delay — so the agent closes that gap automatically.

## Install

```bash
npx skills add mskillforge/pyinstaller-gui-exe-verify
```

Or copy the `pyinstaller-gui-exe-verify/` folder into your agent's skills directory:

- Claude Code / OpenCode: `~/.claude/skills/` (project: `.claude/skills/`)
- Codex CLI and other agents: your agent's skills folder

## Usage

Just ask your agent:

> "The exe you just built — verify it actually launches before shipping"
> "Customers say the packaged app flashes and closes, find out why"
> "Build with PyInstaller and prove it boots"

## Buy & Support

Free and open source. If this skill catches even one silent startup crash before your customers do, it paid for itself:

**[Get PyInstaller GUI Exe Doctor — $9](https://ko-fi.com/s/850829a761)** · or all 3 engineering skills in the **[Bundle — $29](https://ko-fi.com/s/b59be60d0c)** (save $4 vs buying separately).

## License

MIT — see [LICENSE](LICENSE).
