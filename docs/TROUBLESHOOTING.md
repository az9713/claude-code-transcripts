# Troubleshooting Guide

Solutions to common problems when using claude-code-transcripts.

---

## Table of Contents

1. [Installation Issues](#installation-issues)
2. [Command Not Found](#command-not-found)
3. [File and Path Issues](#file-and-path-issues)
4. [API and Authentication Issues](#api-and-authentication-issues)
5. [Gist Upload Issues](#gist-upload-issues)
6. [Display and Rendering Issues](#display-and-rendering-issues)
7. [Performance Issues](#performance-issues)
8. [Development Issues](#development-issues)

---

## Installation Issues

### Problem: "uv: command not found"

**Symptoms:**
```
bash: uv: command not found
```

**Solution:**

1. Install uv:
   ```bash
   # Mac/Linux
   curl -LsSf https://astral.sh/uv/install.sh | sh

   # Windows PowerShell
   powershell -c "irm https://astral.sh/uv/install.ps1 | iex"
   ```

2. Close and reopen your terminal

3. Verify installation:
   ```bash
   uv --version
   ```

---

### Problem: Python Version Too Old

**Symptoms:**
```
error: Package requires Python >=3.10
```

**Solution:**

1. Check your Python version:
   ```bash
   python --version
   # or
   python3 --version
   ```

2. Install Python 3.10 or newer:

   **Windows:**
   - Download from https://www.python.org/downloads/
   - Check "Add Python to PATH" during installation

   **Mac:**
   ```bash
   brew install python@3.11
   ```

   **Linux (Ubuntu):**
   ```bash
   sudo apt update
   sudo apt install python3.11
   ```

---

### Problem: Installation Fails with Permission Error

**Symptoms:**
```
PermissionError: [Errno 13] Permission denied
```

**Solution:**

Don't use `sudo` with uv. Instead:

1. Ensure uv is installed for your user:
   ```bash
   curl -LsSf https://astral.sh/uv/install.sh | sh
   ```

2. Install the tool:
   ```bash
   uv tool install claude-code-transcripts
   ```

---

## Command Not Found

### Problem: "claude-code-transcripts: command not found"

**Symptoms:**
```
bash: claude-code-transcripts: command not found
```

**Solutions:**

**Option 1: Add uv bin to PATH**

The tool is installed but your terminal can't find it.

```bash
# Mac/Linux - add to ~/.bashrc or ~/.zshrc:
export PATH="$HOME/.local/bin:$PATH"

# Then reload:
source ~/.bashrc  # or ~/.zshrc
```

**Option 2: Use full path**
```bash
~/.local/bin/claude-code-transcripts --help
```

**Option 3: Use uvx instead**
```bash
uvx claude-code-transcripts --help
```

---

### Problem: "ModuleNotFoundError: No module named 'claude_code_transcripts'"

**Symptoms:**
```
ModuleNotFoundError: No module named 'claude_code_transcripts'
```

**Cause:** Running Python directly instead of through uv.

**Solution:**

Use `uv run` for development:
```bash
# Correct
uv run pytest
uv run claude-code-transcripts --help

# Incorrect
pytest
python -m claude_code_transcripts
```

---

## File and Path Issues

### Problem: "No local sessions found"

**Symptoms:**
```
No local sessions found.
```

**Causes and Solutions:**

1. **No Claude Code sessions exist:**
   - Run Claude Code at least once to create session files
   - Sessions are stored in `~/.claude/projects/`

2. **Sessions are in a different location:**
   - Check if files exist:
     ```bash
     # Mac/Linux
     ls ~/.claude/projects/*/

     # Windows
     dir %USERPROFILE%\.claude\projects\
     ```

3. **Sessions are "warmup" or empty:**
   - The tool skips sessions with no meaningful content
   - Try `--limit 50` to see more sessions

---

### Problem: "File not found: session.jsonl"

**Symptoms:**
```
Error: File not found: session.jsonl
```

**Solution:**

Use the full path to the file:

```bash
# Instead of:
claude-code-transcripts json session.jsonl

# Use:
claude-code-transcripts json ~/.claude/projects/my-project/session.jsonl

# Or on Windows:
claude-code-transcripts json C:\Users\YourName\.claude\projects\my-project\session.jsonl
```

---

### Problem: "JSONDecodeError" or "Invalid JSON"

**Symptoms:**
```
json.JSONDecodeError: Expecting value: line 1 column 1
```

**Causes and Solutions:**

1. **File is not valid JSON/JSONL:**
   - Ensure the file is a Claude Code session file
   - Check file contents: `head -5 session.jsonl`

2. **File is corrupted:**
   - Try opening in a text editor
   - Look for incomplete lines or encoding issues

3. **File is in wrong format:**
   - The tool expects JSONL (one JSON per line) or JSON format
   - Don't convert formats manually

---

### Problem: Output folder not created

**Symptoms:**
```
FileNotFoundError: [Errno 2] No such file or directory
```

**Solution:**

Ensure parent directories exist:
```bash
# Create parent directories first
mkdir -p ./path/to/output

# Then run the command
claude-code-transcripts json session.jsonl -o ./path/to/output
```

---

## API and Authentication Issues

### Problem: "Could not retrieve access token from keychain"

**Symptoms (Mac):**
```
Error: Could not retrieve access token from macOS keychain.
Make sure you are logged into Claude Code, or provide --token.
```

**Solutions:**

1. **Log into Claude Code:**
   - Run `claude` in terminal
   - Complete the login process

2. **Provide token manually:**
   - Get your token from Claude Code settings
   - Use: `claude-code-transcripts web --token YOUR_TOKEN`

---

### Problem: "On non-macOS platforms, you must provide --token"

**Symptoms (Windows/Linux):**
```
Error: On non-macOS platforms, you must provide --token with your access token.
```

**Solution:**

The `web` command requires authentication:
```bash
claude-code-transcripts web --token YOUR_TOKEN --org-uuid YOUR_ORG_UUID
```

To find these values:
1. Check `~/.claude.json` for `organizationUuid`
2. Get your token from Claude Code settings

---

### Problem: "API request failed: 401"

**Symptoms:**
```
Error: API request failed: 401 Unauthorized
```

**Causes and Solutions:**

1. **Token expired:**
   - Log into Claude Code again
   - Get a fresh token

2. **Wrong organization UUID:**
   - Check `~/.claude.json`
   - Use the correct `--org-uuid`

3. **Invalid token:**
   - Ensure no extra spaces or characters
   - Copy the token carefully

---

### Problem: "Network error" or "Connection refused"

**Symptoms:**
```
Error: Network error: Connection refused
```

**Solutions:**

1. **Check internet connection:**
   ```bash
   ping api.anthropic.com
   ```

2. **Check firewall/proxy:**
   - Ensure HTTPS traffic is allowed
   - Configure proxy if needed

3. **Wait and retry:**
   - Server may be temporarily unavailable
   - Try again in a few minutes

---

## Gist Upload Issues

### Problem: "gh CLI not found"

**Symptoms:**
```
Error: gh CLI not found. Install it from https://cli.github.com/
```

**Solution:**

1. Install GitHub CLI:
   - Download from https://cli.github.com/
   - Or use package manager:
     ```bash
     # Mac
     brew install gh

     # Windows (Chocolatey)
     choco install gh

     # Linux (apt)
     sudo apt install gh
     ```

2. Authenticate:
   ```bash
   gh auth login
   ```

---

### Problem: "Failed to create gist"

**Symptoms:**
```
Error: Failed to create gist: authentication required
```

**Solution:**

1. Check if you're logged in:
   ```bash
   gh auth status
   ```

2. If not logged in:
   ```bash
   gh auth login
   ```

3. Follow the prompts to authenticate

---

### Problem: "No HTML files found to upload"

**Symptoms:**
```
Error: No HTML files found to upload to gist.
```

**Solution:**

The HTML generation may have failed. Check:

1. Run without `--gist` first to see if HTML generates:
   ```bash
   claude-code-transcripts json session.jsonl -o ./test-output
   ```

2. Check the output directory for files:
   ```bash
   ls ./test-output/
   ```

---

## Display and Rendering Issues

### Problem: Transcript looks broken in browser

**Symptoms:**
- Missing styles
- Broken layout
- JavaScript errors

**Solutions:**

1. **Check browser console:**
   - Press F12 to open developer tools
   - Look for error messages

2. **Try a different browser:**
   - Test in Chrome, Firefox, Safari

3. **Clear browser cache:**
   - Hard refresh: Ctrl+Shift+R (Cmd+Shift+R on Mac)

---

### Problem: Code not syntax highlighted

**Symptoms:**
- Code appears as plain text
- No colors in code blocks

**Cause:** The tool uses basic markdown rendering, not full syntax highlighting.

**Note:** This is a known limitation. Code is displayed in monospace but without language-specific highlighting.

---

### Problem: Images not displaying

**Symptoms:**
- Broken image icons
- "Image not found" errors

**Causes and Solutions:**

1. **Images are base64 encoded:**
   - If images were in the original session, they should display
   - Check if the JSONL contains valid base64 image data

2. **Browser security:**
   - Some browsers block local file images
   - Try serving files through a local server:
     ```bash
     cd output-folder
     python -m http.server 8000
     # Then visit http://localhost:8000
     ```

---

### Problem: Pagination links don't work

**Symptoms:**
- Clicking "Next" does nothing
- Page numbers don't navigate

**Solutions:**

1. **For local files:**
   - Ensure all HTML files are in the same folder
   - Don't rename or move individual files

2. **For Gist preview:**
   - The tool injects JavaScript to fix links
   - If links are broken, regenerate with `--gist`

---

## Performance Issues

### Problem: Command is very slow

**Symptoms:**
- Takes minutes to complete
- System becomes unresponsive

**Causes and Solutions:**

1. **Very large session file:**
   - Files over 100MB may be slow
   - Consider using `all` command with `--dry-run` first

2. **Slow disk:**
   - Write to SSD if available
   - Avoid network drives

3. **Many sessions in archive:**
   - `all` command processes every session
   - Use `--quiet` to reduce output overhead

---

### Problem: Out of memory

**Symptoms:**
```
MemoryError: Unable to allocate
```

**Solutions:**

1. **Close other applications:**
   - Free up system memory

2. **Process fewer sessions:**
   - Use specific file path instead of `all`
   - Process in batches

---

## Development Issues

### Problem: Tests fail with import error

**Symptoms:**
```
ImportError: cannot import name 'X' from 'claude_code_transcripts'
```

**Solution:**

Always run tests with uv:
```bash
uv run pytest
```

Not:
```bash
pytest  # Wrong - uses system Python
```

---

### Problem: Black formatting changes files

**Symptoms:**
- Tests pass locally but fail in CI
- Git shows unexpected changes

**Solution:**

Run Black before committing:
```bash
uv run black .
git add .
git commit -m "Your message"
```

---

### Problem: Snapshot tests fail

**Symptoms:**
```
AssertionError: snapshot does not match
```

**Solutions:**

1. **If changes are intentional:**
   ```bash
   uv run pytest --snapshot-update
   ```

2. **If changes are not intentional:**
   - Review the diff shown in test output
   - Fix the code that caused unintended changes

---

## Getting More Help

### Diagnostic Information

When reporting issues, include:

1. **System info:**
   ```bash
   python --version
   uv --version
   claude-code-transcripts --version
   ```

2. **Operating system:**
   - Windows 10/11, macOS version, Linux distribution

3. **Error message:**
   - Full error text
   - Any traceback

4. **What you tried:**
   - The exact command you ran
   - What you expected to happen

### Where to Get Help

1. **GitHub Issues:**
   https://github.com/simonw/claude-code-transcripts/issues

2. **Search existing issues:**
   Someone may have had the same problem

3. **Create a new issue:**
   Include all diagnostic information above

---

## Quick Reference: Error Messages

| Error Message | Likely Cause | Quick Fix |
|---------------|--------------|-----------|
| `command not found` | Not installed or not in PATH | `uv tool install claude-code-transcripts` |
| `No local sessions found` | No sessions exist | Run Claude Code first |
| `File not found` | Wrong path | Use full path to file |
| `JSONDecodeError` | Invalid file format | Check file contents |
| `401 Unauthorized` | Bad token | Re-authenticate |
| `gh CLI not found` | GitHub CLI missing | Install from cli.github.com |
| `MemoryError` | File too large | Process smaller batches |
