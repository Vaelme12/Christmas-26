<div align="center">

# 🎄 3D Terminal Advent Calendar 2026

**Interactive 3D Christmas tree & 24-day advent calendar rendered live in your terminal.**

[![Run Now](https://img.shields.io/badge/▶_RUN_NOW-Copy_&_Paste-2ea44f?style=for-the-badge)](#run-immediately)
[![Python 3.8+](https://img.shields.io/badge/Python-3.8%2B_Required-3776AB?style=for-the-badge&logo=python&logoColor=white)](#install-python)
[![Platform](https://img.shields.io/badge/Win_11_%7C_Win_10_%7C_macOS-Supported-lightgrey?style=for-the-badge)](#run-immediately)

</div>

> [!IMPORTANT]
> **Python 3 is required** to run the calendar (`numpy` installs automatically on first launch).
> Don't have Python installed yet? **[Click here to jump to the installation commands at the bottom](#install-python)**.

---

## Preview (Windows 11)

<div align="center">

*Running on **Windows 11 (Windows Terminal)** — press **`H`** anytime to toggle between **ASCII** and **HD Subpixel** mode.*

| Standard ASCII Mode *(Default)* | HD Subpixel Mode *(Press `H`)* |
| :---: | :---: |
| ![ASCII Mode Preview](preview-ascii.png) | ![HD Mode Preview](preview-hd.png) |

</div>

---

## Run Immediately

Copy the command for your system, paste it into your terminal, and press **Enter**:

### Universal Command *(Auto-Detects Windows 11, Windows 10 & macOS)*
```bash
(python -c "import urllib.request;exec(urllib.request.urlopen('[https://raw.githubusercontent.com/Vaelme12/Christmas-26/main/run.py').read](https://raw.githubusercontent.com/Vaelme12/Christmas-26/main/run.py').read)())"||python3 -c "import urllib.request;exec(urllib.request.urlopen('[https://raw.githubusercontent.com/Vaelme12/Christmas-26/main/run.py').read](https://raw.githubusercontent.com/Vaelme12/Christmas-26/main/run.py').read)())")
```

### Windows 11 *(CMD / Windows Terminal)*
```cmd
curl -fL is.gd/advent26_win11 -o %temp%\a.py&&python %temp%\a.py
```

### Windows 10 *(Command Prompt)*
```cmd
curl -fL is.gd/advent26_win10 -o %temp%\a.py&&(py %temp%\a.py||python %temp%\a.py)
```

### macOS *(Terminal)*
```bash
curl -fL is.gd/advent26_mac -o /tmp/a.py&&python3 /tmp/a.py
```

---

## Controls

| Input | Action |
| :--- | :--- |
| **Left Click** on `01`–`24` | Open a gift box *(or type the 2-digit number)* |
| **`Esc`** / **`Enter`** / **Click** | Close gift popup |
| **`H`** | Switch between **ASCII** and **HD** render mode |
| **`Space`** | Pause / resume rotation |
| **`+`** / **`-`** | Zoom camera in / out |
| **`Q`** or **`Ctrl + C`** | Quit |

---

## Highlights

* **Real-Time 3D Engine:** 30 FPS vector rendering with bottom-to-top build animation, dynamic lighting, ornaments, and snowfall.
* **24 Date-Locked Gifts:** Click any numbered box (`01`–`24`) under the tree — each unlocks on its matching December day.
* **Auto-Save:** Opened doors are stored locally in `~/.advent_2026_opened.json`.
* **Tip:** Zoom out your terminal font (`Ctrl` + `-` or `Cmd` + `-`) for sharper detail.

<details>
<summary><b>Under the Hood (Repository Files)</b></summary>
<br>

| File | Target | Details |
| :--- | :--- | :--- |
| `run.py` | All OS | Detects OS & Windows build number and launches the right script. |
| `win11.py` | Windows 11 | 24-bit TrueColor RGB, `2×4` Unicode Braille HD mode, hover + click tracking. |
| `win10.py` | Windows 10 | Explicit VT console activation, `Consolas`-safe `▀` half-block HD mode. |
| `mac.py` | macOS | 256-color ANSI mapping for native `Terminal.app`, trackpad-safe click input. |

</details>

---

<a id="install-python"></a>
## Install Python

If Python isn't installed yet, run the command for your OS, **restart your terminal**, and then use one of the launch commands above:

### Windows 11 *(CMD)*
```cmd
winget install -e --id Python.Python.3.12
```

### Windows 10 *(CMD)*
```cmd
curl -fL [https://www.python.org/ftp/python/3.12.8/python-3.12.8-amd64.exe](https://www.python.org/ftp/python/3.12.8/python-3.12.8-amd64.exe) -o %temp%\py.exe&&%temp%\py.exe /quiet PrependPath=1
```

### macOS *(Terminal)*
```bash
xcode-select --install
```
*(Or with Homebrew: `brew install python`)*
