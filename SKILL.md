---
name: pyinstaller-gui-exe-verify
description: Verify and harden PyInstaller-built Windows GUI executables (Tkinter/PyQt/PySide/wxPython). Verify an exe actually launches and shows a window, diagnose silent startup failures / crashes / "MainWindowHandle is 0", embed large external dependencies (ffmpeg, models, runtimes) into a true single-file exe, recover source from PYZ archives, and port missing runtimes into a managed interpreter. Use when the user says the exe does nothing on double-click / shows no window / crashes, asks how to confirm the exe works, sees "MainWindowHandle 0" for a onefile exe, gets "missing ffmpeg/dependency" on another machine, needs a true single-file deliverable, or must recover source from a built exe.
license: MIT
version: 1.0.0
metadata:
  category: python-packaging
---

# PyInstaller GUI exe Verification and Troubleshooting

## The core trap (read first, or you WILL misdiagnose)

A PyInstaller `onefile` exe runs as **two processes**:

| Process | Role | Window |
|---|---|---|
| Bootloader | unpacks to `_MEIxxxxxx`, spawns the child | `PyInstallerOnefileHiddenWindow` (hidden by design) |
| **Real app process** (child) | runs your Python code | **`TkTopLevel` / Qt window (the one users actually see)** |

### ❌ Wrong way (concludes "the program has no window")

```powershell
# This returns the BOOTLOADER: MainWindowHandle is always 0, title always empty
$p = Start-Process -FilePath app.exe -PassThru
$p.MainWindowHandle   # -> 0   false negative!
$p.MainWindowTitle    # -> ''  false negative!
```

Also: `Start-Process -RedirectStandardOutput/-RedirectStandardError` attaches console
pipes to a GUI process and **further interferes with window creation**, making the false
negative even more convincing.

### ✅ Correct ways

**Method 1: ShellExecute (equivalent to a real double-click), then find windows by PID**

```python
import ctypes, time
from ctypes import wintypes

shell32 = ctypes.windll.shell32
# Return value > 32 means success; 1 = fully detached from the parent,
# closest to what a real user double-click does
shell32.ShellExecuteW(None, 'open', exe_path, None, workdir, 1)
time.sleep(12)

user32 = ctypes.windll.user32

@ctypes.WINFUNCTYPE(ctypes.c_bool, wintypes.HWND, wintypes.LPARAM)
def cb(hwnd, lparam):
    pid = wintypes.DWORD()
    user32.GetWindowThreadProcessId(hwnd, ctypes.byref(pid))
    if pid.value == target_pid:
        n = user32.GetWindowTextLengthW(hwnd)
        buf = ctypes.create_unicode_buffer(n + 2)
        user32.GetWindowTextW(hwnd, buf, n + 2)
        cls = ctypes.create_unicode_buffer(256)
        user32.GetClassNameW(hwnd, cls, 256)
        rc = wintypes.RECT()
        user32.GetWindowRect(hwnd, ctypes.byref(rc))
        print(hwnd, cls.value, repr(buf.value),
              bool(user32.IsWindowVisible(hwnd)),
              rc.left, rc.top, rc.right-rc.left, rc.bottom-rc.top)
    return True

user32.EnumWindows(cb, 0)
```

**The pass criterion: a window with `class=TkTopLevel` and `IsWindowVisible=True` exists** —
not anything about the bootloader process.

**Method 2: check MainWindowHandle across all same-named processes**

```powershell
Get-Process | Where-Object { $_.ProcessName -like 'MyApp*' } |
  Select-Object Id, ProcessName, MainWindowHandle, MainWindowTitle
```

If **any** process has `MainWindowHandle != 0`, the app is fine.

### ⚠️ Three window-filtering traps (all hit in real testing)

**Trap 1: non-ASCII exe names break `tasklist /FI "IMAGENAME eq <name>.exe"`**
tasklist filtering and output depend on the console codepage; a non-ASCII image name
may match nothing → false "process never started". Use Win32 enumeration by image path instead:

```python
import ctypes, os
from ctypes import wintypes
k, ps = ctypes.windll.kernel32, ctypes.windll.psapi
arr = (wintypes.DWORD * 8192)(); need = wintypes.DWORD()
ps.EnumProcesses(arr, ctypes.sizeof(arr), ctypes.byref(need))
target = os.path.normcase(os.path.abspath(exe_path))
for pid in arr[:need.value // 4]:
    h = k.OpenProcess(0x1000, False, pid)          # PROCESS_QUERY_LIMITED_INFORMATION
    if not h: continue
    size = wintypes.DWORD(2048); buf = ctypes.create_unicode_buffer(2048)
    if k.QueryFullProcessImageNameW(h, 0, buf, ctypes.byref(size)):
        if os.path.normcase(buf.value) == target:   # hit
            ...
    k.CloseHandle(h)
```

