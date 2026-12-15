# Cold Turkey Blocker Settings Manager (macOS)

A Python script to read and toggle the local settings in Cold Turkey Blocker's SQLite database on macOS.

## What this repository is for

This repository contains a small Python utility that works with Cold Turkey Blocker on macOS.

The intended workflow is:
1. Install Cold Turkey Blocker version 4.3.
2. Run the application at least once so it creates its local database.
3. Run the Python script from Terminal to toggle the local `proStatus` setting in the database.
4. Force quit Cold Turkey Blocker using Activity Monitor, then reopen the app.
5. Download and install the latest version over the existing installation so the database carries over.

## Repository Contents

| File | Purpose |
|------|---------|
| `activate.py` | Main Python script that reads, toggles, and writes the database setting |
| `requirements.txt` | Python dependencies (standard library only) |
| `.gitignore` | Standard Python and macOS ignore rules |
| `LICENSE` | MIT License |

## Prerequisites

- macOS
- Python 3
- Cold Turkey Blocker installed (tested with version 4.3)

## Installation

Clone this repository:

```bash
git clone https://github.com/YOUR_USERNAME/ColdTurkeyBlockerActivator.git
cd ColdTurkeyBlockerActivator
