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
```
Step 2: Install Cold Turkey Blocker 4.3 manually
Use the included Cold_Turkey_Mac_4.3 Installer file in this repository:

Locate the Cold_Turkey_Mac_4.3 Installer file in the cloned folder.

Double-click it to open the installer.

Follow the on-screen instructions to install Cold Turkey Blocker.

Open Cold Turkey Blocker and run it at least once so it creates its local database at:

```bash
/Library/Application Support/Cold Turkey/data-app.db
```

Step 3: Close Cold Turkey Blocker completely
Before running the script, force quit all Cold Turkey processes:

Open Activity Monitor (Cmd + Space, type "Activity Monitor").
Search for Cold Turkey.
Select each related process and click the Stop (X) button → Force Quit.



Usage
Step 1: Run the script
Open Terminal. If your file is in the Downloads folder, run:

```bash
cd ~/Downloads/activate-cold-turkey-blocker
python3 activate.py
```

Because the database is stored in /Library/, you may need elevated privileges:
```bash
sudo python3 activate.py
```

You may also need to grant Terminal Full Disk Access in System Settings > Privacy & Security > Full Disk Access.

Step 2: Restart Cold Turkey Blocker
Open Cold Turkey Blocker again. The local setting will be toggled.

Step 3: Upgrade to the latest version (optional)
Download the latest version of Cold Turkey Blocker and install it over the existing installation. Because the database is preserved, the updated setting carries over.

What the Script Does
1. Checks for the database at /Library/Application Support/Cold Turkey/data-app.db.
2. Reads the settings row where key = 'settings'.
3. Parses the stored JSON.
4. Toggles dat["additional"]["proStatus"] between "pro" and "free".
5. Writes the updated JSON back to the database and commits the change.



Disclaimer
This script is for educational and personal troubleshooting purposes only. Modify only software you own and have installed locally. The author is not responsible for any violations of terms of service, data loss, or application issues resulting from use of this script.