**Trap 2: matching windows by title grabs other programs**
Anything containing your keyword qualifies — in real testing this caught
`class=Qt51514QWindowIcon title='<another Qt app>'` and a File Explorer window whose
path happened to contain the same words. **Ownership must be by PID**:
`GetWindowThreadProcessId(hwnd)` must land inside the target exe's PID set, then check
`IsWindowVisible(hwnd)` and size (`>300x200` filters out IME/tray/hidden windows).

**Trap 3: PowerShell `Add-Type` is blocked in restricted environments**
Error: `Command blocked for security: Add-Type compiles and loads .NET code at runtime`.
Use **Python ctypes + GDI screenshots** instead, zero third-party deps:
`GetWindowDC(hwnd)` → `CreateCompatibleBitmap` → `PrintWindow(hwnd, hdc, 0x2)`
(`PW_RENDERFULLCONTENT`) → `GetDIBits` → hand-write the BMP header to disk.
Qt windows generally capture fine via PrintWindow (observed non-black pixel ratio 0.97);
if < 0.1 (too dark), fall back to screen `BitBlt`
(`gdi32.BitBlt(dc, 0,0,w,h, GetDC(0), rc.left, rc.top, SRCCOPY)`).

**Important**: do "launch exe → wait for window → screenshot → close" **in one script
execution**. When split across two tool calls, the detached process started by ShellExecute
can be reaped between calls, and the second call finds no window.

---

## Diagnosing post-pack startup failure (no window / instant crash)

With `console=False`, GUI exe stdout/stderr are silently discarded — you need **on-disk logs**.

### Multi-path boot logging at the entry point

Under `frozen`, even `tempfile.gettempdir()` can fail, so try multiple paths:

```python
def _boot_log(msg):
    try:
        import time
        stamp = '[%s] %s\n' % (time.strftime('%H:%M:%S'), msg)
        cands = []
        try:
            cands.append(os.path.join(_base_dir(), 'app_boot.log'))  # exe dir is most reliable
        except Exception:
            pass
        for env in ('TEMP', 'TMP', 'LOCALAPPDATA'):
            v = os.environ.get(env)
            if v:
                cands.append(os.path.join(v, 'app_boot.log'))
        for p in cands:
            try:
                with open(p, 'a', encoding='utf-8') as f:
                    f.write(stamp)
                return
            except Exception:
                continue
    except Exception:
        pass
```

Instrument step by step: `import tkinter` → `import <each app module>` → `tk.Tk()` →
`App()` constructor → `mainloop started`. Wherever logging stops is your failing module/statement.

### Debug build with console=True

Copy the spec, set `console=True`, change `name`, build into a separate `--distpath`.
⚠️ **Never run the GUI debug build with `Start-Process -RedirectStandardOutput`** —
redirection interferes with the window. Run it directly in a terminal, or just read its
on-disk log.

### Common root causes

| Symptom | Root cause |
|---|---|
| Log stops at `import tkinter` | tcl/tk data not bundled → check `Analysis-00.toc` for `_tcl_data`/`_tk_data`/`tcl86t.dll`/`pyi_rth__tkinter` |
| Log stops at `tk.Tk()` | `pyi_rth__tkinter` cannot locate the tcl directory |
| Log stops at an app-module import | `hiddenimports` is missing that module |
| Process alive, bootloader window handle 0 | **Normal** — look at the child process |
| No log at all | Crash at the very top of the entry; or the log path is unwritable |

---

## Verifying bundle completeness

```powershell
# PYZ contents (grep the TOC text file)
Select-String -Path build\<name>\PYZ-00.toc -Pattern "^  \('config',"
# Binary/data dependencies
Select-String -Path build\<name>\Analysis-00.toc -Pattern "(_tkinter|tcl86|tk86|_tcl_data|_tk_data)"
# Missing-module warnings (filter POSIX noise: pwd/grp/fcntl/termios/posix/resource
# being absent on Windows is normal)
Get-Content build\<name>\warn-<name>.txt
```

Note: **the entry script (`main`) is not in the PYZ** — it lives in the PKG. Not finding
it there is normal.

---

## Appendix: recovering source from PyInstaller artifacts

The only path when the source is lost and only the exe remains.

### 1. Unpack the PYZ

`dist\<name>.exe_extracted\PYZ.pyz` (the `_extracted` dir exists only after the onefile
exe has run once)

