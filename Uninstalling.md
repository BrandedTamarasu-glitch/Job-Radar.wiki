# Uninstalling Job Radar

This guide covers complete removal of Job Radar from your system, including the application files and all configuration data.

## Quick Reference

| Platform | Application | Configuration | Rate Limits |
|----------|-------------|---------------|-------------|
| Windows | Delete extracted folder | `%USERPROFILE%\.job-radar` | `%USERPROFILE%\.rate_limits` |
| macOS | `sudo rm -rf /Applications/JobRadar.app` | `~/.job-radar` | `~/.rate_limits` |
| Linux | Delete extracted folder | `~/.job-radar` | `~/.rate_limits` |

## Windows

### Step 1: Remove Application Files

1. Navigate to where you extracted Job Radar (e.g., `C:\Users\YourName\Downloads\job-radar`)
2. Delete the entire `job-radar` folder

### Step 2: Remove Configuration Files

1. Press `Win+R` to open the Run dialog
2. Type `%USERPROFILE%\.job-radar` and press Enter
3. Delete the entire `.job-radar` folder

This folder contains:
- `profile.json` — your job search profile
- `profile.json.*.bak` — timestamped profile backups (e.g., `profile.json.2026-02-12T...bak`)
- `config.json` — search preferences
- `.env` — API credentials (if configured)
- `seen_jobs.json` — tracking data for new-only mode

### Step 3: Remove Rate Limit Database (Optional)

If you configured API credentials (Adzuna, Authentic Jobs), also delete:

1. Press `Win+R`, type `%USERPROFILE%\.rate_limits`, press Enter
2. Delete the `.rate_limits` folder

### Step 4: Remove Output Files (Optional)

If you want to delete generated reports:

1. Navigate to where you ran Job Radar
2. Delete the `results/` folder (contains HTML and Markdown reports)

---

## macOS

**Important:** Job Radar is an unsigned application, which means macOS prevents normal deletion (drag to Trash). You must use the command line to remove it.

### Step 1: Remove Application Bundle

Open Terminal and run:

```bash
sudo rm -rf /Applications/JobRadar.app
```

Enter your password when prompted. This removes the entire application.

**Why sudo is needed:** macOS quarantines unsigned apps and prevents them from being deleted normally. The `sudo rm` command bypasses this security restriction.

### Step 2: Remove Configuration Files

```bash
rm -rf ~/.job-radar
```

This folder contains:
- `profile.json` — your job search profile
- `profile.json.*.bak` — timestamped profile backups (e.g., `profile.json.2026-02-12T...bak`)
- `config.json` — search preferences
- `.env` — API credentials (if configured)
- `seen_jobs.json` — tracking data for new-only mode

### Step 3: Remove Rate Limit Database (Optional)

If you configured API credentials (Adzuna, Authentic Jobs):

```bash
rm -rf ~/.rate_limits
```

### Step 4: Remove Shell Alias (Optional)

If you created a shell alias in `.zshrc` or `.bashrc`:

```bash
# Edit your shell config
nano ~/.zshrc

# Find and delete this line:
# alias job-radar="/Applications/JobRadar.app/Contents/MacOS/job-radar-cli"

# Save and reload
source ~/.zshrc
```

### Step 5: Remove Output Files (Optional)

If you want to delete generated reports:

```bash
# If you ran Job Radar from your home directory:
rm -rf ~/results/

# Or navigate to wherever you ran it and delete results/ folder
```

---

## Linux

### Step 1: Remove Application Files

Navigate to where you extracted Job Radar and delete the folder:

```bash
cd ~/Downloads  # or wherever you extracted it
rm -rf job-radar/
```

### Step 2: Remove Configuration Files

```bash
rm -rf ~/.job-radar
```

This folder contains:
- `profile.json` — your job search profile
- `profile.json.*.bak` — timestamped profile backups (e.g., `profile.json.2026-02-12T...bak`)
- `config.json` — search preferences
- `.env` — API credentials (if configured)
- `seen_jobs.json` — tracking data for new-only mode

### Step 3: Remove Rate Limit Database (Optional)

If you configured API credentials (Adzuna, Authentic Jobs):

```bash
rm -rf ~/.rate_limits
```

### Step 4: Remove Shell Alias (Optional)

If you created a shell alias in `.bashrc` or `.zshrc`:

```bash
# Edit your shell config
nano ~/.bashrc  # or ~/.zshrc

# Find and delete the alias line for job-radar

# Save and reload
source ~/.bashrc  # or source ~/.zshrc
```

### Step 5: Remove Output Files (Optional)

If you want to delete generated reports:

```bash
# Navigate to wherever you ran Job Radar
rm -rf results/
```

---

## Verification

After uninstalling, you can verify complete removal by checking:

### Windows
```cmd
dir %USERPROFILE%\.job-radar
dir %USERPROFILE%\.rate_limits
```
Both should show "File Not Found"

### macOS / Linux
```bash
ls -la /Applications/JobRadar.app 2>/dev/null || echo "App not found ✓"
ls -la ~/.job-radar 2>/dev/null || echo "Config not found ✓"
ls -la ~/.rate_limits 2>/dev/null || echo "Rate limits not found ✓"
```

All should show "not found" or the ✓ message.

---

## What Gets Deleted

When you follow this guide, you'll remove:

| Item | Location | Contents |
|------|----------|----------|
| Application | Platform-specific | Executable files, dependencies |
| Profile | `~/.job-radar/profile.json` | Skills, titles, preferences |
| Profile Backups | `~/.job-radar/profile.json.*.bak` | Timestamped backups from profile edits (e.g., `profile.json.2026-02-12T...bak`) |
| Config | `~/.job-radar/config.json` | Search settings, min score |
| API Keys | `~/.job-radar/.env` | Adzuna/Authentic Jobs credentials |
| Seen Jobs | `~/.job-radar/seen_jobs.json` | Job tracking for new-only mode |
| Rate Limits | `~/.rate_limits/` | API rate limit database |
| Reports | `results/` | Generated HTML/Markdown reports |

## Reinstalling

If you want to reinstall Job Radar later:

1. Download the latest release from [GitHub Releases](https://github.com/BrandedTamarasu-glitch/Job-Radar/releases/latest)
2. Follow the [Installation](Installation) guide
3. The setup wizard will create a fresh profile

Your old reports in `results/` folders are not automatically deleted — you can keep them for reference even after uninstalling.

---

## Need Help?

If you encounter issues during uninstall:

- **macOS "Operation not permitted"**: You need to grant Terminal full disk access in System Preferences > Security & Privacy > Privacy > Full Disk Access
- **Windows "Access denied"**: Close Job Radar if it's running, then try again
- **Files still present after removal**: Restart your computer and try the deletion commands again

For other issues, see [Troubleshooting](Troubleshooting) or [open an issue on GitHub](https://github.com/BrandedTamarasu-glitch/Job-Radar/issues).
