# Installation

This guide walks you through getting Job Radar running on your computer. You'll need to be comfortable typing commands into a terminal, but no coding experience is required.

## What You'll Need

- **Python 3.10 or newer** — the programming language Job Radar is written in
- **A terminal** — the text-based command window on your computer
- **Git** — a tool for downloading code from GitHub

## Step 1: Check If You Have Python

Open your terminal and type:

```bash
python3 --version
```

You should see something like `Python 3.12.1`. If the number is 3.10 or higher, you're good.

**If you don't have Python or it's too old:**

- **Mac:** Install from [python.org/downloads](https://www.python.org/downloads/) or use Homebrew: `brew install python`
- **Windows:** Download from [python.org/downloads](https://www.python.org/downloads/). During install, make sure to check the box that says **"Add Python to PATH"**
- **Linux:** Use your package manager. For example: `sudo apt install python3` (Ubuntu/Debian) or `sudo dnf install python3` (Fedora)

## Step 2: Check If You Have Git

```bash
git --version
```

If it prints a version number, you're set.

**If you don't have Git:**

- **Mac:** It usually comes pre-installed. If not: `brew install git`
- **Windows:** Download from [git-scm.com](https://git-scm.com/downloads). Use the default options during install
- **Linux:** `sudo apt install git` (Ubuntu/Debian) or `sudo dnf install git` (Fedora)

## Step 3: Download Job Radar

Open your terminal and run:

```bash
git clone https://github.com/BrandedTamarasu-glitch/Job-Radar.git
```

This creates a folder called `Job-Radar` with all the code. Move into it:

```bash
cd Job-Radar
```

## Step 4: Create a Virtual Environment

A virtual environment keeps Job Radar's dependencies separate from the rest of your system. This is a best practice and avoids permission issues.

**Mac/Linux:**
```bash
python3 -m venv .venv
source .venv/bin/activate
```

**Windows:**
```bash
python -m venv .venv
.venv\Scripts\activate
```

Your terminal prompt should now show `(.venv)` at the beginning. This means you're inside the virtual environment.

## Step 5: Install Job Radar

```bash
pip install -e .
```

This installs Job Radar and its dependencies (the `requests` and `beautifulsoup4` libraries it uses to fetch job listings).

## Step 6: Verify It Works

```bash
job-radar --profile profiles/_template.json --dry-run
```

You should see output listing search queries that *would* be run. If you see that, everything is installed correctly.

## What's Next

Head to **[Setting Up Your Profile](Setting-Up-Your-Profile)** to configure Job Radar for your job search.

## Notes

- Every time you open a new terminal to use Job Radar, you need to activate the virtual environment first (`source .venv/bin/activate` on Mac/Linux or `.venv\Scripts\activate` on Windows)
- You can also run Job Radar without installing it by using `python -m job_radar` from inside the Job-Radar folder
