# Cold Turkey Blocker Settings Manager (macOS)

A Python script to read and toggle the local settings in Cold Turkey Blocker's SQLite database on macOS.

## What this repository is for

This repository contains a small Python utility that works with Cold Turkey Blocker on macOS.

The intended workflow is:
1. Download this repository.
2. Install Cold Turkey Blocker version 4.3 manually.
3. Run the app once so it creates its database.
4. Run the Python script from Terminal to toggle the setting.
5. Force quit Cold Turkey Blocker using Activity Monitor, then reopen the app.
6. Download and install the latest version over the existing installation so the database carries over.

## Repository Contents

| File | Purpose |
|------|---------|
| `activate.py` | Main Python script that reads, toggles, and writes the database setting |
| `Cold_Turkey_Mac_4.3 Installer` | Cold Turkey Blocker version 4.3 installer (manual installation) |
| `README.md` | Installation and usage instructions |
| `requirements.txt` | Python dependencies (standard library only) |
| `.gitignore` | Standard Python and macOS ignore rules |
| `LICENSE` | MIT License |

## Prerequisites

- macOS
- Python 3 (pre-installed on macOS)
- Cold Turkey Blocker installed (tested with version 4.3)

## Manual Installation

### Step 1: Download the repository

Open Terminal and run:

```bash
git clone https://github.com/aman9560/activate-cold-turkey-blocker.git
cd activate-cold-turkey-blocker
