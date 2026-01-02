# GitHub Gist Complete Guide for Developers

A comprehensive guide to GitHub Gist - from basic concepts to advanced workflows including deploying Claude Code transcripts.

---

## Table of Contents

1. [What is GitHub Gist?](#1-what-is-github-gist)
2. [Prerequisites & Setup](#2-prerequisites--setup)
3. [Creating Gists - Command Line](#3-creating-gists---command-line)
4. [Creating Gists - Web Interface](#4-creating-gists---web-interface)
5. [Managing Gists](#5-managing-gists)
6. [Deploying Claude Code Transcripts](#6-deploying-claude-code-transcripts)
7. [Understanding Gist URLs](#7-understanding-gist-urls)
8. [Deleting Gists](#8-deleting-gists)
9. [Common Use Cases](#9-common-use-cases)
10. [Troubleshooting](#10-troubleshooting)

---

## 1. What is GitHub Gist?

### Definition

**GitHub Gist** is a simple service for sharing code snippets, notes, or small files without creating a full repository. Think of it as:

> **Pastebin + Version Control + GitHub Integration**

### Key Features

| Feature | Description |
|---------|-------------|
| **Instant sharing** | Paste code, get a URL immediately |
| **Version history** | Every edit is tracked (git-backed) |
| **Syntax highlighting** | Automatic for 300+ languages |
| **Forking** | Others can copy and modify your gist |
| **Embedding** | Embed gists in websites/blogs |
| **Free** | No cost, unlimited gists |

### Gist vs Repository

| Feature | Gist | Repository |
|---------|------|------------|
| **Size** | Small (snippets, single files) | Any size (full projects) |
| **Structure** | Flat (no folders allowed) | Nested directories |
| **Setup time** | Instant (paste and save) | Requires init, commit, push |
| **Visibility** | Public or Secret | Public or Private |
| **Collaboration** | Limited (fork only) | Full (branches, PRs, issues) |
| **URL** | gist.github.com | github.com |

### Public vs Secret Gists

| Type | Discoverable? | Who Can Access? |
|------|---------------|-----------------|
| **Public** | Yes - appears in search and your profile | Anyone on the internet |
| **Secret** | No - unlisted, won't appear in search | Anyone who has the URL |

**Important:** Secret does NOT mean private. Anyone with the URL can view a secret gist. Use secret gists for:
- Sharing with specific people
- Content you don't want indexed by search engines
- Temporary shares

---

## 2. Prerequisites & Setup

### Step 1: Create a GitHub Account

1. Go to https://github.com/signup
2. Enter your email address
3. Create a password
4. Choose a username
5. Verify your email

### Step 2: Install GitHub CLI (gh)

The GitHub CLI lets you create and manage gists from your terminal.

**Windows (using winget):**
```bash
winget install GitHub.cli
```

**Windows (using Chocolatey):**
```bash
choco install gh
```

**macOS (using Homebrew):**
```bash
brew install gh
```

**Linux (Debian/Ubuntu):**
```bash
sudo apt install gh
```

**Verify installation:**
```bash
gh --version
# Should output: gh version 2.x.x
```

### Step 3: Authenticate GitHub CLI

```bash
gh auth login
```

You'll see an interactive prompt:

```
? What account do you want to log into? GitHub.com
? What is your preferred protocol for Git operations? HTTPS
? Authenticate Git with your GitHub credentials? Yes
? How would you like to authenticate GitHub CLI? Login with a web browser

! First copy your one-time code: XXXX-XXXX
Press Enter to open github.com in your browser...
```

1. Press Enter - browser opens
2. Paste the one-time code
3. Click "Authorize"
4. Return to terminal - you're logged in!

**Verify authentication:**
```bash
gh auth status
# Should show: Logged in to github.com as YOUR_USERNAME
```

---

## 3. Creating Gists - Command Line

### Basic: Create Gist from a File

```bash
gh gist create myfile.py
```

Output:
```
- Creating gist myfile.py
✓ Created gist myfile.py
https://gist.github.com/yourname/abc123def456
```

### Add a Description

```bash
gh gist create myfile.py --desc "Helper function for parsing JSON"
```

### Create a Public Gist

By default, gists are **secret** (unlisted). To make it public:

```bash
gh gist create myfile.py --public
```

### Create from Multiple Files

```bash
gh gist create file1.py file2.js config.json
```

All files will be in the same gist.

### Create from Clipboard/Input

**Interactive (opens editor):**
```bash
gh gist create
```

**Pipe content directly:**
```bash
echo "print('hello world')" | gh gist create --filename hello.py
```

**From clipboard (Windows PowerShell):**
```bash
powershell Get-Clipboard | gh gist create --filename snippet.py
```

**From clipboard (macOS):**
```bash
pbpaste | gh gist create --filename snippet.py
```

### Full Example with All Options

```bash
gh gist create utils.py helpers.py \
  --desc "Utility functions for data processing" \
  --public
```

---

## 4. Creating Gists - Web Interface

### Step-by-Step Click Path

1. **Navigate to Gist**
   - Go to https://gist.github.com
   - Or: Click your profile icon (top right) → "Your gists" → "+" button

2. **Fill in the Form**
   ```
   ┌─────────────────────────────────────────────────┐
   │ Gist description... (optional)                  │
   │ [Enter a description here                     ] │
   ├─────────────────────────────────────────────────┤
   │ Filename including extension...                 │
   │ [example.py                                   ] │
   ├─────────────────────────────────────────────────┤
   │                                                 │
   │   def hello():                                  │
   │       print("Hello, World!")                    │
   │                                                 │
   │   (Paste your code here)                        │
   │                                                 │
   ├─────────────────────────────────────────────────┤
   │ [+ Add file]                                    │
   ├─────────────────────────────────────────────────┤
   │ [Create secret gist] [Create public gist]       │
   └─────────────────────────────────────────────────┘
   ```

3. **Add More Files (Optional)**
   - Click "+ Add file" to add additional files to the same gist

4. **Choose Visibility**
   - Click "Create secret gist" (unlisted) or "Create public gist"

5. **Get Your URL**
   - After creation, copy the URL from your browser's address bar
   - Example: `https://gist.github.com/yourname/abc123def456`

### Adding Files to an Existing Gist (Web)

1. Go to your gist URL
2. Click "Edit" (pencil icon, top right)
3. Scroll down and click "+ Add file"
4. Add filename and content
5. Click "Update gist"

---

## 5. Managing Gists

### List All Your Gists

**Command Line:**
```bash
gh gist list
```

Output:
```
abc123def456  My utility functions     2 files  secret  2024-01-15
xyz789ghi012  Config examples          1 file   public  2024-01-10
```

**Web Interface:**
1. Go to https://gist.github.com/YOUR_USERNAME
2. Or: Profile icon → "Your gists"

### View a Specific Gist

**Command Line:**
```bash
gh gist view abc123def456
```

**Web Interface:**
- Go to `https://gist.github.com/YOUR_USERNAME/GIST_ID`

### Edit a Gist

**Command Line:**
```bash
gh gist edit abc123def456
```
This opens your default editor.

**Web Interface:**
1. Go to your gist URL
2. Click "Edit" (pencil icon)
3. Make changes
4. Click "Update gist"

### Clone a Gist (for Local Editing)

```bash
gh gist clone abc123def456
cd abc123def456
# Edit files locally
# Then push changes back
git add .
git commit -m "Updated code"
git push
```

### Fork Someone Else's Gist

**Web Interface:**
1. Go to the gist you want to fork
2. Click "Fork" (top right)
3. You now have your own copy

---

## 6. Deploying Claude Code Transcripts

This section covers using Simon Willison's `claude-code-transcripts` tool to convert Claude Code sessions into shareable HTML and deploy them to GitHub Gist.

### What is claude-code-transcripts?

A Python CLI tool that:
1. Reads your Claude Code session files (JSONL format)
2. Converts them to mobile-friendly HTML with pagination
3. Optionally uploads to GitHub Gist for easy sharing

### Installation

**Using pip:**
```bash
pip install claude-code-transcripts
```

**Using uv (recommended):**
```bash
uv tool install claude-code-transcripts
```

**Verify installation:**
```bash
claude-code-transcripts --help
```

### Prerequisites for Gist Deployment

1. GitHub CLI installed and authenticated (see Section 2)
2. `claude-code-transcripts` installed

### Complete Workflow: Generate and Deploy

**Step 1: Run the command with --gist flag**
```bash
claude-code-transcripts --gist
```

**Step 2: Select a session (interactive menu)**
```
? Select a session to convert:
  2024-01-15 14:30    1.2 MB  Building REST API
  2024-01-14 09:15    500 KB  Debugging auth issue
> 2024-01-13 16:45    860 KB  YouTube analysis workflow
  (Use arrow keys to navigate, Enter to select)
```

**Step 3: Wait for generation and upload**
```
Warning: Could not auto-detect GitHub repo. Commit links will be disabled.
Generated page-001.html
Generated page-002.html
Generated C:\Users\...\Temp\claude-session-xxx\index.html (8 prompts, 2 pages)
Output: C:\Users\...\Temp\claude-session-xxx
Creating GitHub gist...
Gist: https://gist.github.com/yourname/9853fb8191b6cd05d2811b1816a8b0c5
Preview: https://gisthost.github.io/?9853fb8191b6cd05d2811b1816a8b0c5/index.html
```

**Step 4: Share the Preview URL**
- Share `https://gisthost.github.io/?GIST_ID/index.html` with others
- This renders the HTML as an actual webpage

### Alternative: Convert Specific File

```bash
# Convert a specific session file
claude-code-transcripts json ~/.claude/projects/myproject/session.jsonl --gist
```

### Alternative: Save Locally Without Uploading

```bash
# Save to a specific folder (no gist upload)
claude-code-transcripts -o ./my-transcript

# Then manually upload later if needed
gh gist create ./my-transcript/*.html --desc "My Claude session"
```

### CLI Options Reference

| Option | Description |
|--------|-------------|
| `--gist` | Upload to GitHub Gist |
| `-o <dir>` | Save HTML to specific directory |
| `-a` | Auto-name output subdirectory |
| `--json` | Include source JSONL in output |
| `--open` | Open in browser after generating |
| `--limit N` | Show only last N sessions in picker |
| `--repo owner/name` | Specify GitHub repo for commit links |

---

## 7. Understanding Gist URLs

### Two Types of URLs

When you upload a Claude Code transcript, you get two URLs:

| URL Type | Example | Purpose |
|----------|---------|---------|
| **Gist URL** | `https://gist.github.com/yourname/abc123` | Raw file storage |
| **Preview URL** | `https://gisthost.github.io/?abc123/index.html` | Rendered HTML |

### Gist URL (gist.github.com)

- Shows files as **source code** (text)
- Useful for: editing, viewing raw content, forking
- What you see:
  ```
  index.html
  page-001.html
  page-002.html

  (Click any file to see its HTML source code)
  ```

### Preview URL (gisthost.github.io)

- **Renders** the HTML as an actual webpage
- Shows styled transcript with navigation, pagination
- This is what you share with people who want to **read** the transcript

### What is gisthost.github.io?

GitHub Gist stores files but doesn't render HTML directly. Third-party services like `gisthost.github.io` fetch HTML from gists and render them in a browser.

**URL Format:**
```
https://gisthost.github.io/?GIST_ID/FILENAME
```

**Example:**
```
https://gisthost.github.io/?9853fb8191b6cd05d2811b1816a8b0c5/index.html
```

---

## 8. Deleting Gists

### Command Line

**Delete by Gist ID:**
```bash
gh gist delete abc123def456
```

**Delete by full URL:**
```bash
gh gist delete https://gist.github.com/yourname/abc123def456
```

**Confirmation prompt:**
```
? Delete gist abc123def456? Yes
✓ Deleted gist abc123def456
```

### Web Interface

1. Go to `https://gist.github.com/yourname/GIST_ID`
2. Click the dropdown menu (three dots `...` or "Edit")
3. Click "Delete"
4. Confirm deletion

### What Happens After Deletion

| Item | After Deletion |
|------|----------------|
| Gist URL (`gist.github.com/...`) | Returns 404 Not Found |
| Preview URL (`gisthost.github.io/...`) | Shows error (source gone) |
| Local temp files | Still exist until manually deleted |
| Forks by others | Still exist (they own their copy) |

### Clean Up Local Temp Files (Optional)

When `claude-code-transcripts` runs, it creates files in your temp folder. To clean up:

**Windows:**
```bash
# Delete specific folder
rmdir /s "C:\Users\yourname\AppData\Local\Temp\claude-session-xxx"

# Delete all claude-session folders
del /s /q "%TEMP%\claude-session-*"
```

**macOS/Linux:**
```bash
rm -rf /tmp/claude-session-*
```

---

## 9. Common Use Cases

### Use Case 1: Share a Code Snippet

**Scenario:** You wrote a useful function and want to share it with a colleague.

```bash
# Create the gist
gh gist create my_function.py --desc "Date parsing utility"

# Share the URL from the output
# https://gist.github.com/yourname/abc123
```

### Use Case 2: Share Configuration Files

**Scenario:** You want to share your dotfiles or config.

```bash
gh gist create .bashrc .vimrc .gitconfig --desc "My dotfiles" --public
```

### Use Case 3: Bug Report with Code

**Scenario:** You're filing a bug report and need to share reproduction code.

```bash
echo "import buggy_lib
buggy_lib.crash()" | gh gist create --filename reproduce_bug.py --desc "Bug reproduction"
```

### Use Case 4: Share Claude Code Session

**Scenario:** You had a productive Claude Code session and want to share it.

```bash
claude-code-transcripts --gist
# Select session, get shareable URL
```

### Use Case 5: Embed Code in Blog/Documentation

**Scenario:** You're writing a blog post and want to embed code.

1. Create a gist (web or CLI)
2. On the gist page, click "Embed"
3. Copy the script tag:
   ```html
   <script src="https://gist.github.com/yourname/abc123.js"></script>
   ```
4. Paste into your HTML/blog

### Use Case 6: Quick Notes with Version History

**Scenario:** You want to keep notes that you can edit over time.

```bash
# Create
gh gist create notes.md --desc "Project notes"

# Edit later
gh gist edit abc123def456
```

---

## 10. Troubleshooting

### Problem: "gh: command not found"

**Cause:** GitHub CLI not installed or not in PATH.

**Solution:**
```bash
# Windows
winget install GitHub.cli
# Then restart your terminal

# macOS
brew install gh

# Linux
sudo apt install gh
```

### Problem: "gh auth login" fails

**Cause:** Network issues or browser problems.

**Solution:**
Try token-based authentication:
```bash
gh auth login --with-token < my_token.txt
```

Generate token at: https://github.com/settings/tokens

### Problem: "Permission denied" when creating gist

**Cause:** Not authenticated or token lacks permissions.

**Solution:**
```bash
# Check auth status
gh auth status

# Re-authenticate if needed
gh auth logout
gh auth login
```

### Problem: Gist preview URL shows error

**Cause:** The gist was deleted, or gisthost.github.io is temporarily down.

**Solution:**
1. Verify gist exists: `gh gist view GIST_ID`
2. Try alternative preview: `https://gistpreview.github.io/?GIST_ID/index.html`
3. Access raw files directly on gist.github.com

### Problem: "claude-code-transcripts" command not found

**Cause:** Package not installed or not in PATH.

**Solution:**
```bash
# Install with pip
pip install claude-code-transcripts

# Or with uv
uv tool install claude-code-transcripts

# Verify
claude-code-transcripts --help
```

### Problem: "No sessions found" in claude-code-transcripts

**Cause:** Claude Code sessions not in expected location.

**Solution:**
Sessions are stored in:
- Windows: `%USERPROFILE%\.claude\projects\`
- macOS/Linux: `~/.claude/projects/`

Check if sessions exist:
```bash
# Windows
dir "%USERPROFILE%\.claude\projects"

# macOS/Linux
ls ~/.claude/projects/
```

### Problem: Can't delete a gist

**Cause:** You may not own the gist, or it's already deleted.

**Solution:**
```bash
# List your gists first
gh gist list

# Delete by ID from the list
gh gist delete GIST_ID
```

---

## Quick Reference Card

### Essential Commands

```bash
# Setup
gh auth login                    # Authenticate once

# Create
gh gist create file.py           # Create secret gist
gh gist create file.py --public  # Create public gist
gh gist create f1.py f2.py       # Multiple files

# Manage
gh gist list                     # List all your gists
gh gist view ID                  # View a gist
gh gist edit ID                  # Edit a gist
gh gist delete ID                # Delete a gist

# Claude Code Transcripts
claude-code-transcripts --gist   # Convert + deploy session
```

### Important URLs

| Purpose | URL |
|---------|-----|
| Create gist (web) | https://gist.github.com |
| Your gists | https://gist.github.com/YOUR_USERNAME |
| Gist preview | https://gisthost.github.io/?GIST_ID/index.html |
| GitHub CLI docs | https://cli.github.com/manual/gh_gist |

---

## Glossary

| Term | Definition |
|------|------------|
| **Gist** | A simple way to share code snippets on GitHub |
| **Gist ID** | The unique identifier in the URL (e.g., `abc123def456`) |
| **gh** | GitHub's official command-line tool |
| **Public gist** | Visible in search and on your profile |
| **Secret gist** | Unlisted but accessible to anyone with the URL |
| **Fork** | Creating your own copy of someone's gist |
| **gisthost.github.io** | Third-party service that renders HTML from gists |
| **JSONL** | JSON Lines format - one JSON object per line |

---

*Last updated: January 2026*
