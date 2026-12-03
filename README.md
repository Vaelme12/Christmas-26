<div align="center">

# 🎄 3D Terminal Advent Calendar 2026

**Real-time 3D Christmas tree & interactive 24-day advent calendar rendered directly in your terminal.**

[![Python](https://img.shields.io/badge/Python-3.8%2B-3776AB?style=for-the-badge&logo=python&logoColor=white)](#install-python)
[![Windows 11](https://img.shields.io/badge/Windows_11-TrueColor_&_Braille-0078D4?style=for-the-badge&logo=windows11&logoColor=white)](#platform-specific-commands)
[![Windows 10](https://img.shields.io/badge/Windows_10-Legacy_VT_Support-0078D4?style=for-the-badge&logo=windows&logoColor=white)](#platform-specific-commands)
[![macOS](https://img.shields.io/badge/macOS-256--Color_ANSI-000000?style=for-the-badge&logo=apple&logoColor=white)](#platform-specific-commands)

</div>

> [!IMPORTANT]
> **🐍 Python 3 is required** to run the calendar (`numpy` is installed automatically on first launch).
> Don't have Python installed yet? **[👉 Click here to jump to the installation commands at the bottom](#install-python)**.

---

## 🖥️ Preview

```text
          .        *         +              .            *
                         #   #
        .               * ### *         .          *
                       /o..*..o\
                      /..*...o..\                 *
            *        /o....*....o\
                    /..o...*...o..\        .
                   /o....*...o....o\
                  /..*..o.....o..*..\
                 [01] [04] [07] [12]
               ..::[15]::[19]::[24]::..
────────────────────────────────────────────────────────────
Adventkalender 03.12.2026 | Klick auf Paeckchen 01-24
Rotation 142.50 deg   Geoeffnet: 3/24   [H] ASCII  [+/-] Zoom
```

---

## 🚀 Quick Start

### ⚡ Universal One-Liner (Auto-Detects OS)
Automatically detects **Windows 11**, **Windows 10**, or **macOS** and launches the matching build:

```bash
(python -c "import urllib.request;exec(urllib.request.urlopen('[https://raw.githubusercontent.com/Vaelme12/Christmas-26/main/run.py').read](https://raw.githubusercontent.com/Vaelme12/Christmas-26/main/run.py').read)())"||python3 -c "import urllib.request;exec(urllib.request.urlopen('[https://raw.githubusercontent.com/Vaelme12/Christmas-26/main/run.py').read](https://raw.githubusercontent.com/Vaelme12/Christmas-26/main/run.py').read)())")
```

### 🎯 Platform-Specific Commands

| Operating System | Terminal | Command |
| :--- | :--- | :--- |
| **🪟 Windows 11** | CMD / Windows Terminal | `curl -fL is.gd/advent26_win11 -o %temp%\a.py&&python %temp%\a.py` |
| **🪟 Windows 10** | Command Prompt (`cmd.exe`) | `curl -fL is.gd/advent26_win10 -o %temp%\a.py&&(py %temp%\a.py\|\|python %temp%\a.py)` |
| **🍎 macOS** | Terminal.app / iTerm2 | `curl -fL is.gd/advent26_mac -o /tmp/a.py&&python3 /tmp/a.py` |

---

## ✨ Features

* **🌲 Real-Time 3D Engine:** Vector-based 3D rendering at 30 FPS with bottom-to-top build animation, dynamic directional lighting, specular ornaments, and 3D snowfall.
* **🎁 24 Interactive Gift Boxes:** Click directly on any numbered gift (`01`–`24`) arranged beneath the tree branches to open daily ASCII surprises.
* **📅 Real-Time Date Lock:** Doors unlock strictly on their corresponding December date (`Dec 1` – `Dec 24`). Future boxes stay locked until their day arrives.
* **🔍 Dual Render Modes:** Switch live between classic shaded **ASCII** characters and high-density **HD Subpixel** mode (`H`).
* **💾 Local Progress Persistence:** Opened doors are saved automatically so progress carries over between sessions.

---

## 🎮 Controls

| Input | Action |
| :--- | :--- |
| **🖱️ Left Click** on `01`–`24` | Open a gift box |
| **`01` – `24`** *(Keyboard)* | Open a gift box by typing its 2-digit number |
| **`Esc`** / **`Enter`** / **Click** | Close an open gift popup |
| **`H`** | Toggle between **ASCII** and **HD** render mode |
| **`Space`** | Pause or resume 3D rotation |
| **`+`** / **`-`** | Zoom camera in or out |
| **`Q`** or **`Ctrl + C`** | Quit cleanly and restore terminal cursor |

---

## 🏗️ Repository Architecture

Each platform uses a dedicated build to avoid terminal escape-sequence conflicts and font rendering issues:

| File | Target Platform | Technical Implementation |
| :--- | :--- | :--- |
| `run.py` | **All Platforms** | Lightweight bootstrapper that detects the OS/Windows build number and executes the right script. |
| `win11.py` | **Windows 11** | 24-bit TrueColor RGB, `2×4` Unicode Braille HD mode, SGR mouse hover + click tracking. |
| `win10.py` | **Windows 10** | Explicit `STD_OUTPUT_HANDLE` Virtual Terminal activation, `Consolas`-safe `▀` half-block HD mode, anti-freeze input polling. |
| `mac.py` | **macOS** | RGB-to-256-color ANSI quantization for native `Terminal.app` compatibility, trackpad-safe click tracking, PEP 668 `pip` fallback. |

---

## 💡 Tips & Storage

* **Higher Resolution:** Zoom out your terminal font (`Ctrl` + `-` on Windows or `Cmd` + `-` on macOS) — the viewport dynamically recalculates to fill the window without scrolling.
* **Save File Location:** Opened doors are stored in `~/.advent_2026_opened.json`. Delete this file to reset your calendar progress.

---

<a id="install-python"></a>
## 🐍 Installing Python

If `python` or `python3` is not installed yet, run the command for your operating system below, **restart your terminal**, and then run the Quick Start command:

### 🪟 Windows 11 (CMD)
```cmd
winget install -e --id Python.Python.3.12
```

### 🪟 Windows 10 (CMD)
```cmd
curl -fL [https://www.python.org/ftp/python/3.12.8/python-3.12.8-amd64.exe](https://www.python.org/ftp/python/3.12.8/python-3.12.8-amd64.exe) -o %temp%\py.exe&&%temp%\py.exe /quiet PrependPath=1
```

### 🍎 macOS (Terminal)
```bash
xcode-select --install
```
*(Or via Homebrew if installed: `brew install python`)*
