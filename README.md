<div align="center">

# 🛠️ My CLI Tools

**Lightweight command-line tools and small utility apps that automate everyday tasks on Windows.**

[![Platform](https://img.shields.io/badge/Platform-Windows%2010%20%7C%2011-0078D6?style=for-the-badge&logo=windows&logoColor=white)](#-requirements)
[![Languages](https://img.shields.io/badge/Languages-C%20%7C%20Python%20%7C%20Batch-4B8BBE?style=for-the-badge)](#-tech-stack)
[![Status](https://img.shields.io/badge/Status-Active-brightgreen?style=for-the-badge)](https://github.com/minhtrong67/my-cli-tools)

[Tools](#-tools) •
[Requirements](#-requirements) •
[Repository structure](#-repository-structure) •
[Troubleshooting](#-troubleshooting) •
[Disclaimer](#%EF%B8%8F-disclaimer)

</div>

---

## 📖 Overview

**My CLI Tools** is a small collection of utilities for Windows that solve common problems quickly: renaming files from the right-click menu, scheduling a shutdown, converting files, downloading audio and opening a terminal where you need it.

Every tool follows the same goals: **simple, fast, light on resources and ready to use.**

---

## 🧰 Tools

| Tool | Folder | Tech | Interface | Highlights |
| ---- | ------ | ---- | --------- | ---------- |
| 🏷️ **Random Rename** | [`random-rename`](./random-rename) | Python + CustomTkinter | Context menu + GUI | One-click random rename from Explorer, configurable length, charset, prefix and suffix. |
| ⏰ **Shutdown Scheduler** | [`shutdown-scheduler`](./shutdown-scheduler) | C (Win32 API) | Native GUI | About 450 KB, near-zero RAM, fixed-time or countdown, daily repeat, tray notice, bilingual UI. |
| 🎵 **MP3 Downloader** | [`mp3-downloader`](./mp3-downloader) | Python (`yt-dlp` + `ffmpeg`) | Interactive CLI | Best-quality audio to MP3 with metadata, progress bar and multiple links. |
| 🔄 **File Converter** | [`file-converter`](./file-converter) | — | — | File format conversion utility. |
| 💻 **Open in Terminal Shortcut** | [`open-in-terminal-shortcut`](./open-in-terminal-shortcut) | — | — | Shortcut for opening a terminal in the current location. |

> 📝 The descriptions of **File Converter** and **Open in Terminal Shortcut** are based on folder names only. Please fill in the details.

---

### 🏷️ Random Rename

Adds a **Random Rename** entry to the Windows Explorer right-click menu. Select a file or folder and it is renamed instantly in the background, with no command window.

**Features**

- **One-click use**: right-click a file or folder → **Random Rename**.
- **No administrator rights**: installs into the current user's registry (`HKCU`) only.
- **Modern settings window** (CustomTkinter) with live preview:
  - Character set: digits, letters, alphanumeric or a custom charset
  - Case: lowercase, UPPERCASE or MiXeD
  - Random string length via slider
  - Optional prefix and suffix (for example `IMG_a8f3k2z9`)
  - Keep or drop the original file extension
  - Use one shared name when renaming multiple selected files

**Install**

1. Put the `random-rename` folder in a permanent location, for example `C:\Tools\random-rename`.
2. Run `install.bat` to register the context menu entry.
3. Run `configure_settings.bat` to adjust options, then click **Save**.
4. Run `uninstall.bat` to remove the menu entry.

---

### ⏰ Shutdown Scheduler

A native Windows desktop app written in C on the Win32 API.

**Features**

- **Tiny and fast**: a single `.exe` of about 450 KB with near-zero CPU and RAM. No .NET, Java or Electron needed.
- **Two scheduling modes**: a fixed time of day (`HH:MM`) or a countdown in hours and minutes.
- **Daily repeat**: starts with Windows and re-arms the schedule every day, even after a restart.
- **Warning before shutdown**: tray balloon notification with a configurable lead time so you can save work or cancel.
- **System tray support**: minimize to the tray and double-click the icon to restore.
- **Bilingual UI**: switch between Vietnamese and English with one click; the choice is remembered.
- **DPI aware**: uses system font metrics for sharp text on Windows 10 and 11.

**Use**

Run `shutdown-scheduler.exe` from the `shutdown-scheduler` folder. Settings are stored at `%APPDATA%\HenGioTatMay.ini`.

**Build from source (MinGW)**

```bash
x86_64-w64-mingw32-windres app.rc -O coff -o app_res.o
x86_64-w64-mingw32-gcc -O2 -mwindows -municode -finput-charset=UTF-8 -fexec-charset=UTF-8 \
    -o shutdown-scheduler.exe shutdown_scheduler.c app_res.o -lcomctl32 -lshell32 -ladvapi32
```

---

### 🎵 MP3 Downloader

A command-line tool that downloads audio with `yt-dlp` and converts it to MP3 with `ffmpeg`.

**Features**

- **Best available audio quality** (`bestaudio/best`) exported to MP3.
- **Metadata**: ID3 tags such as title and artist are written to the file.
- **Clean progress display**: single-line progress with percentage, speed and ETA.
- **Multiple links**: paste several URLs separated by spaces or commas.
- **Automatic output folder**: files are saved to `%USERPROFILE%\Downloads\MP3_YouTube`.
- **Environment check**: the launcher verifies Python, installs `yt-dlp` if missing and explains how to get `ffmpeg`.

**Use**

1. Open the `mp3-downloader` folder.
2. Double-click `run_download_mp3.bat`, or run `python download_mp3.py`.
3. Paste a video link and press `Enter`.
4. Press `Enter` on an empty line to exit.

---

## 💻 Requirements

- **Windows 10 or 11** (64-bit)
- **Python 3.8+** for Random Rename and MP3 Downloader. Download from [python.org](https://www.python.org/downloads/) and tick **Add python.exe to PATH** during setup.
- **FFmpeg** for MP3 Downloader:

  ```powershell
  winget install ffmpeg
  ```

  Or download a build from [gyan.dev](https://www.gyan.dev/ffmpeg/builds/) and add its `bin` folder to `PATH`.

---

## 📁 Repository Structure

```text
my-cli-tools/
├── file-converter/               # File converter
├── mp3-downloader/               # Audio downloader (yt-dlp + ffmpeg)
├── open-in-terminal-shortcut/    # Open-in-terminal shortcut
├── random-rename/                # Context menu random rename
├── shutdown-scheduler/           # Native shutdown scheduler
└── README.md
```

---

## ❓ Troubleshooting

**`'python' is not recognized as an internal or external command`**
Python is not installed or not on `PATH`. Reinstall it and tick **Add python.exe to PATH**, or add the install folder to your environment variables.

**The "Random Rename" menu does not appear after `install.bat`**
Explorer has not refreshed its registry cache. Open Task Manager (`Ctrl + Shift + Esc`), find **Windows Explorer**, right-click it and choose **Restart**.

**Windows SmartScreen warns about `shutdown-scheduler.exe`**
The executable is built from personal source code and is not code-signed. Click **More info → Run anyway**. You can also build it yourself from the included C source.

**MP3 Downloader reports that `ffmpeg` is missing**
Run `winget install ffmpeg`, then open a new terminal so the command is picked up.

---

## ⚖️ Disclaimer

The MP3 Downloader is intended for personal use and backing up content you have the right to download, such as your own uploads or audio that the author has made publicly available. Please follow the platform's terms of service and applicable copyright law.

---

## 👤 Author & License

- **Author**: [minhtrong67](https://github.com/minhtrong67)
- **License**: shared for learning and personal use. No license file is included yet; consider adding one (for example MIT) if you want others to reuse the code.

Contributions and pull requests are welcome. ⭐ If these tools are useful to you, leave a star!
