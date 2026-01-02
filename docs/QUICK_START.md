# Quick Start Guide

Get started with claude-code-transcripts in 5 minutes! This guide provides hands-on examples you can try immediately.

> **Windows Users:** For detailed step-by-step Windows instructions, see [WINDOWS_SETUP.md](WINDOWS_SETUP.md)

---

## Installation (1 minute)

### Windows (PowerShell)

```powershell
# Step 1: Install uv (if you don't have it)
powershell -ExecutionPolicy ByPass -c "irm https://astral.sh/uv/install.ps1 | iex"

# Step 2: Close and reopen PowerShell, then install the tool
uv tool install claude-code-transcripts

# Step 3: Verify it works
claude-code-transcripts --version
```

### Mac/Linux

```bash
# Step 1: Install uv (if you don't have it)
curl -LsSf https://astral.sh/uv/install.sh | sh

# Step 2: Install the tool
uv tool install claude-code-transcripts

# Step 3: Verify it works
claude-code-transcripts --version
```

**Note:** Run these commands in a regular terminal (PowerShell, Git Bash, Terminal) - NOT inside Claude Code.

---

## 10 Quick Win Use Cases

### Use Case 1: View Your Most Recent Session

**Goal:** See your last Claude Code conversation as a readable webpage.

```bash
claude-code-transcripts
```

**What happens:**
1. A list of recent sessions appears
2. Use arrow keys to pick one, press Enter
3. Your browser opens with the beautiful transcript

**Try it now!** This is the most common way to use the tool.

---

### Use Case 2: View a Specific Session File

**Goal:** Convert a specific JSONL file you have.

```bash
# Find your session files (Mac/Linux)
ls ~/.claude/projects/*/

# Convert a specific file
claude-code-transcripts json ~/.claude/projects/my-project/session_abc.jsonl
```

**Tip:** Session files are in `~/.claude/projects/` on Mac/Linux or `%USERPROFILE%\.claude\projects\` on Windows.

---

### Use Case 3: Save Transcript to a Folder

**Goal:** Save the HTML files to keep permanently.

```bash
# Save to a folder called "my-transcript"
claude-code-transcripts json session.jsonl -o ./my-transcript

# The folder now contains:
# my-transcript/
#   ├── index.html
#   ├── page-001.html
#   ├── page-002.html
#   └── ...
```

**What you get:** HTML files you can open anytime, even offline.

---

### Use Case 4: Share a Transcript Online (GitHub Gist)

**Goal:** Get a shareable link to send to a colleague.

**First-time setup:**
```bash
# Install GitHub CLI (one time)
# Download from: https://cli.github.com/

# Log in (one time)
gh auth login
```

**Share a transcript:**
```bash
claude-code-transcripts json session.jsonl --gist
```

**Output:**
```
Gist: https://gist.github.com/yourname/abc123
Preview: https://gisthost.github.io/?abc123/index.html
```

Send the **Preview** link to anyone - they can view it without installing anything!

---

### Use Case 5: Create a Complete Archive of All Sessions

**Goal:** Backup all your Claude Code sessions as browsable HTML.

```bash
# Create archive of everything
claude-code-transcripts all --open
```

**Result:** Opens a master index showing all your projects and sessions, fully navigable.

**Pro tip:** Run this weekly to keep your archive updated:
```bash
claude-code-transcripts all -o ~/Documents/claude-archive
```

---

### Use Case 6: Preview What Would Be Archived

**Goal:** See what sessions exist before creating a full archive.

```bash
claude-code-transcripts all --dry-run
```

**Output:**
```
Found 5 projects with 23 sessions

Dry run - would convert:

  my-web-app (8 sessions)
    - session_abc123 (2024-01-15)
    - session_def456 (2024-01-14)
    ... and 6 more

  cli-tool (15 sessions)
    ...
```

Useful for understanding what you have before committing to a full conversion.

---

### Use Case 7: Convert a Session from a URL

**Goal:** Convert a session file someone shared with you.

```bash
claude-code-transcripts json https://example.com/shared-session.jsonl
```

**Real-world example:**
```bash
# Convert from a GitHub raw URL
claude-code-transcripts json https://raw.githubusercontent.com/user/repo/main/session.jsonl
```

---

### Use Case 8: Keep the Original File with Your Transcript

**Goal:** Archive both the readable HTML and the source data together.

```bash
claude-code-transcripts json session.jsonl -o ./archive --json
```

**Result:**
```
archive/
├── index.html
├── page-001.html
├── session.jsonl    ← Original file preserved
└── ...
```

**Why this matters:** You can regenerate the HTML later or analyze the raw data.

---

### Use Case 9: Show More Sessions in the Picker

**Goal:** See older sessions that don't appear in the default list.

```bash
# Show 30 recent sessions instead of 10
claude-code-transcripts local --limit 30

# Show 100 sessions
claude-code-transcripts local --limit 100
```

---

### Use Case 10: Link Commits to GitHub

**Goal:** Make git commits in your transcript clickable links to GitHub.

```bash
# Automatic detection (works if you pushed during the session)
claude-code-transcripts json session.jsonl

