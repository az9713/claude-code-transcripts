# Windows Setup Guide

A step-by-step guide for Windows users to install and use claude-code-transcripts.

---

## Prerequisites

- **Windows 10 or 11**
- **Python 3.10 or newer** (we'll install this below)
- **Claude Code** already installed and used at least once

---

## Installation Steps

### Step 1: Install Python

1. Open your web browser and go to: https://www.python.org/downloads/
2. Click the big yellow **"Download Python 3.x.x"** button
3. Run the downloaded installer
4. **IMPORTANT:** Check the box that says **"Add Python to PATH"** at the bottom
5. Click **"Install Now"**
6. Wait for installation to complete, then click **"Close"**

**Verify Python is installed:**
```powershell
python --version
```
You should see something like `Python 3.11.5`

---

### Step 2: Install uv (Package Manager)

1. Open **PowerShell** (search for "PowerShell" in the Start menu)
2. Copy and paste this command, then press Enter:

```powershell
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"
```

3. **Close PowerShell completely** and open a new PowerShell window

**Verify uv is installed:**
```powershell
uv --version
```
You should see a version number like `uv 0.5.x`

---

### Step 3: Install claude-code-transcripts

In PowerShell, run:

```powershell
uv tool install claude-code-transcripts
```

Wait for it to complete. You'll see a message about the installation.

---

### Step 4: Add to PATH (if needed)

The tool is installed at `C:\Users\YourName\.local\bin\`. To run it from anywhere:

1. Open **PowerShell as Administrator** (right-click PowerShell → "Run as administrator")
2. Run this command:

```powershell
[Environment]::SetEnvironmentVariable("Path", $env:Path + ";$env:USERPROFILE\.local\bin", "User")
```

3. **Close PowerShell** and open a new regular PowerShell window

**Verify the tool works:**
```powershell
claude-code-transcripts --version
```

---

## Using the Tool

### Where Are Your Claude Code Sessions?

Your session files are stored at:
```
C:\Users\YourName\.claude\projects\
```

Each project has a folder, and inside are `.jsonl` files (your sessions).

---

### Method 1: Interactive Picker (Recommended)

This is the easiest way - it shows you a list of recent sessions to choose from.

1. Open **PowerShell** (regular, not inside Claude Code)
2. Run:

```powershell
claude-code-transcripts
```

3. Use **arrow keys** to highlight a session
4. Press **Enter** to select it
5. Your browser opens with the formatted transcript

---

### Method 2: Convert a Specific File

If you know which session file you want:

```powershell
claude-code-transcripts json C:\Users\YourName\.claude\projects\my-project\session_abc.jsonl
```

Replace `YourName` with your Windows username and adjust the path to your session file.

---

### Method 3: Save to a Folder

To save the HTML files permanently:

```powershell
claude-code-transcripts -o C:\Users\YourName\Desktop\my-transcript
```

This creates a folder on your Desktop with all the HTML files.

---

### Method 4: Convert All Sessions

To create an archive of ALL your Claude Code sessions:

```powershell
claude-code-transcripts all -o C:\Users\YourName\Documents\claude-archive --open
```

---

## Troubleshooting

### "command not found" or "not recognized"

**Problem:** PowerShell doesn't recognize `claude-code-transcripts`

**Solution:** The tool isn't in your PATH. Try:

```powershell
# Option 1: Use the full path
~\.local\bin\claude-code-transcripts.exe

# Option 2: Use uvx instead
uvx claude-code-transcripts
```

---

### "No local sessions found"

**Problem:** The tool can't find any Claude Code sessions

**Solutions:**
1. Make sure you've used Claude Code at least once
2. Check if sessions exist:
   ```powershell
   dir ~\.claude\projects\
   ```
3. If the folder is empty, use Claude Code first to create some sessions

---

### "python not found"

**Problem:** Python isn't installed or not in PATH

**Solution:** Reinstall Python and make sure to check **"Add Python to PATH"**

---

### "uv not found"

**Problem:** uv isn't installed or not in PATH

**Solution:**
1. Close all PowerShell windows
2. Open a new PowerShell window
3. Try `uv --version` again
4. If still not working, reinstall uv (Step 2 above)

---

## Quick Reference

| Task | Command |
|------|---------|
| View recent session | `claude-code-transcripts` |
| Convert specific file | `claude-code-transcripts json PATH\TO\FILE.jsonl` |
| Save to folder | `claude-code-transcripts -o C:\path\to\folder` |
| Archive all sessions | `claude-code-transcripts all --open` |
| Check version | `claude-code-transcripts --version` |
| Get help | `claude-code-transcripts --help` |

---

## Summary

1. **Install Python** from python.org (check "Add to PATH")
2. **Install uv** using the PowerShell command
3. **Install the tool** with `uv tool install claude-code-transcripts`
4. **Run** `claude-code-transcripts` in PowerShell to view your sessions

The tool runs **outside** of Claude Code, in a regular PowerShell window. It reads the session files that Claude Code creates and converts them to readable HTML pages.
