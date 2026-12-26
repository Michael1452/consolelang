# ConsoleLang GUI

A Windows desktop terminal-controlling application with a custom command language, built with Python and Tkinter. It wraps everyday filesystem, system, and network operations behind a simple, friendly command syntax — with password protection, confirmation dialogs, and a customizable dark theme.

> **Platform:** Windows only.

---

## Table of Contents

- [Features](#features)
- [Requirements](#requirements)
- [Installation](#installation)
- [Running the App](#running-the-app)
- [Command Reference](#command-reference)
- [Aliases](#aliases)
- [Flags](#flags)
- [Password & Security](#password--security)
- [Settings & Customization](#settings--customization)
- [Configuration File](#configuration-file)
- [Building a Windows Executable](#building-a-windows-executable)
- [Project Structure](#project-structure)
- [How It Works](#how-it-works)
- [Troubleshooting](#troubleshooting)
- [License](#license)

---

## Features

- 🪟 **Windows-native** — auto-detects Windows and dispatches to the right built-in commands (`cmd`, `taskkill`, `tasklist`, `shutdown`, `powershell`, …).
- ⌨️ **Custom command language** — `list`, `dir`, `find`, `copy`, `move`, `extract`, `ping`, and 30+ more.
- 🔐 **Password protection** — SHA-256 hashed password required before running commands.
- ✅ **Confirmation dialog** — every command shows exactly what will be executed, then asks for confirmation.
- ⚡ **Flags** — `-a` (instant), `-p` (password bypass), `-s` (silent) for power users.
- 🎨 **Full theme customization** — fonts and 7 color slots, editable from the app.
- 📚 **Command sidebar** — hover a command for usage; click to insert it into the prompt.
- 📊 **Progress & status** — indeterminate progress bar and status messages during execution.
- 💾 **Persistent state** — remembers window size/position, split position, font, colors, and password hash.
- 🖱️ **Working directory picker** — choose a starting folder every time the app launches.
- 🔒 **Locked output language** — child processes run with `LANG=en_US.UTF-8` / `PYTHONIOENCODING=utf-8` and `chcp 437` prepended to `cmd` calls, so output stays consistent on any Windows locale.

---

## Requirements

- **Windows 10 or later** (Windows 11 recommended)
- **Python 3.8+** with **Tkinter** (included in the standard python.org installer — make sure *"tcl/tk and IDLE"* is checked during install)
- **Optional:** `curl` on `PATH` for the `download` command (Windows 10 1803+ ships with `curl.exe`; otherwise the app falls back to PowerShell's `Invoke-WebRequest`)

No third-party Python packages are required.

---

## Installation

```powershell
# 1. Clone or download the file
git clone <your-repo-url>
cd <your-repo>

# 2. Confirm Tkinter is available
python -c "import tkinter; print('OK')"

# 3. Run it
python consolelang_gui.py
```

There is no `pip install` step.

---

## Running the App

```powershell
python consolelang_gui.py
```

On launch:

1. A **folder picker** opens — choose the directory you want to work in (defaults to the current directory).
2. The main window appears with:
   - **Left sidebar** — list of available commands (hover for tooltip, click to insert).
   - **Right panel** — input prompt (`cl>`), console output, progress bar, and status.
   - **⚙️ button** — open settings.
   - **Run button** — execute the command in the prompt (or press **Enter**).

---

## Command Reference

Commands are case-insensitive. Flags (`-a`, `-p`, `-s`) may appear anywhere.

| Command | Args | Description | Windows mechanism |
|---|---|---|---|
| `help` | 0 | Show the help menu | internal |
| `list` | 0 | List files/folders in current directory | `cmd /c dir` |
| `dir [path]` | 0 or 1 | Change working directory. No args → parent. `dir ~` → home | internal (`os.chdir`) |
| `find <text>` | 1 | Find files/folders containing text in name | `cmd /c dir /s /b *text*` |
| `open <file>` | 1 | Open file with default app | `os.startfile` |
| `remove <name>` | 1 | Permanently delete file/folder | internal (`os.remove` / `shutil.rmtree`) |
| `copy <src> <dst>` | 2 | Copy file or folder | internal (`shutil.copy2` / `copytree`) |
| `move <src> <dst>` | 2 | Move or rename | internal (`shutil.move`) |
| `mkdir <name>` | 1 | Create a directory | internal (`os.makedirs`) |
| `cat <file>` | 1 | Print file contents | internal |
| `download <url>` | 1 | Download file from URL (auto-adds `https://`) | `curl -L --fail -o <name> <url>`, fallback to `powershell Invoke-WebRequest` |
| `extract <file> [dir]` | 1 or 2 | Extract `.zip` or `.tar` archive | internal (`zipfile` / `tarfile`) |
| `kill <exe>` | 1 | Force-kill a running process | `taskkill /f /t /im <exe>` |
| `ps` | 0 | List running processes | `tasklist` |
| `ip` | 0 | Show local hostname + IP | internal (`socket`) |
| `sysinfo` | 0 | OS, architecture, Python version | internal (`platform`) |
| `pwd` | 0 | Print working directory | internal |
| `echo <text>` | 0+ | Print text | internal |
| `clear` | 0 | Clear the console | internal |
| `date` | 0 | Current date & time | internal |
| `df` | 0 | Disk usage (total / used / free) | internal (`shutil.disk_usage`) |
| `ping <host>` | 1 | Send 4 ICMP pings | `ping -n 4 <host>` |
| `restart` | 0 | Restart the machine | `shutdown /r /t 0` |
| `shutdown` | 0 | Power off the machine | `shutdown /s /t 0` |
| `sleep` | 0 | Suspend / sleep | `rundll32.exe powrprof.dll,SetSuspendState 0,1,0` |
| `lock` | 0 | Lock the screen | `rundll32.exe user32.dll,LockWorkStation` |
| `whoami` | 0 | Current logged-in user | internal |
| `hostname` | 0 | Computer network name | internal |
| `env` | 0 | Dump all environment variables | internal |

> ⚠️ `restart`, `shutdown`, `sleep`, and `lock` act on the whole machine — they go through the confirmation dialog and password check by default. Running the app (or its `.exe`) **as Administrator** is recommended for these commands.

---

## Aliases

Short or familiar names map to canonical commands:

| Alias | → | Alias | → | Alias | → |
|---|---|---|---|---|---|
| `cd`, `chdir` | `dir` | `ls`, `ll`, `la` | `list` | `rm`, `del`, `erase`, `delete` | `remove` |
| `cp` | `copy` | `mv` | `move` | `md` | `mkdir` |
| `type`, `read` | `cat` | `whereami` | `pwd` | `wget`, `curl` | `download` |
| `reboot` | `restart` | `poweroff` | `shutdown` | `suspend` | `sleep` |
| `pkill`, `taskkill` | `kill` | `start` | `open` | `where`, `locate` | `find` |
| `tasklist` | `ps` | `ifconfig`, `ipconfig` | `ip` | `cls` | `clear` |
| `diskspace` | `df` | `unzip`, `untar` | `extract` | | |

---

## Flags

Append to any command to change its behavior:

| Flag | Effect |
|---|---|
| `-a` | **Instant execution** — skip the confirmation dialog |
| `-p` | **Password bypass** — skip the password prompt for the rest of the session (requires the session to be verified first) |
| `-s` | **Silent mode** — skip the progress bar / status updates |

Flags can be combined: `list -as`, `ping example.com -aps`.

Each flag can be **disabled globally** in Settings — trying to use a disabled flag returns an error.

---

## Password & Security

- **First protected command** — the app asks you to **set a password** (typed twice to confirm).
- **Subsequent commands** — the confirmation dialog asks for the password.
- **Storage** — the password is stored as a **SHA-256 hash** in `consolelang.json` next to the script. Plaintext is never written.
- **Session verification** — once you authenticate successfully, the session is marked verified and `-p` will bypass further prompts until you close the app.

> **Note:** SHA-256 without a salt is adequate for casual protection but is not cryptographic-grade for high-security use. This app is intended for personal / trusted-machine use. Do not store critical passwords with it.

### Bypassing everything

`-a -p` executes the command with **no confirmation dialog and no password check**. Use with care.

---

## Settings & Customization

Click the **⚙️** button in the prompt bar to open **Settings & Customization**.

### General tab
Toggle which flags are allowed:

- ✅ **Allow `-a`** — Instant execution without confirmation
- ✅ **Allow `-p`** — Password bypass on verified session
- ✅ **Allow `-s`** — Silent mode (skip progress bar)

Disable a toggle, and any future use of that flag is rejected with an error.

### Appearance tab

**Font Settings**
- Family (Consolas, Courier New, Fira Code, Ubuntu Mono, Monospace)
- Size (8–30)

**Color Palette** — 7 color slots, each with a swatch and a color picker:

| Slot | What it colors |
|---|---|
| Background Color | Console background |
| Default Text Color | Regular text + cursor |
| User Command Color | The `> command` line |
| System Messages Color | `[System] ...` messages |
| Error Messages Color | Errors |
| Warning Messages Color | Cancellations / warnings |
| Success Messages Color | `✓ Success` lines |

Settings are saved to `consolelang.json` and applied immediately.

---

## Configuration File

`consolelang.json` is created in the same folder as `consolelang_gui.py` (or next to the `.exe` if you apply the portable-config snippet below) on first run or first save.

```json
{
  "password_hash": "<sha256-hex>",
  "settings": {
    "allow_a": true,
    "allow_p": true,
    "allow_s": true,
    "win_x": 100, "win_y": 80,
    "win_w": 950, "win_h": 650,
    "sash_pos": 220,
    "font": { "family": "Consolas", "size": 11 },
    "colors": {
      "bg": "#1e1e1e",
      "fg": "#d4d4d4",
      "user_cmd": "#569cd6",
      "system": "#4ec9b0",
      "error": "#f44747",
      "warning": "#dcdcaa",
      "success": "#89d185"
    }
  }
}
```

- **Delete `password_hash`** to reset the password (the next protected command will prompt you to set a new one).
- **Delete the whole file** to factory-reset everything (colors, font, window position, password, flag toggles).

---

## Building a Windows Executable

Use **PyInstaller** to package the app into a standalone `.exe` that runs on any Windows machine without Python installed.

### 1. Install PyInstaller

```powershell
pip install pyinstaller
```

### 2. Optional — portable config path

By default, when PyInstaller freezes a script, `__file__` points into a temporary extraction folder, so `consolelang.json` would be written there and lost. To keep it next to the `.exe`, replace this line:

```python
HERE = os.path.dirname(os.path.abspath(__file__))
```

with:

```python
if getattr(sys, "frozen", False):
    HERE = os.path.dirname(sys.executable)
else:
    HERE = os.path.dirname(os.path.abspath(__file__))
```

### 3. Build

```powershell
pyinstaller --onefile --windowed --name ConsoleLang consolelang_gui.py
```

Flags:

| Flag | Purpose |
|---|---|
| `--onefile` | Produce a single self-contained `ConsoleLang.exe` (slower startup) |
| `--windowed` | Hide the console window — **required** for a GUI app |
| `--name ConsoleLang` | Set the output exe name |
| `--icon app.ico` | (optional) custom icon |
| `--collect-all tkinter` | (rarely needed) force-include all Tk data files if Tk fails to load |

### 4. Result

```
dist\
└── ConsoleLang.exe     ← single-file, ready to distribute
```

If you prefer a **faster-starting** build (recommended for larger apps), drop `--onefile`:

```powershell
pyinstaller --windowed --name ConsoleLang consolelang_gui.py
```

This produces `dist\ConsoleLang\ConsoleLang.exe` along with its dependency DLLs and Tk data folders — ship the whole `ConsoleLang` folder.

### 5. Antivirus note

Single-file PyInstaller binaries are sometimes flagged as false positives. If that happens:

- Use `--onedir` (folder build) instead of `--onefile`, or
- Sign the executable with a code-signing certificate, or
- Add the `dist\` folder to your AV exclusion list for testing.

### 6. Administrator privileges (optional)

Some commands (`restart`, `shutdown`, `kill` for other users' processes) require elevation. To request elevation:

- **Right-click** the `.exe` → **Run as administrator**, **or**
- Add a manifest via `--uac-admin` to the PyInstaller command:

  ```powershell
  pyinstaller --onefile --windowed --uac-admin --name ConsoleLang consolelang_gui.py
  ```

  This triggers the UAC prompt every launch.

---

## Project Structure

```
.
├── consolelang_gui.py     # The whole application (single file)
├── consolelang.json       # Auto-generated config (created at runtime)
└── README.md              # This file
```

Everything lives in `consolelang_gui.py`:

| Section | Responsibility |
|---|---|
| OS detection & DPI fix | `IS_WINDOWS` flag, `ctypes.windll.shcore.SetProcessDpiAwareness(1)` |
| Defaults & metadata | `DEFAULT_COLORS`, `DEFAULT_FONT`, `COMMAND_INFO`, `COMMANDS`, `ALIASES` |
| `ToolTip` | Hover popup for the sidebar labels |
| `tokenize`, `parse` | Turn a typed line into `(cmd, args, flags)` |
| `translate` | Map a command to a native argv (`["cmd","/c","dir"]`, `["taskkill", …]`, …) or `None` if handled internally |
| `load_config` / `save_config` | Read/write `consolelang.json` |
| `execute` | Run a command (Python handler or `subprocess.run`) |
| `SettingsWindow` | ⚙️ dialog with flag toggles + font/color editors |
| `ConfigDialog` | Confirmation + password dialog |
| `ConsoleApp` | Main window, sidebar, prompt, console, threading |
| `__main__` | Launch `ConsoleApp().mainloop()` |

---

## How It Works

1. **Parse** — `tokenize()` splits the line respecting quoted strings; `parse()` extracts flags (`-aps`), resolves aliases, and validates argument counts.
2. **Translate** — `translate()` either returns `None` (the command is handled purely in Python: `dir`, `remove`, `sysinfo`, `df`, `extract`, …) or a Windows-native argv (`["cmd","/c","dir"]`, `["taskkill","/f","/t","/im", …]`, `["shutdown","/r","/t","0"]`).
3. **Authorize** — `run_command()` checks flag toggles, opens `ConfigDialog` (or `simpledialog` with `-a`) to confirm the command and verify the password.
4. **Execute** — `_do_execute()` disables the Run button, starts the progress bar (unless `-s`), and spawns a **worker thread** that calls `execute()`.
5. **Poll** — the main thread polls a `queue.Queue` every 100 ms (`_poll()`) and prints the result with the correct color tag (`success`, `error`, `system`, `warning`, `user_cmd`).
6. **Persist** — on window close, `_on_close()` writes window geometry, splitter position, and any pending settings into `consolelang.json`.

Because execution runs on a worker thread, the UI stays responsive for long commands (up to a 900-second subprocess timeout). On Windows, `subprocess.run` is invoked with `creationflags = CREATE_NO_WINDOW` (`0x08000000`) so no black console flashes for `tasklist`, `ping`, `curl`, etc.

---

## Troubleshooting

| Symptom | Cause | Fix |
|---|---|---|
| `ModuleNotFoundError: No module named 'tkinter'` | Tkinter not installed | Re-run the Python installer and check **"tcl/tk and IDLE"**, or install from python.org's official installer. |
| Sidebar shows nothing / collapses to zero width | Corrupted `sash_pos` in config | Delete `consolelang.json`. The app already guards against this (`sash_pos < 50 → 220`) but a manual edit could still break it. |
| Password dialog keeps asking | You used a command that requires confirmation but haven't verified the session yet | Complete any dialog once — `session_verified` is set, so `-p` works for the rest of the session. |
| `-a`, `-p`, or `-s` rejected | Toggle disabled in Settings | Open ⚙️ → General → re-enable the flag. |
| `download` fails | `curl` missing **and** PowerShell fallback blocked by policy | Ensure `curl.exe` is on `PATH` (`where curl`), or adjust PowerShell execution policy. |
| `extract` says "Unsupported archive format" | File isn't a valid `.zip` or `.tar*` | Verify with `file <name>` or try opening with 7-Zip. Only ZIP and TAR (gzip / bzip2 / xz) are supported. |
| `restart` / `shutdown` silently fails | Insufficient privileges | Run the app (or the `.exe`) **as Administrator**. |
| `lock` does nothing | `rundll32` was blocked by group policy | Run as admin, or use `Win+L` manually. |
| Font/color changes don't apply | Didn't press **Save & Apply** | Click **Save & Apply** in the Settings window. |
| `consolelang.json` corrupts | Manual edit broke JSON | Delete it — the app recreates defaults. Password will need to be reset. |
| Frozen `.exe` can't find `consolelang.json` | PyInstaller runs from a temp dir | Apply the portable-config snippet in [Building a Windows Executable](#building-a-windows-executable) step 2. |
| `.exe` flagged by antivirus | PyInstaller single-file false positive | Use `--onedir`, or sign the exe, or add an AV exclusion. |
| **Chcp / garbled output** in `list` or `find` | `chcp 437` couldn't run | Ensure `cmd.exe` is on `PATH`. The app prepends `chcp 437 >nul &&` to `cmd /c` calls to force English codepage output. |
| `ping` says "Request timed out" | Windows Firewall blocks ICMP | Allow ICMP echo in Windows Defender Firewall, or use `ping -t` from an elevated prompt to test. |

---

## License

MIT License — see `LICENSE` (add one if you don't have it yet).

```
Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software...
```

---

## Credits

Built with Python's standard library — `tkinter`, `subprocess`, `threading`, `hashlib`, `zipfile`, `tarfile`, `socket`, `platform`, `shutil`, `ctypes`, and friends. Targets **Windows 10/11** exclusively.