```python
import marshal, zlib, struct, importlib.util

data = open('PYZ.pyz', 'rb').read()
assert data[:4] == b'PYZ\0'
# header: PYZ\0(4) + pyc magic(4) + TOC offset(4, big-endian)
toc_offset = struct.unpack('!I', data[8:12])[0]
toc = marshal.loads(data[toc_offset:])
# toc = [(name, (typecode, pos, length)), ...]

for name, (ty, pos, length) in toc:
    raw = data[pos:pos+length]
    if isinstance(raw, bytes) and raw[:2] == b'\x78\x9c':   # zlib
        raw = zlib.decompress(raw)
    co = marshal.loads(raw)          # code object
    # writing a .pyc requires a 16-byte header
    pyc = importlib.util.MAGIC_NUMBER + b'\0'*12 + marshal.dumps(co)
    open(name.replace('.', '/') + '.pyc', 'wb').write(pyc)
```

### 2. Disassembly (CPython 3.13 has no working decompiler)

`decompyle3` / `uncompyle6` **do not support 3.13**; the `pycdc` on PyPI is an unrelated
placeholder package. The workable route: `xdis` + `dis` disassembly, then manual
reconstruction.

```python
import dis
with open('gui.dis.txt', 'w', encoding='utf-8') as f:
    dis.dis(co, file=f, depth=100)
```

3.13-specific opcodes to recognize: `RETURN_CONST`, `LOAD_FAST_LOAD_FAST`,
`LOAD_FAST_AND_CLEAR`, `CALL_KW`, `BUILD_CONST_KEY_MAP`, `SET_FUNCTION_ATTRIBUTE`,
`MAP_ADD`, `ExceptionTable`, `MAKE_CELL`/`COPY_FREE_VARS`/`LOAD_DEREF` (closures).

---

## Appendix: porting missing runtimes into a managed interpreter

