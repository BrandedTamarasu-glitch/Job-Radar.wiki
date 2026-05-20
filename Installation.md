# Installation

This guide walks you through getting Job Radar running on your computer. **No Python installation required** — just download the executable for your platform.

> **Current version:** v2.9.0 — see the [Changelog](https://github.com/BrandedTamarasu-glitch/Job-Radar/blob/main/CHANGELOG.md) for what's new.
>
> v2.9.0 includes two executables: `job-radar-gui` (desktop GUI, no console window) and `job-radar` (CLI with all flags). Both are included in the download. After installation, Job Radar checks for updates automatically on startup.

## Step 1: Download

Go to the [GitHub Releases page](https://github.com/BrandedTamarasu-glitch/Job-Radar/releases/latest) and download the file for your operating system:

- **Windows installer:** `Job-Radar-Setup-vX.X.X.exe`
- **Windows portable:** `job-radar-vX.X.X-windows.zip`
- **macOS DMG:** `Job-Radar-vX.X.X-macos.dmg`
- **macOS portable:** `job-radar-vX.X.X-macos.zip`
- **Linux:** `job-radar-vX.X.X-linux.tar.gz`

## Step 2: Security Warnings

> **IMPORTANT:** You will see security warnings because these executables are unsigned (code signing certificates cost $300-500/year). This is normal for open-source tools.
>
> **Windows SmartScreen:** Click "More info" then "Run anyway"
> **macOS Gatekeeper:** Right-click the app and select "Open" (first launch only)
> **Antivirus software:** May flag as suspicious - this is a false positive common with PyInstaller applications
>
> The source code is publicly available in the repository for inspection.

## Step 3: Extract

**Windows:**
1. Right-click the downloaded ZIP file
2. Select "Extract All"
3. Open the extracted `job-radar` folder

**macOS:**
1. Double-click the downloaded ZIP file to extract it, or double-click the DMG to mount it
2. Drag `JobRadar.app` to your Applications folder if using the DMG, or leave it in the portable ZIP extraction folder

**Linux:**
```bash
tar -xzf job-radar-vX.X.X-linux.tar.gz
```

## Step 4: First Launch

**Windows:**
1. Double-click `job-radar-gui.exe` in the extracted folder to launch the desktop GUI
2. When Windows SmartScreen appears, click "More info" then "Run anyway"
3. The GUI welcome screen will appear with a profile form

For CLI access, open a terminal in the extracted folder and run `job-radar.exe` with any flags.

**macOS:**

1. **Remove quarantine attribute** (required for unsigned apps):
   ```bash
   xattr -d com.apple.quarantine /path/to/JobRadar.app
   ```

2. **Double-click `JobRadar.app`** to launch the desktop GUI

**Alternative: Run CLI from Terminal directly**

For advanced users or to create an alias:
```bash
# Run CLI directly after installing the app in /Applications
/Applications/JobRadar.app/Contents/MacOS/job-radar

# Or run it from a portable ZIP extraction
/path/to/JobRadar.app/Contents/MacOS/job-radar

# Or create an alias
echo 'alias job-radar="/Applications/JobRadar.app/Contents/MacOS/job-radar"' >> ~/.zshrc
source ~/.zshrc
```

**Linux:**
```bash
cd job-radar

# Launch the desktop GUI (recommended)
./job-radar-gui

# Or use the CLI
./job-radar
```

If you see "Permission denied":
```bash
chmod +x job-radar-gui job-radar
./job-radar-gui
```

## What's Next

On first launch, the GUI welcome screen will guide you through setting up your profile with a visual form. If you prefer the CLI, the interactive wizard walks you through the same fields in the terminal. See **[Setting Up Your Profile](Setting-Up-Your-Profile)** for details on both approaches.

On subsequent launches, the GUI shows your current profile and search controls. The CLI shows a profile preview before the search begins.

## For Developers

If you're a developer who wants to run from source instead:

1. Clone the repository: `git clone https://github.com/BrandedTamarasu-glitch/Job-Radar.git`
2. Install in development mode: `pip install -e .`
3. Run: `python -m job_radar`

**Requirements:** Python 3.10+ (macOS, Linux, or Windows)

**Key dependencies:** requests, beautifulsoup4, tabulate, pdfplumber, rapidfuzz, questionary, customtkinter (all installed automatically via `pip install -e .`)

See the [For Developers](For-Developers) page for more details on running tests and building executables.
