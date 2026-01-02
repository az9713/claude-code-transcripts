# User Guide

A comprehensive guide for using claude-code-transcripts. This guide is written for users who may not have extensive technical experience and want to understand every feature of the tool.

---

## Table of Contents

1. [What Is Claude Code Transcripts?](#what-is-claude-code-transcripts)
2. [Installation](#installation)
3. [Quick Start](#quick-start)
4. [Understanding the Output](#understanding-the-output)
5. [Commands Reference](#commands-reference)
6. [Options Reference](#options-reference)
7. [Output Formats](#output-formats)
8. [Customization](#customization)
9. [Sharing Transcripts](#sharing-transcripts)
10. [Working with Archives](#working-with-archives)
11. [Tips and Tricks](#tips-and-tricks)
12. [Glossary](#glossary)

---

## What Is Claude Code Transcripts?

### The Problem

When you use Claude Code (the AI coding assistant), your conversations are saved in technical files that are hard to read. These files look like this:

```
{"type":"user","timestamp":"2024-01-15T10:00:00Z","message":{"content":"Help me"}}
{"type":"assistant","timestamp":"2024-01-15T10:00:01Z","message":{"content":[...]}}
```

### The Solution

**claude-code-transcripts** converts these technical files into beautiful, readable HTML pages:

- Clean, mobile-friendly design
- Easy navigation between pages
- Syntax highlighting for code
- Pretty display of tool usage (file edits, commands, etc.)
- Timeline showing your prompts and commits

### What You Can Do

**Core capabilities:**
- **View any Claude Code session** as a readable webpage
- **Share transcripts** with others via GitHub Gist
- **Create archives** of all your Claude Code sessions
- **Import web sessions** from the Claude API

**Enhanced capabilities (new):**
- **Toggle dark mode** for comfortable viewing in any lighting
- **Syntax highlighting** for code blocks using Highlight.js
- **Export to Markdown** for documentation or GitHub repos
- **Filter sessions** by date, project name, or file size
- **Customize styling** with your own CSS or templates
- **Faster batch processing** with parallel conversion

---

## Installation

### What You Need First

1. **Python 3.10 or newer**
2. **uv** (a Python package manager)

### Step 1: Check If Python Is Installed

Open your terminal (Command Prompt on Windows, Terminal on Mac/Linux) and type:

```bash
python --version
```

You should see something like `Python 3.11.5`. If you see an error or version lower than 3.10:

**Windows:**
1. Go to https://www.python.org/downloads/
2. Click the big yellow "Download Python" button
3. Run the installer
4. **Important:** Check "Add Python to PATH" at the bottom of the installer
5. Click "Install Now"

**Mac:**
```bash
# If you have Homebrew installed:
brew install python@3.11

# Otherwise, download from python.org
```

**Linux (Ubuntu/Debian):**
```bash
sudo apt update
sudo apt install python3.11
```

### Step 2: Install uv

**Windows (PowerShell):**
```powershell
powershell -c "irm https://astral.sh/uv/install.ps1 | iex"
```

**Mac/Linux:**
```bash
curl -LsSf https://astral.sh/uv/install.sh | sh
```

After installation, close and reopen your terminal.

### Step 3: Install claude-code-transcripts

```bash
uv tool install claude-code-transcripts
```

### Step 4: Verify Installation

```bash
claude-code-transcripts --version
```

You should see the version number.

### Alternative: Run Without Installing

If you just want to try it once:

```bash
uvx claude-code-transcripts --help
```

---

## Quick Start

### View Your Most Recent Session

Just run the command with no arguments:

```bash
claude-code-transcripts
```

This will:
1. Show you a list of recent sessions
2. Let you pick one with arrow keys
3. Generate HTML files
4. Open the result in your web browser

### What You'll See

After selecting a session, the tool creates HTML files and opens your browser. You'll see:

1. **Index Page** - An overview showing:
   - All your prompts
   - Git commits made during the session
   - Statistics (number of tool calls, etc.)

2. **Transcript Pages** - Detailed pages showing:
   - Your messages (in blue)
   - Claude's responses (in gray)
   - Tool results (in orange)
   - Code with syntax highlighting

---

## Understanding the Output

### The Index Page

The index page (`index.html`) shows a timeline of your session:

```
┌─────────────────────────────────────────┐
│ Session Transcript                       │
│ 12 prompts • 156 messages • 45 tools     │
├─────────────────────────────────────────┤
│ 1. Help me create a Python function      │
│    10:00 AM · 3 read · 2 edit · 1 bash   │
├─────────────────────────────────────────┤
│ ■ abc1234 Add new function              │  ← Commit
├─────────────────────────────────────────┤
│ 2. Now add unit tests                    │
│    10:15 AM · 2 read · 3 write           │
└─────────────────────────────────────────┘
```

**What the numbers mean:**
- `12 prompts` - You sent 12 messages to Claude
- `156 messages` - Total back-and-forth messages
- `45 tools` - Claude used 45 tools (file reads, edits, commands)
- `3 read` - Claude read 3 files
- `2 edit` - Claude edited 2 files
- `1 bash` - Claude ran 1 command

### The Transcript Pages

Each transcript page shows 5 conversations. A conversation includes:

**Your message (blue box):**
```
┌────────────────────────────────────┐
│ USER                    10:00 AM   │
├────────────────────────────────────┤
│ Help me create a function that     │
│ checks if a number is prime        │
└────────────────────────────────────┘
```

**Claude's response (gray box):**
```
┌────────────────────────────────────┐
│ ASSISTANT               10:00 AM   │
├────────────────────────────────────┤
│ I'll help you create a prime       │
│ checking function.                 │
│                                    │
│ ┌─ Write: /path/to/file.py ──────┐ │
│ │ def is_prime(n):                │ │
│ │     if n < 2:                   │ │
│ │         return False            │ │
│ │ ...                             │ │
│ └────────────────────────────────┘ │
└────────────────────────────────────┘
```

**Tool result (orange box):**
```
┌────────────────────────────────────┐
│ TOOL REPLY              10:00 AM   │
├────────────────────────────────────┤
│ File written successfully          │
└────────────────────────────────────┘
```

### Navigation

At the bottom of each page, you'll find navigation buttons:

```
[Index] [<< Prev] [1] [2] [3] [4] [5] [Next >>]
```

- Click **Index** to go back to the overview
- Click page numbers to jump to specific pages
- Use **Prev/Next** to move between pages

---

## Commands Reference

### Command: `local` (Default)

Convert sessions stored on your computer.

```bash
# Interactive picker - choose from recent sessions
claude-code-transcripts

# Same as above (explicit command)
claude-code-transcripts local

# Show more sessions to choose from
claude-code-transcripts local --limit 20
```

**When to use:** This is your everyday command. Use it whenever you want to view a recent session.

### Command: `json`

Convert a specific file (JSON or JSONL format).

```bash
# Convert a local file
claude-code-transcripts json /path/to/session.jsonl

# Convert a file from a URL
claude-code-transcripts json https://example.com/session.json
```

**When to use:** When you have a specific session file you want to convert, or when someone shares a session file with you.

### Command: `web`

Import sessions from the Claude API (web sessions).

```bash
# Interactive picker - choose from web sessions
claude-code-transcripts web

# Import a specific session by ID
claude-code-transcripts web session_abc123
```

**When to use:** When you want to convert sessions from Claude Code running in a web browser (not the local CLI tool).

**Note:** On Mac, credentials are read automatically from your keychain. On other systems, you need to provide `--token` and `--org-uuid`.

### Command: `all`

Convert ALL your sessions to a browsable archive.

```bash
# Create archive of all sessions
claude-code-transcripts all

# See what would be converted without doing it
claude-code-transcripts all --dry-run

# Open the archive in your browser when done
claude-code-transcripts all --open
```

**When to use:** When you want to create a complete backup/archive of all your Claude Code sessions.

---

## Options Reference

### Output Options

These options work with all commands:

#### `-o, --output DIRECTORY`

Save output to a specific folder.

```bash
# Save to a specific folder
claude-code-transcripts json session.jsonl -o ./my-transcript

# Save to your desktop (Windows)
claude-code-transcripts -o C:\Users\YourName\Desktop\transcript

# Save to your desktop (Mac)
claude-code-transcripts -o ~/Desktop/transcript
```

**Default behavior:** If you don't specify `-o`, files go to a temporary folder and open in your browser.

#### `-a, --output-auto`

Automatically name the output folder based on the session.

```bash
# Creates a folder named after the session
claude-code-transcripts json session.jsonl -a
# Output: ./session/ (folder named after the file)

# Combine with -o to set the parent folder
claude-code-transcripts json session.jsonl -o ./transcripts -a
# Output: ./transcripts/session/
```

#### `--open`

Open the generated HTML in your web browser.

```bash
claude-code-transcripts json session.jsonl -o ./output --open
```

**Default behavior:** If you don't specify `-o`, files always open in the browser automatically.

#### `--repo OWNER/NAME`

Specify a GitHub repository for commit links.

```bash
claude-code-transcripts json session.jsonl --repo simonw/my-project
```

**How it works:** When Claude makes git commits, the transcript shows them as clickable links to GitHub.

**Default behavior:** The tool tries to detect the repo automatically from git push output in the session.

#### `--json`

Include the original session file in the output folder.

```bash
claude-code-transcripts json session.jsonl -o ./output --json
```

**When to use:** When you want to keep the source data together with the HTML output.

### Sharing Options

#### `--gist`

Upload to GitHub Gist and get a shareable link.

```bash
claude-code-transcripts json session.jsonl --gist
```

**Output:**
```
Gist: https://gist.github.com/yourname/abc123
Preview: https://gisthost.github.io/?abc123/index.html
```

**Requirements:** You need the GitHub CLI (`gh`) installed and authenticated:
1. Install from https://cli.github.com/
2. Run `gh auth login`

### Local Command Options

#### `--limit NUMBER`

Control how many sessions appear in the picker.

```bash
# Show 20 recent sessions
claude-code-transcripts local --limit 20

# Show 50 recent sessions
claude-code-transcripts local --limit 50
```

**Default:** 10 sessions

### Web Command Options

#### `--token TOKEN`

Provide your API access token (required on non-Mac systems).

```bash
claude-code-transcripts web --token your-api-token-here
```

#### `--org-uuid UUID`

Provide your organization UUID (required on non-Mac systems).

```bash
claude-code-transcripts web --token abc123 --org-uuid xyz789
```

### All Command Options

#### `-s, --source DIRECTORY`

Specify where to look for sessions.

```bash
claude-code-transcripts all -s /path/to/claude/projects
```

**Default:** `~/.claude/projects`

#### `--include-agents`

Include agent session files (normally excluded).

```bash
claude-code-transcripts all --include-agents
```

#### `--dry-run`

Show what would be converted without actually doing it.

```bash
claude-code-transcripts all --dry-run
```

**Output:**
```
Found 5 projects with 23 sessions

Dry run - would convert:

  my-project (8 sessions)
    - session_abc (2024-01-15)
    - session_def (2024-01-14)
    - session_ghi (2024-01-13)
    ... and 5 more

  another-project (15 sessions)
    ...
```

#### `-q, --quiet`

Suppress output messages.

```bash
claude-code-transcripts all --quiet
```

#### `--since DATE`

Only include sessions created after this date.

```bash
claude-code-transcripts all --since 2024-01-01
```

**Format:** `YYYY-MM-DD` or `YYYY-MM-DDTHH:MM:SS`

#### `--until DATE`

Only include sessions created before this date.

```bash
claude-code-transcripts all --until 2024-12-31
```

#### `--project NAME`

Only include sessions from projects containing this name.

```bash
claude-code-transcripts all --project my-app
```

#### `--min-size KB`

Only include sessions larger than this size in kilobytes.

```bash
claude-code-transcripts all --min-size 50
```

---

## Output Formats

### HTML (Default)

The default format creates paginated HTML files with:

- **Syntax highlighting** for code using Highlight.js
- **Dark mode toggle** in the header (saved to browser localStorage)
- **Collapsible sections** for long content
- **Mobile-friendly** responsive design

### Markdown

Export to a single Markdown file for documentation:

```bash
claude-code-transcripts json session.jsonl --format markdown
claude-code-transcripts local --format markdown
```

The Markdown output includes:
- User and assistant messages with clear headers
- Tool calls formatted as code blocks
- Code snippets preserved with syntax highlighting hints

**When to use Markdown:**
- Including transcripts in GitHub repos
- Importing into documentation systems
- Plain text archives

---

## Customization

### Dark Mode

Every generated HTML page includes a dark mode toggle in the header. Click the moon/sun icon to switch themes. Your preference is automatically saved.

### Custom CSS

Append your own CSS to customize the appearance:

```bash
claude-code-transcripts json session.jsonl --css-file ./my-styles.css
```

**Example custom.css:**
```css
/* Change user message colors */
.message.user {
    background: #e0f7fa;
    border-left-color: #00acc1;
}

/* Larger code font */
pre code {
    font-size: 16px;
}
```

### Custom Templates

Override the Jinja2 templates for complete control:

```bash
claude-code-transcripts json session.jsonl --template-dir ./my-templates
```

Your template directory should contain any of these files to override:
- `base.html` - Base layout with CSS/JS
- `page.html` - Transcript page layout
- `index.html` - Session index page
- `macros.html` - Reusable components

Templates not in your directory fall back to defaults.

---

## Sharing Transcripts

### Method 1: GitHub Gist (Recommended)

The easiest way to share a transcript online.

**Step 1:** Install GitHub CLI
- Download from https://cli.github.com/
- Run the installer

**Step 2:** Authenticate
```bash
gh auth login
```
Follow the prompts to log in with your GitHub account.

**Step 3:** Generate and share
```bash
claude-code-transcripts json session.jsonl --gist
```

**You'll get:**
```
Gist: https://gist.github.com/yourname/abc123def456
Preview: https://gisthost.github.io/?abc123def456/index.html
```

Share the **Preview** link with anyone!

### Method 2: Save and Share Files

**Step 1:** Generate to a folder
```bash
claude-code-transcripts json session.jsonl -o ./my-transcript
```

**Step 2:** Zip the folder
- Windows: Right-click folder → Send to → Compressed folder
- Mac: Right-click folder → Compress

**Step 3:** Share the zip file via email, Slack, etc.

### Method 3: Host on Your Website

If you have a website, you can upload the generated files:

```bash
# Generate files
claude-code-transcripts json session.jsonl -o ./transcript

# Upload the folder contents to your web server
# Files needed: index.html, page-001.html, page-002.html, etc.
```

---

## Working with Archives

### Creating an Archive

An archive is a collection of ALL your Claude Code sessions, organized by project.

```bash
# Create archive (default location: ./claude-archive)
claude-code-transcripts all

# Create archive in a specific location
claude-code-transcripts all -o ~/Documents/my-archive

# Create and open in browser
claude-code-transcripts all --open
```

### Archive Structure

```
claude-archive/
├── index.html                 # Master index (lists all projects)
├── my-project/
│   ├── index.html             # Project index (lists sessions)
│   ├── session_abc123/
│   │   ├── index.html         # Session timeline
│   │   ├── page-001.html      # Transcript page 1
│   │   └── page-002.html      # Transcript page 2
│   └── session_def456/
│       └── ...
└── another-project/
    └── ...
```

### Navigating the Archive

1. Open `claude-archive/index.html` in your browser
2. You'll see a list of all projects with session counts
3. Click a project to see its sessions
4. Click a session to view the transcript

### Updating the Archive

The `all` command recreates everything from scratch. Run it periodically to include new sessions:

```bash
# This overwrites the existing archive with fresh content
claude-code-transcripts all -o ./claude-archive
```

---

## Enhanced Features Reference

This section provides detailed documentation for features added beyond the original tool.

### Dark Mode

The dark mode feature provides comfortable viewing in low-light environments.

**How to use:**
1. Look for the moon icon (🌙) in the top-right corner of any transcript page
2. Click to switch to dark mode (icon changes to sun ☀️)
3. Click again to return to light mode

**How it works:**
- Your preference is saved to browser localStorage
- If no preference is set, it respects your system's dark mode setting
- Works on all pages: index, transcript pages, and archive pages

**CSS variables affected:**
- Background colors become darker (#1a1a1a base)
- Text becomes light (#e0e0e0)
- Code blocks use dark theme
- All tool displays adapt to dark theme

### Syntax Highlighting

Code blocks in transcripts are automatically syntax-highlighted using Highlight.js.

**Supported languages:** JavaScript, Python, TypeScript, Bash, JSON, HTML, CSS, and 180+ more.

**How it works:**
- Highlight.js is loaded from CDN (requires internet connection)
- Language is auto-detected from code content
- Applies to code in assistant responses and tool outputs

### New Tool Renderers

Seven additional Claude Code tools are now rendered with dedicated displays:

| Tool | Icon | What it shows |
|------|------|---------------|
| **Skill** | 🎯 | Skill name and optional arguments |
| **WebFetch** | 🌐 | Clickable URL and the prompt used |
| **WebSearch** | 🔍 | The search query |
| **Task** | 🤖 | Subagent type, description, and prompt |
| **Read** | 📄 | File path with filename extracted |
| **Glob** | 📁 | Glob pattern and search path |
| **Grep** | 🔎 | Regex pattern, path, and output mode |

These complement the original renderers for Write (📝), Edit (✏️), Bash ($), and TodoWrite (☰).

### Markdown Export

Export transcripts as Markdown files instead of HTML.

**Usage:**
```bash
claude-code-transcripts json session.jsonl --format markdown
claude-code-transcripts local --format markdown
```

**Output format:**
- Single `.md` file containing the full transcript
- User/Assistant messages with clear headers
- Tool calls formatted as code blocks
- Suitable for GitHub repos, documentation, or plain-text archives

### Session Filtering

Filter which sessions are included in batch conversion.

**Date filtering:**
```bash
# Sessions after January 1, 2024
claude-code-transcripts all --since 2024-01-01

# Sessions before December 31, 2024
claude-code-transcripts all --until 2024-12-31

# Sessions in a specific range
claude-code-transcripts all --since 2024-01-01 --until 2024-01-31
```

**Project filtering:**
```bash
# Only projects containing "myapp" in the name
claude-code-transcripts all --project myapp
```

**Size filtering:**
```bash
# Only sessions larger than 50 KB
claude-code-transcripts all --min-size 50
```

**Combining filters:**
```bash
# Large sessions from a specific project in the last month
claude-code-transcripts all --project myapp --min-size 100 --since 2024-12-01
```

### Custom CSS

Append your own CSS to customize the appearance.

**Usage:**
```bash
claude-code-transcripts json session.jsonl --css-file ./my-styles.css
```

**Example custom.css:**
```css
/* Custom user message colors */
.message.user {
    background: #e0f7fa;
    border-left-color: #00acc1;
}

/* Larger fonts for accessibility */
body {
    font-size: 18px;
}

/* Custom dark mode overrides */
[data-theme="dark"] .message.user {
    background: #004d40;
}
```

Your CSS is appended after the default styles, so your rules take precedence.

### Custom Templates

Override the Jinja2 templates for complete control over HTML structure.

**Usage:**
```bash
claude-code-transcripts json session.jsonl --template-dir ./my-templates
```

**Template files you can override:**
- `base.html` - Base layout with CSS/JS injection
- `page.html` - Transcript page layout
- `index.html` - Session index page with timeline
- `macros.html` - Reusable rendering components

Templates not in your directory automatically fall back to defaults.

### Parallel Processing

Batch conversion uses parallel processing for faster results.

**How it works:**
- Uses Python's ThreadPoolExecutor with 4 worker threads
- Each session is converted independently
- Progress tracking is thread-safe
- Significantly faster for large archives (100+ sessions)

---

## Tips and Tricks

### Tip 1: Create an Alias

If you use this tool often, create a shortcut:

**Mac/Linux (add to ~/.bashrc or ~/.zshrc):**
```bash
alias cct='claude-code-transcripts'
```

Now you can just type:
```bash
cct          # View recent session
cct --gist   # Share to gist
```

### Tip 2: Use with Git History

When working on a project with git, the tool automatically links commits:

```bash
# Commits become clickable links to GitHub
claude-code-transcripts json session.jsonl --repo owner/repo
```

### Tip 3: Quick Preview

Want to quickly see what's in a session without saving files?

```bash
# Opens in browser, files go to temp folder (cleaned up later)
claude-code-transcripts json session.jsonl
```

### Tip 4: Batch Convert for Backup

Create a script to regularly archive your sessions:

**backup.sh (Mac/Linux):**
```bash
#!/bin/bash
DATE=$(date +%Y-%m-%d)
claude-code-transcripts all -o ~/Backups/claude-$DATE --quiet
```

**backup.bat (Windows):**
```batch
@echo off
for /f "tokens=2 delims==" %%a in ('wmic OS Get localdatetime /value') do set "dt=%%a"
set "DATE=%dt:~0,4%-%dt:~4,2%-%dt:~6,2%"
claude-code-transcripts all -o C:\Backups\claude-%DATE% --quiet
```

### Tip 5: Include Source Files

When sharing or archiving, include the original session file:

```bash
claude-code-transcripts json session.jsonl -o ./output --json --gist
```

This way, you or others can re-generate the HTML later if needed.

---

## Glossary

| Term | Definition |
|------|------------|
| **Archive** | A collection of all your Claude Code sessions organized by project |
| **CLI** | Command Line Interface - a text-based way to interact with programs |
| **Gist** | A simple way to share files on GitHub |
| **Git** | Version control system that tracks changes to code |
| **GitHub** | A website for hosting and sharing code |
| **HTML** | HyperText Markup Language - the language web pages are written in |
| **JSON** | JavaScript Object Notation - a data format (single object per file) |
| **JSONL** | JSON Lines - a data format (one JSON object per line) |
| **Pagination** | Splitting content across multiple pages |
| **Session** | A single conversation with Claude Code |
| **Terminal** | A text-based interface for running commands |
| **Tool** | An action Claude can take (read file, write file, run command) |
| **Transcript** | A readable record of a conversation |
| **uv** | A fast Python package manager |

---

## Getting Help

### Command Help

```bash
# General help
claude-code-transcripts --help

# Help for a specific command
claude-code-transcripts local --help
claude-code-transcripts json --help
claude-code-transcripts web --help
claude-code-transcripts all --help
```

### Common Issues

See the [Troubleshooting Guide](TROUBLESHOOTING.md) for solutions to common problems.

### Report a Bug

If you find a bug, report it at:
https://github.com/simonw/claude-code-transcripts/issues

Include:
1. What you were trying to do
2. What happened instead
3. The error message (if any)
4. Your operating system and Python version