When a managed Python lacks tkinter/paho/openpyxl, transplant them from the exe's
`_extracted` directory. **Prerequisite: the `python3XX.dll` hash must match** (same
version, or the `.pyd` files won't load).

```powershell
$ex = "dist\<name>.exe_extracted"
$py = "<managed-python-dir>"
# tkinter package
Copy-Item "$ex\PYZ.pyz_extracted\tkinter" "$py\Lib\tkinter" -Recurse -Force
# native extension
Copy-Item "$ex\_tkinter.pyd" "$py\DLLs\" -Force
# tcl/tk shared libraries (into the interpreter root)
Copy-Item "$ex\tcl86t.dll","$ex\tk86t.dll" $py -Force
# tcl/tk script data (rename as shown)
Copy-Item "$ex\_tcl_data" "$py\tcl\tcl8.6" -Recurse -Force
Copy-Item "$ex\_tk_data"  "$py\tcl\tk8.6"  -Recurse -Force
# pure-Python packages (in .pyc form)
Copy-Item "$ex\PYZ.pyz_extracted\paho" "$py\Lib\site-packages\" -Recurse -Force
Copy-Item "$ex\PYZ.pyz_extracted\openpyxl" "$py\Lib\site-packages\" -Recurse -Force
```

Verify: `python -c "import tkinter; r=tkinter.Tk(); print(r.tk.call('info','patchlevel')); r.destroy()"`

---

## Appendix: embedding large external dependencies (ffmpeg / models / runtimes) into a true single file

**Symptom**: works on the dev machine; on any other machine: "missing FFmpeg / missing xxx".
Root cause is almost always one of two: ① only the exe was copied, `bin/` was left behind;
② the app was launched by double-clicking inside the zip (Windows extracts only the exe
to `%TEMP%`).

**❌ Do not stuff a 200MB+ exe in via `--add-binary`**: onefile unpacks the ENTIRE payload
to `_MEIPASS` on every launch — bloat plus slow startup (PyInstaller's zlib compression
ratio is also poor).

**✅ Correct approach: self-compressed blob + first-launch extraction + multi-path lookup (three fallback tiers)**

```python
# 1) Build time: LZMA-compress the large binary into a blob (242MB ffmpeg -> 57MB, ~4x, ~80s)
import lzma, shutil
with open(SRC, "rb") as fi, lzma.open(BLOB, "wb", preset=6) as fo:
    shutil.copyfileobj(fi, fo, length=8 << 20)
# also write a sha256 alongside, verified after extraction (corruption/tamper guard)
```

```python
# 2) Packaging
# --add-data "assets/ffmpeg.blob;assets"   +   --add-data "assets/ffmpeg.sha256;assets"
# Exclude redundant packages! PyInstaller's hook-imageio_ffmpeg drags in an 87MB stale ffmpeg:
#   --exclude-module imageio_ffmpeg --exclude-module imageio
```

```python
# 3) Runtime: three lookup tiers; a hit must actually execute -version
#    Tier 1 exe_dir/bin -> exe_dir -> tools/ -> ffmpeg/bin -> user cache -> _MEIPASS -> project bin
#    Tier 2 extract from embedded blob: prefer exe_dir/bin (if writable), else %LOCALAPPDATA%\<App>\bin
#    Tier 3 system PATH -> common install dirs -> winget dir glob -> imageio-ffmpeg
#
# Key points:
# - Pre-filter with "exists AND size > 1MB"; only then subprocess -version,
#   so you don't spawn a process per candidate
# - If the exe lives under %TEMP% (double-clicked inside a zip), treat as volatile
#   and extract to %LOCALAPPDATA% instead
# - After extracting to <exe_dir>/bin, next launch hits Tier 1 immediately — no re-extract
# - Cache the result in-process; expose repair() to clear and re-run for a GUI
#   "one-click fix" button / API
# - Exit code 5 = ACCESS_DENIED: the target file is held by antivirus/EDR software —
#   wait and retry, or pick another directory
```

**Deliverable shape**: ship a single `xx.exe` (96MB); first launch auto-extracts ffmpeg
(231MB, ~4–6s); no need to pre-populate `bin/`, and the docs say "auto-extracts on first run".

**Pair it with a user-facing GUI escape hatch**: a persistent status-bar button (red/green)
that opens a panel listing "every path actually searched + one-click auto-repair", plus the
same entry in the tray menu; every failure dialog must include the `searched` list, or
field support cannot self-diagnose.

**Acceptance test (mandatory)**: script a simulation of "a machine without the dependency" —
copy the release dir to a test dir, zero out `bin/xxx.exe`, launch the exe with `PATH` and
`LOCALAPPDATA` rewritten, assert `source == "extracted from embedded resource"` and that a
real transcode/load succeeds.

**Killing a onefile process must walk the process tree**: `Popen.pid` is the bootloader;
a bare `terminate()` leaves the real child holding the port. Give the backend a
`POST /api/system/shutdown` (`threading.Timer` + `os._exit`); the GUI requests it first and
falls back to `taskkill /F /T /PID <pid>` after a timeout.

**⚠️ The deletion trap under antivirus/EDR (observed in the field)**: with enterprise EDR
installed, files over ~5MB — and any exe just executed or just renamed — fail
`rm` / `os.remove` / `cmd del` / `robocopy /MIR` with `ACCESS_DENIED(5)`, but
**renaming (`mv`) always succeeds**. So in acceptance scripts every "cleanup" becomes:
**truncate/zero first, then attempt deletion, and on failure rename** — never let a cleanup
failure crash the whole script (`shutil.rmtree(..., ignore_errors=True)` leaves half a
directory behind, making the next `copytree` raise `FileExistsError` — use
`copytree(..., dirs_exist_ok=True)` instead).

---

## Appendix: build-time notes

- **Two top-level module sets with the same name conflict inside one exe**: e.g. the GUI's
  `config.py` vs the backend's `config.py` — PyInstaller dedupes by module name and keeps
  only one → rename one set (e.g. `app_config.py`) and update references; same-name modules
  (e.g. `main`) resolve by **`--paths` order**, so put the higher-priority directory first.
  Verify after packing: `import main; len(main.app.routes)` should hit the expected set.
- **When a GUI exe embeds a backend service**, let the exe self-start it via a flag
  (e.g. `--server`): `subprocess.Popen([sys.executable, "--server"])` — under frozen,
  `sys.executable` is the exe itself. Note that with `--windowed`, `sys.stdout/stderr` can
  be `None`; a server child that `print`s directly will raise, so redirect stdout/stderr to
  a log file (exe-dir `logs/server.log`) first.
- Directory ownership: under frozen, use `Path(sys.executable).parent` as the "runtime root"
  and `os.chdir()` there in the entry point, so `bin/`, `data/`, `logs/` all land next to
  the exe (decoupled from dev-mode paths).
- Write business modules into `hiddenimports` by hand (static analysis misses indirect imports).
  tkinter submodules too: `'tkinter.ttk','tkinter.scrolledtext','tkinter.messagebox','tkinter.filedialog'`.
- `excludes=['numpy','pandas','matplotlib','PIL','scipy']` slims the bundle significantly.
- Use `--distpath X --workpath Y` to isolate builds for A/B comparison.
- **Test scripts must pass the data directory explicitly**: apps commonly switch data dirs
  based on `frozen` (e.g. `%LOCALAPPDATA%\AppName`); running tests unfrozen writes elsewhere
  and never exercises the real path.

## Safety note

When writing acceptance tests for these apps, **do not delete/recreate inside the real user
directory `%LOCALAPPDATA%\<AppName>`**. Use an isolated sandbox under `%TEMP%` with an
explicit `base_dir=` parameter, so real user configurations are never destroyed.
