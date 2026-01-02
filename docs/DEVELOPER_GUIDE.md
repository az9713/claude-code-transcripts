# Developer Guide

A comprehensive guide for developers who want to contribute to, modify, or extend the claude-code-transcripts project. This guide assumes you may have experience with traditional programming (C, C++, Java) but are new to Python web development and modern tooling.

---

## Table of Contents

1. [Understanding the Project](#understanding-the-project)
2. [Setting Up Your Development Environment](#setting-up-your-development-environment)
3. [Understanding the Technology Stack](#understanding-the-technology-stack)
4. [Code Walkthrough](#code-walkthrough)
5. [Making Changes](#making-changes)
6. [Testing](#testing)
7. [Debugging](#debugging)
8. [Common Development Tasks](#common-development-tasks)
9. [Best Practices](#best-practices)
10. [Appendix: Key Concepts](#appendix-key-concepts)

---

## Understanding the Project

### What This Project Does

**claude-code-transcripts** converts Claude Code session files into readable HTML pages. Think of it like a "log viewer" that takes raw conversation data and presents it beautifully.

**Input**: JSON or JSONL files containing conversation history
**Output**: HTML files you can view in a web browser

### Key Terminology

| Term | Definition |
|------|------------|
| **Session** | A single conversation with Claude Code, saved as a file |
| **JSONL** | JSON Lines format - each line is a separate JSON object |
| **Logline** | A single entry in the conversation (user message or assistant response) |
| **Tool** | Claude's ability to run commands, read/write files, etc. |
| **Pagination** | Splitting content across multiple pages |
| **Template** | HTML files with placeholders that get filled with data |

### Enhanced Features (Implementation Details)

The following features were added to extend the original functionality. This section helps developers understand where the code lives and how it works.

#### Dark Mode
- **CSS**: Lines ~1022-1039 in `__init__.py` - CSS variables for `[data-theme="dark"]`
- **JavaScript**: Lines ~1178-1200 - Theme toggle logic with localStorage
- **Templates**: `index.html` and `page.html` - Toggle button in header

#### Syntax Highlighting
- **Template**: `base.html` - Highlight.js CDN links
- **JavaScript**: Lines ~1201-1206 - `hljs.highlightAll()` initialization

#### New Tool Renderers (7 tools)
- **Functions**: `render_skill()`, `render_web_fetch()`, `render_web_search()`, `render_task()`, `render_read_tool()`, `render_glob_tool()`, `render_grep_tool()`
- **Macros**: `macros.html` - `skill_tool()`, `web_fetch_tool()`, `web_search_tool()`, `task_tool()`, `read_tool()`, `glob_tool()`, `grep_tool()`
- **Dispatch**: `render_content_block()` function dispatches to appropriate renderer

#### Markdown Export
- **Function**: `render_message_to_markdown()` - Converts messages to Markdown
- **Function**: `generate_markdown()` - Main generator function
- **CLI**: `--format` option added to `json_cmd()` and `local_cmd()`

#### Session Filtering
- **CLI**: `--since`, `--until`, `--project`, `--min-size` options in `all_cmd()`
- **Logic**: Filtering applied after `find_all_sessions()` call

#### Custom CSS/Templates
- **Functions**: `set_custom_template_dir()`, `set_custom_css()`, `get_combined_css()`
- **Loader**: Uses Jinja2's `ChoiceLoader` with `FileSystemLoader` for custom templates
- **CLI**: `--css-file` and `--template-dir` options

#### Parallel Processing
- **Import**: `from concurrent.futures import ThreadPoolExecutor, as_completed`
- **Function**: `generate_batch_html()` uses ThreadPoolExecutor with 4 workers
- **Thread safety**: Lock-protected progress counter

#### Type Hints
- **Import**: `from typing import Optional, List, Dict, Any, Callable, Tuple, Union`
- **Functions**: Added to `generate_html()`, `generate_markdown()`, `generate_batch_html()`, `parse_session_file()`, `render_message()`, `render_content_block()`

---

## Setting Up Your Development Environment

### Prerequisites

Before starting, you need:

1. **Python 3.10 or newer** - The programming language
2. **Git** - Version control system
3. **A code editor** - VS Code, PyCharm, or similar
4. **A terminal** - Command Prompt, PowerShell, or bash

### Step 1: Install Python

**Windows:**
1. Go to https://www.python.org/downloads/
2. Download Python 3.10 or newer
3. Run the installer
4. **IMPORTANT**: Check "Add Python to PATH" during installation
5. Verify installation:
   ```cmd
   python --version
   ```
   You should see `Python 3.10.x` or newer

**macOS:**
```bash
# Using Homebrew (recommended)
brew install python@3.11

# Verify
python3 --version
```

**Linux (Ubuntu/Debian):**
```bash
sudo apt update
sudo apt install python3.11 python3.11-venv
python3.11 --version
```

### Step 2: Install uv (Package Manager)

This project uses **uv** instead of pip. uv is faster and handles dependencies better.

**All platforms:**
```bash
# Install uv
curl -LsSf https://astral.sh/uv/install.sh | sh

# Or on Windows PowerShell:
powershell -c "irm https://astral.sh/uv/install.ps1 | iex"
```

Verify installation:
```bash
uv --version
```

### Step 3: Clone the Repository

```bash
# Navigate to where you want the project
cd ~/projects  # or wherever you keep code

# Clone the repository
git clone https://github.com/simonw/claude-code-transcripts.git

# Enter the project directory
cd claude-code-transcripts
```

### Step 4: Set Up the Development Environment

```bash
# uv automatically creates a virtual environment and installs dependencies
uv sync

# Verify everything works
uv run claude-code-transcripts --version
```

**What just happened?**
- uv created a `.venv` folder containing an isolated Python environment
- uv installed all dependencies listed in `pyproject.toml`
- You can now run project commands using `uv run <command>`

### Step 5: Verify Your Setup

```bash
# Run the test suite
uv run pytest

# All tests should pass
# You should see output like:
# ===== X passed in Y seconds =====
```

If tests pass, your development environment is ready!

---

## Understanding the Technology Stack

### What Each Technology Does

| Technology | What It Is | Why We Use It |
|------------|-----------|---------------|
| **Python** | Programming language | Main language for this project |
| **uv** | Package manager | Manages dependencies, faster than pip |
| **Click** | CLI framework | Makes it easy to build command-line tools |
| **Jinja2** | Template engine | Generates HTML from templates (with ChoiceLoader for custom templates) |
| **httpx** | HTTP client | Fetches data from URLs and APIs |
| **Markdown** | Text format | Converts Markdown text to HTML |
| **pytest** | Test framework | Runs automated tests |
| **concurrent.futures** | Threading | Parallel batch processing with ThreadPoolExecutor |
| **Highlight.js** | JS library | Syntax highlighting (CDN-loaded) |

### Comparison with Traditional Development

If you're coming from C/C++/Java, here's how Python differs:

| Concept | C/C++/Java | Python |
|---------|------------|--------|
| Compilation | Compiled before running | Interpreted directly |
| Type checking | At compile time | At runtime (optional static typing) |
| Package management | Manual/system-specific | pip or uv |
| Entry point | `main()` function | Any script can be run directly |
| Build system | Make/CMake/Maven | pyproject.toml |

---

## Code Walkthrough

### Project Structure Explained

```
claude-code-transcripts/
│
├── src/                          # Source code directory
│   └── claude_code_transcripts/  # The Python package
│       ├── __init__.py           # Main code file (2100+ lines)
│       └── templates/            # HTML templates
│           ├── base.html         # Base layout
│           ├── index.html        # Index page template
│           ├── page.html         # Transcript page template
│           ├── macros.html       # Reusable components
│           ├── master_index.html # Archive index
│           └── project_index.html # Project listing
│
├── tests/                        # Test files
│   ├── conftest.py               # Shared test setup
│   ├── test_all.py               # Tests for batch operations
│   ├── test_generate_html.py     # Tests for HTML generation
│   ├── sample_session.json       # Test data
│   └── sample_session.jsonl      # Test data
│
├── docs/                         # Documentation
│
├── pyproject.toml                # Project configuration
├── README.md                     # User documentation
├── CLAUDE.md                     # AI assistant instructions
└── AGENTS.md                     # Legacy instructions
```

### Understanding `__init__.py`

The main code lives in `src/claude_code_transcripts/__init__.py`. Here's a map of its sections:

```python
# Lines 1-60: Imports and setup
import json, html, os, ...
from concurrent.futures import ThreadPoolExecutor, as_completed
from typing import Optional, List, Dict, Any, Callable, Tuple, Union

# Lines 60-250: Utility functions
def extract_text_from_content(content): ...
def get_session_summary(filepath): ...
def find_local_sessions(folder): ...
def set_custom_template_dir(template_dir): ...  # Template customization
def set_custom_css(css_content): ...            # CSS customization

# Lines 250-550: Session parsing and batch processing
def parse_session_file(filepath): ...
def generate_batch_html(source_folder, output_dir, max_workers=4): ...  # Parallel processing

# Lines 550-950: Rendering functions
def render_content_block(block): ...
def render_message(log_type, message_json, timestamp): ...
def render_skill(tool_input, tool_id): ...      # Skill tool renderer
def render_web_fetch(tool_input, tool_id): ...  # WebFetch renderer
def render_web_search(tool_input, tool_id): ... # WebSearch renderer
def render_task(tool_input, tool_id): ...       # Task tool renderer
def render_read_tool(tool_input, tool_id): ...  # Read tool renderer
def render_glob_tool(tool_input, tool_id): ...  # Glob tool renderer
def render_grep_tool(tool_input, tool_id): ...  # Grep tool renderer

# Lines 950-1250: CSS and JavaScript constants
CSS = """..."""  # Includes dark mode CSS variables
JS = """..."""   # Includes dark mode toggle and highlight.js init

# Lines 1250-1500: Main HTML generation
def generate_html(json_path, output_dir): ...
def generate_markdown(json_path, output_path): ...  # Markdown export

# Lines 1500-2200: CLI commands
@cli.command("local")
def local_cmd(...): ...  # Supports --format, --css-file, --template-dir

@cli.command("json")
def json_cmd(...): ...   # Supports --format, --css-file, --template-dir

@cli.command("all")
def all_cmd(...): ...    # Supports --since, --until, --project, --min-size

# Line 2200+: Entry point
def main():
    cli()
```

### How Data Flows Through the System

```
1. User runs command
        ↓
2. CLI parses arguments (Click)
        ↓
3. Session file is loaded (JSON/JSONL)
        ↓
4. Data is parsed into conversations
        ↓
5. Each message is rendered to HTML
        ↓
6. Templates are filled with rendered content
        ↓
7. HTML files are written to disk
        ↓
8. (Optional) Files uploaded to Gist
```

### Key Data Structures

**Session Entry (from JSONL):**
```python
{
    "type": "user",           # or "assistant"
    "timestamp": "2024-01-15T10:30:00Z",
    "message": {
        "content": "Help me write a function"
        # or content can be a list of blocks
    }
}
```

**Content Block (inside message):**
```python
# Text block
{"type": "text", "text": "Here's my response..."}

# Tool use block
{
    "type": "tool_use",
    "name": "Write",
    "id": "tool_abc123",
    "input": {"file_path": "/path/to/file", "content": "..."}
}

# Tool result block
{"type": "tool_result", "content": "Command executed successfully"}
```

**Conversation (internal structure):**
```python
{
    "user_text": "The user's prompt",
    "timestamp": "2024-01-15T10:30:00Z",
    "messages": [
        ("user", '{"content": "..."}', "timestamp"),
        ("assistant", '{"content": [...]}', "timestamp"),
    ],
    "is_continuation": False
}
```

---

## Making Changes

### The Development Cycle

1. **Create a branch** for your changes
2. **Write a test** that fails (TDD)
3. **Implement the feature** to make the test pass
4. **Run all tests** to ensure nothing broke
5. **Format your code** with Black
6. **Commit** your changes
7. **Push** and create a pull request

### Step-by-Step: Adding a Simple Feature

Let's add a feature that shows the Python version in the --version output.

**Step 1: Create a branch**
```bash
git checkout -b feature/show-python-version
```

**Step 2: Write a failing test**

Create or edit `tests/test_cli.py`:
```python
def test_version_shows_python():
    """Test that --version includes Python version info."""
    from click.testing import CliRunner
    from claude_code_transcripts import cli

    runner = CliRunner()
    result = runner.invoke(cli, ["--version"])

    # This will fail initially
    assert "Python" in result.output
```

**Step 3: Run the test (should fail)**
```bash
uv run pytest tests/test_cli.py -v
```

**Step 4: Implement the feature**

Edit `src/claude_code_transcripts/__init__.py`:
```python
import sys  # Add this import at the top

# Find the @click.version_option and modify it:
@click.version_option(
    None,
    "-v", "--version",
    package_name="claude-code-transcripts",
    message="%(prog)s version %(version)s (Python " + sys.version.split()[0] + ")"
)
```

**Step 5: Run the test again (should pass)**
```bash
uv run pytest tests/test_cli.py -v
```

**Step 6: Run all tests**
```bash
uv run pytest
```

**Step 7: Format code**
```bash
uv run black .
```

**Step 8: Commit**
```bash
git add .
git commit -m "Add Python version to --version output"
```

---

## Testing

### Understanding the Test Suite

Tests are in the `tests/` directory. We use **pytest** for testing.

**Test file naming:**
- Test files must start with `test_`
- Test functions must start with `test_`

**Example test structure:**
```python
def test_function_name():
    """Describe what this test checks."""
    # Arrange - set up test data
    input_data = {"key": "value"}

    # Act - call the function being tested
    result = function_to_test(input_data)

    # Assert - check the result
    assert result == expected_value
```

### Running Tests

```bash
# Run all tests
uv run pytest

# Run with verbose output
uv run pytest -v

# Run a specific test file
uv run pytest tests/test_generate_html.py

# Run a specific test function
uv run pytest tests/test_generate_html.py::test_render_user_message

# Run tests matching a pattern
uv run pytest -k "render"

# Run with coverage report
uv run pytest --cov=claude_code_transcripts
```

### Writing Good Tests

**Test one thing at a time:**
```python
# Good - tests one specific behavior
def test_extract_text_from_string_content():
    result = extract_text_from_content("Hello world")
    assert result == "Hello world"

def test_extract_text_from_list_content():
    content = [{"type": "text", "text": "Hello"}]
    result = extract_text_from_content(content)
    assert result == "Hello"

# Bad - tests too many things
def test_extract_text():
    # Tests string, list, edge cases all in one
    ...
```

**Use descriptive names:**
```python
# Good
def test_render_bash_tool_includes_command():
def test_render_bash_tool_escapes_html():
def test_render_bash_tool_handles_empty_command():

# Bad
def test_bash():
def test_bash2():
```

### Testing HTML Output

For testing HTML generation, check for specific content:

```python
def test_render_message_includes_timestamp():
    html = render_message("user", '{"content": "Hello"}', "2024-01-15T10:00:00Z")
    assert "2024-01-15T10:00:00Z" in html

def test_render_message_has_correct_css_class():
    html = render_message("user", '{"content": "Hello"}', "2024-01-15T10:00:00Z")
    assert 'class="message user"' in html
```

### Snapshot Testing

For complex HTML output, use syrupy for snapshot testing:

```python
def test_full_page_output(snapshot):
    html = generate_page_html(sample_data)
    assert html == snapshot
```

To update snapshots when output changes intentionally:
```bash
uv run pytest --snapshot-update
```

---

## Debugging

### Using Print Statements

The simplest debugging method:

```python
def problematic_function(data):
    print(f"DEBUG: data = {data}")  # Add this
    print(f"DEBUG: type = {type(data)}")
    result = process(data)
    print(f"DEBUG: result = {result}")
    return result
```

### Using the Python Debugger (pdb)

For interactive debugging:

```python
def problematic_function(data):
    import pdb; pdb.set_trace()  # Execution stops here
    result = process(data)
    return result
```

When execution stops, you can:
- `n` - next line
- `s` - step into function
- `c` - continue execution
- `p variable` - print variable value
- `q` - quit debugger

### Using pytest with Debugging

```bash
# Stop at first failure and drop into debugger
uv run pytest --pdb

# Show print statements (normally hidden)
uv run pytest -s

# Show local variables on failure
uv run pytest -l
```

### Common Issues and Solutions

**Issue: ImportError**
```bash
ModuleNotFoundError: No module named 'claude_code_transcripts'
```
**Solution:** Make sure you're running with `uv run`:
```bash
uv run pytest  # Correct
pytest         # Wrong - doesn't use virtual environment
```

**Issue: Test can't find sample files**
```bash
FileNotFoundError: sample_session.json
```
**Solution:** Tests should use paths relative to the test file:
```python
from pathlib import Path
TEST_DIR = Path(__file__).parent
sample_file = TEST_DIR / "sample_session.json"
```

---

## Common Development Tasks

### Adding a New CLI Command

**Step 1:** Add the command in `__init__.py`:
```python
@cli.command("new-command")
@click.option("--option", help="Description")
def new_command_cmd(option):
    """Description of what this command does."""
    click.echo(f"Running with option: {option}")
```

**Step 2:** Add tests:
```python
def test_new_command():
    runner = CliRunner()
    result = runner.invoke(cli, ["new-command", "--option", "value"])
    assert result.exit_code == 0
    assert "Running with option: value" in result.output
```

### Adding a New Rendering Function

**Step 1:** Write the test:
```python
def test_render_new_tool():
    block = {
        "type": "tool_use",
        "name": "NewTool",
        "id": "tool_123",
        "input": {"param": "value"}
    }
    result = render_content_block(block)
    assert "NewTool" in result
    assert "value" in result
```

**Step 2:** Add the function:
```python
def render_new_tool(tool_input, tool_id):
    """Render NewTool calls."""
    param = tool_input.get("param", "")
    return f'<div class="tool-use"><strong>NewTool</strong>: {html.escape(param)}</div>'
```

**Step 3:** Wire it up in `render_content_block`:
```python
def render_content_block(block):
    # ... existing code ...
    elif block_type == "tool_use":
        tool_name = block.get("name", "")
        if tool_name == "NewTool":
            return render_new_tool(tool_input, tool_id)
```

### Modifying the CSS

The CSS is stored in the `CSS` constant:

```python
CSS = """
:root {
    --bg-color: #f5f5f5;
    --card-bg: #ffffff;
    /* ... */
}

/* Dark mode CSS variables */
[data-theme="dark"] {
    --bg-color: #1a1a1a;
    --card-bg: #2d2d2d;
    /* ... */
}
/* ... rest of CSS ... */
"""
```

To add a new style:
1. Find the `CSS` constant (~line 950)
2. Add your CSS rules (include both light and dark mode variants)
3. Test with a sample session

### Adding a New Output Format

The tool supports HTML (default) and Markdown. To add another format:

**Step 1:** Create a generator function:
```python
def generate_my_format(json_path, output_path, github_repo=None):
    """Generate output in MyFormat from session file."""
    data = parse_session_file(json_path)
    # Convert data to your format
    with open(output_path, 'w') as f:
        f.write(formatted_content)
```

**Step 2:** Add to CLI options:
```python
@click.option("--format", type=click.Choice(["html", "markdown", "myformat"]))
def json_cmd(format_type, ...):
    if format_type == "myformat":
        generate_my_format(...)
```

**Step 3:** Add rendering function for messages:
```python
def render_message_to_myformat(log_type, message_json, timestamp):
    """Render a single message to MyFormat."""
    # Return formatted string
```

### Modifying Templates

Templates are in `src/claude_code_transcripts/templates/`.

**To modify the page layout:**
1. Edit `templates/page.html`
2. Test with sample data

**To add a new reusable component:**
1. Add a macro in `templates/macros.html`:
   ```html
   {% macro my_component(param) %}
   <div class="my-component">{{ param }}</div>
   {% endmacro %}
   ```
2. Use it in Python:
   ```python
   return _macros.my_component("value")
   ```

---

## Best Practices

### Code Style

1. **Run Black before every commit:**
   ```bash
   uv run black .
   ```

2. **Write docstrings for public functions:**
   ```python
   def generate_html(json_path, output_dir, github_repo=None):
       """Generate HTML transcript from a session file.

       Args:
           json_path: Path to the JSON or JSONL session file
           output_dir: Directory to write output HTML files
           github_repo: Optional GitHub repo for commit links (owner/name)

       Returns:
           None. Files are written to output_dir.
       """
   ```

3. **Use meaningful variable names:**
   ```python
   # Good
   conversation_messages = []
   current_timestamp = entry.get("timestamp")

   # Bad
   cm = []
   ts = entry.get("timestamp")
   ```

### Git Workflow

1. **Create branches for features:**
   ```bash
   git checkout -b feature/my-feature
   ```

2. **Make small, focused commits:**
   ```bash
   git commit -m "Add rendering for NewTool"
   git commit -m "Add tests for NewTool rendering"
   git commit -m "Update documentation for NewTool"
   ```

3. **Write clear commit messages:**
   ```
   Add support for rendering NewTool blocks

   - Add render_new_tool() function
   - Wire up in render_content_block()
   - Add CSS styles for new component
   - Include tests for edge cases
   ```

### Testing Best Practices

1. **Test edge cases:**
   ```python
   def test_render_with_empty_input():
       result = render_function({})
       assert result == ""  # or appropriate default

   def test_render_with_none_input():
       result = render_function(None)
       assert result == ""
   ```

2. **Test error conditions:**
   ```python
   def test_invalid_json_file():
       with pytest.raises(json.JSONDecodeError):
           parse_session_file("not_json.txt")
   ```

3. **Use fixtures for common setup:**
   ```python
   # In conftest.py
   @pytest.fixture
   def sample_message():
       return {"type": "user", "content": "Hello"}

   # In tests
   def test_render_user(sample_message):
       result = render_message(sample_message)
       assert "Hello" in result
   ```

---

## Appendix: Key Concepts

### What is a Virtual Environment?

A virtual environment is an isolated Python installation. It keeps project dependencies separate from system Python and other projects.

```bash
# uv creates .venv automatically
# The virtual environment contains:
.venv/
├── bin/         # Python and installed commands
├── lib/         # Installed packages
└── pyvenv.cfg   # Configuration
```

### What is Click?

Click is a Python library for creating command-line interfaces. It uses decorators to define commands:

```python
import click

@click.command()
@click.option("--name", default="World", help="Name to greet")
def hello(name):
    """Simple program that greets NAME."""
    click.echo(f"Hello, {name}!")

if __name__ == "__main__":
    hello()
```

Usage:
```bash
python hello.py --name=Claude
# Output: Hello, Claude!
```

### What is Jinja2?

Jinja2 is a template engine. It lets you write HTML with placeholders:

**Template (template.html):**
```html
<!DOCTYPE html>
<html>
<head><title>{{ title }}</title></head>
<body>
    <h1>{{ title }}</h1>
    {% for item in items %}
    <p>{{ item }}</p>
    {% endfor %}
</body>
</html>
```

**Python code:**
```python
from jinja2 import Template

template = Template(open("template.html").read())
html = template.render(
    title="My Page",
    items=["One", "Two", "Three"]
)
```

### What is JSON vs JSONL?

**JSON (JavaScript Object Notation):**
```json
{
    "loglines": [
        {"type": "user", "message": "Hello"},
        {"type": "assistant", "message": "Hi there!"}
    ]
}
```
- Single object per file
- Must be valid JSON as a whole

**JSONL (JSON Lines):**
```
{"type": "user", "message": "Hello"}
{"type": "assistant", "message": "Hi there!"}
```
- One JSON object per line
- Each line is independent
- Easier to stream/append

### What is an HTTP Client?

httpx is used to make HTTP requests (like a web browser, but in code):

```python
import httpx

# GET request
response = httpx.get("https://api.example.com/data")
data = response.json()

# POST request
response = httpx.post(
    "https://api.example.com/submit",
    json={"key": "value"}
)
```

---

## Next Steps

1. Read the [Architecture Guide](ARCHITECTURE.md) to understand the system design
2. Try the [Quick Start Guide](QUICK_START.md) to see the tool in action
3. Check the [Troubleshooting Guide](TROUBLESHOOTING.md) if you encounter issues
4. Browse existing issues on GitHub for ideas to contribute
