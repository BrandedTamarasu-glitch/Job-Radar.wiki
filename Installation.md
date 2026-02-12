# Installation

This guide walks you through getting Job Radar running on your computer. **No Python installation required** — just download the executable for your platform.

> **Current version:** v1.5.0 — see the [Changelog](https://github.com/BrandedTamarasu-glitch/Job-Radar/blob/main/CHANGELOG.md) for what's new.

## Step 1: Download

Go to the [GitHub Releases page](https://github.com/BrandedTamarasu-glitch/Job-Radar/releases/latest) and download the file for your operating system:

- **Windows:** `job-radar-vX.X.X-windows.zip`
- **macOS:** `job-radar-vX.X.X-macos.zip`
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
1. Double-click the downloaded ZIP file to extract it
2. Drag `JobRadar.app` to your Applications folder (optional but recommended)

**Linux:**
```bash
tar -xzf job-radar-vX.X.X-linux.tar.gz
```

## Step 4: First Launch

**Windows:**
1. Double-click `job-radar.exe` in the extracted folder
2. When Windows SmartScreen appears, click "More info" then "Run anyway"
3. The interactive setup wizard will launch

**macOS:**

1. **Remove quarantine attribute** (required for unsigned apps):
   ```bash
   xattr -d com.apple.quarantine /Applications/JobRadar.app
   ```

2. **Double-click `JobRadar.app`** to launch

   The app will open a Terminal window and run the interactive setup wizard.

**Alternative: Run from Terminal directly**

For advanced users or to create an alias:
```bash
# Run directly
/Applications/JobRadar.app/Contents/MacOS/job-radar-cli

# Or create an alias
echo 'alias job-radar="/Applications/JobRadar.app/Contents/MacOS/job-radar-cli"' >> ~/.zshrc
source ~/.zshrc
```

**Linux:**
```bash
cd job-radar
./job-radar
```

If you see "Permission denied":
```bash
chmod +x job-radar
./job-radar
```

## What's Next

On first launch, the interactive wizard will guide you through setting up your profile. See **[Running Your First Search](Running-Your-First-Search)** for what to expect.

On subsequent launches, Job Radar shows a profile preview with your current settings before the search begins, so you can confirm everything looks right.

## For Developers

If you're a developer who wants to run from source instead:

1. Clone the repository: `git clone https://github.com/BrandedTamarasu-glitch/Job-Radar.git`
2. Install in development mode: `pip install -e .`
3. Run: `python -m job_radar`

**Requirements:** Python 3.10+ (macOS, Linux, or Windows)

**Key dependencies:** requests, beautifulsoup4, tabulate, pdfplumber, rapidfuzz, questionary (all installed automatically via `pip install -e .`)

See the [For Developers](For-Developers) page for more details on running tests and building executables.