# Manual specification
claude-code-transcripts json session.jsonl --repo username/repository-name
```

**Result:** Git commits in your transcript become clickable links:
```
[abc1234] Add new feature  → Click to view on GitHub
```

---

### Bonus Use Case 11: Auto-name Output Folders

**Goal:** Automatically create a folder with a meaningful name.

```bash
# Creates ./session_abc123/ (named after the file)
claude-code-transcripts json session_abc123.jsonl -a

# Creates ./transcripts/session_abc123/
claude-code-transcripts json session_abc123.jsonl -o ./transcripts -a
```

**When to use:** When converting multiple sessions and you want organized folder names.

---

### Bonus Use Case 12: Silent Archive Creation

**Goal:** Create an archive without any output (for scripts).

```bash
claude-code-transcripts all -o ./archive --quiet
```

**Use case:** Perfect for cron jobs or backup scripts where you don't need to see progress.

---

### Bonus Use Case 13: Export as Markdown

**Goal:** Get a plain text Markdown file instead of HTML.

```bash
claude-code-transcripts json session.jsonl -o ./output --format markdown
```

**Result:** Creates `session.md` with the full transcript in Markdown format, perfect for including in documentation or GitHub repos.

---

### Bonus Use Case 14: Filter Recent Sessions Only

**Goal:** Archive only sessions from the last month.

```bash
claude-code-transcripts all --since 2024-01-01 --until 2024-01-31
```

**Use case:** When you only want to process a specific date range.

---

### Bonus Use Case 15: Custom Styling

**Goal:** Apply your own CSS to the transcript.

```bash
# Create a custom.css with your styles
echo ".message.user { background: #e0f7fa; }" > custom.css

# Apply it
claude-code-transcripts json session.jsonl --css-file custom.css
```

**Result:** Your custom styles are appended to the default CSS.

---

### Bonus Use Case 16: Dark Mode

**Goal:** View transcripts in dark mode.

Simply click the moon/sun icon in the header of any generated HTML transcript. Your preference is saved in your browser.

---

## Command Cheat Sheet

| Goal | Command |
|------|---------|
| View recent session | `claude-code-transcripts` |
| Convert specific file | `claude-code-transcripts json FILE` |
| Save to folder | `claude-code-transcripts json FILE -o FOLDER` |
| Share via Gist | `claude-code-transcripts json FILE --gist` |
| Archive everything | `claude-code-transcripts all` |
| Preview archive | `claude-code-transcripts all --dry-run` |
| See more sessions | `claude-code-transcripts local --limit 30` |
| Include source file | `claude-code-transcripts json FILE -o FOLDER --json` |
| Link to GitHub | `claude-code-transcripts json FILE --repo OWNER/REPO` |
| Export as Markdown | `claude-code-transcripts json FILE --format markdown` |
| Custom CSS | `claude-code-transcripts json FILE --css-file custom.css` |
| Filter by date | `claude-code-transcripts all --since 2024-01-01` |
| Filter by project | `claude-code-transcripts all --project myproject` |

---

## Common Workflows

### Workflow A: Daily Session Review

Every day after coding, review what you accomplished:

```bash
# 1. Pick from recent sessions
claude-code-transcripts

# 2. Browse the transcript in your browser
# 3. Note insights or areas to improve
```

### Workflow B: Share Work with Team

Share a particularly interesting or educational session:

```bash
# 1. Convert and upload to Gist
claude-code-transcripts json session.jsonl --gist

# 2. Copy the Preview URL
# 3. Share in Slack/Teams/Email
```

### Workflow C: Monthly Backup

Create a monthly backup of all sessions:

```bash
# Create dated archive
claude-code-transcripts all -o ~/Backups/claude-$(date +%Y-%m)
```

Or on Windows:
```cmd
claude-code-transcripts all -o C:\Backups\claude-archive
```

### Workflow D: Project Documentation

When completing a project, document the AI-assisted development:

```bash
# 1. Find project sessions
ls ~/.claude/projects/my-project/

# 2. Convert each significant session
claude-code-transcripts json session1.jsonl -o ./docs/ai-sessions/session1 --json
claude-code-transcripts json session2.jsonl -o ./docs/ai-sessions/session2 --json

# 3. Add to project repository
git add docs/ai-sessions/
git commit -m "Add AI session transcripts for documentation"
```

---

## Next Steps

- **Need more details?** Read the [User Guide](USER_GUIDE.md)
- **Want to contribute?** Read the [Developer Guide](DEVELOPER_GUIDE.md)
- **Having issues?** Check the [Troubleshooting Guide](TROUBLESHOOTING.md)
- **Curious about internals?** Read the [Architecture Guide](ARCHITECTURE.md)

---

## Tips for Success

1. **Start simple** - Use `claude-code-transcripts` with no arguments first
2. **Save important sessions** - Use `-o FOLDER` to keep transcripts you want to reference later
3. **Share discoveries** - Use `--gist` to share interesting sessions with colleagues
4. **Archive regularly** - Run `claude-code-transcripts all` monthly to maintain a searchable history
5. **Include source data** - Use `--json` when archiving for future flexibility
