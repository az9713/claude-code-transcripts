# Claude Code Transcripts - Development Guide

This file provides instructions for AI assistants (like Claude) working on this codebase.

## Project Overview

**claude-code-transcripts** is a Python CLI tool that converts Claude Code session files (JSON/JSONL) into clean, mobile-friendly HTML transcripts with pagination.

- **Author**: Simon Willison
- **License**: Apache-2.0
- **Repository**: https://github.com/simonw/claude-code-transcripts

## Quick Reference

### Package Management

This project uses **uv** for dependency management (NOT pip, NOT poetry).

```bash
# Run tests
uv run pytest

# Run the development CLI
uv run claude-code-transcripts --help

# Format code with Black
uv run black .

# Add a dependency
uv add <package-name>

# Add a dev dependency
uv add --dev <package-name>
```

### Project Structure

```
claude-code-transcripts/
├── src/claude_code_transcripts/
│   ├── __init__.py          # Main implementation (all code here)
│   └── templates/            # Jinja2 HTML templates
│       ├── base.html         # Base template
│       ├── index.html        # Session index page
│       ├── page.html         # Transcript page
│       ├── macros.html       # Reusable rendering macros
│       ├── master_index.html # Archive master index
│       ├── project_index.html # Per-project index
│       └── search.js         # Search functionality
├── tests/
│   ├── conftest.py           # Pytest fixtures
│   ├── test_all.py           # Batch conversion tests
│   ├── test_generate_html.py # HTML generation tests
│   ├── sample_session.json   # Test data (JSON format)
│   └── sample_session.jsonl  # Test data (JSONL format)
├── docs/                     # Documentation
├── pyproject.toml            # Project configuration
├── README.md                 # User documentation
├── CLAUDE.md                 # This file (AI instructions)
└── AGENTS.md                 # Legacy instructions (deprecated)
```

## Development Workflow

### Test-Driven Development (TDD)

**ALWAYS practice TDD**: Write a failing test first, watch it fail, then make it pass.

```bash
# 1. Write a failing test in tests/
# 2. Run tests to see it fail
uv run pytest tests/test_generate_html.py::test_your_new_test -v

# 3. Implement the feature
# 4. Run tests again to see it pass
uv run pytest

# 5. Format code
uv run black .

# 6. Commit with test + implementation together
```

### Commit Guidelines

- **Commit early and often**
- **Bundle related changes**: Test + implementation + docs in one commit
- Run `uv run black .` before every commit
- Write clear commit messages describing the "what" and "why"

## Key Code Locations

### CLI Entry Point

The CLI is defined in `src/claude_code_transcripts/__init__.py`:

- `cli()` - Main Click command group (line ~1379)
- `local_cmd()` - Convert local sessions (default command)
- `json_cmd()` - Convert specific JSON/JSONL file
- `web_cmd()` - Import from Claude API
- `all_cmd()` - Batch convert all sessions

### Core Functions

| Function | Line | Purpose |
|----------|------|---------|
| `generate_html()` | ~1204 | Main HTML generation from file |
| `generate_html_from_session_data()` | ~1680 | Generate from session dict |
| `generate_batch_html()` | ~306 | Batch archive generation |
| `parse_session_file()` | ~451 | Parse JSON/JSONL files |
| `render_message()` | ~855 | Render a single message |
| `render_content_block()` | ~677 | Render content block (text, tool_use, etc.) |

### Rendering Functions

Located in `__init__.py`:

- `render_todo_write()` - Render TodoWrite tool calls
- `render_write_tool()` - Render Write tool calls
- `render_edit_tool()` - Render Edit tool calls
- `render_bash_tool()` - Render Bash commands
- `render_user_message_content()` - User messages
- `render_assistant_message()` - Assistant responses

### Templates

Templates use Jinja2 with macros in `macros.html`:

- `message()` - Message wrapper with header
- `tool_use()` - Tool invocation display
- `tool_result()` - Tool output display
- `commit_card()` - Git commit card
- `todo_list()` - Task list with status icons
- `pagination()` - Page navigation links

## Testing

### Running Tests

```bash
# Run all tests
uv run pytest

# Run specific test file
uv run pytest tests/test_generate_html.py

# Run with verbose output
uv run pytest -v

# Run specific test function
uv run pytest tests/test_generate_html.py::test_render_user_message -v

# Update snapshots (if using syrupy)
uv run pytest --snapshot-update
```

### Test Files

- `tests/sample_session.json` - JSON format test data
- `tests/sample_session.jsonl` - JSONL format test data
- `tests/conftest.py` - Shared fixtures

### Writing Tests

```python
# Example test structure
def test_feature_name():
    """Description of what this tests."""
    # Arrange
    input_data = {...}

    # Act
    result = function_under_test(input_data)

    # Assert
    assert result == expected_value
```

## Common Tasks

### Adding a New Tool Renderer

1. Create test in `tests/test_generate_html.py`:
   ```python
   def test_render_new_tool():
       block = {"type": "tool_use", "name": "NewTool", "input": {...}}
       result = render_content_block(block)
       assert "expected output" in result
   ```

2. Add render function in `__init__.py`:
   ```python
   def render_new_tool(tool_input, tool_id):
       """Render NewTool calls."""
       # Implementation
       return _macros.new_tool(...)
   ```

3. Add to `render_content_block()`:
   ```python
   if tool_name == "NewTool":
       return render_new_tool(tool_input, tool_id)
   ```

4. Add macro in `templates/macros.html` if needed

### Adding a New CLI Option

1. Add Click option to the command:
   ```python
   @click.option("--new-option", help="Description")
   def command(new_option):
       ...
   ```

2. Update relevant functions to use the option

3. Add tests for the new behavior

4. Update README.md documentation

### Modifying Templates

1. Edit template in `src/claude_code_transcripts/templates/`
2. Test changes with sample data
3. Update CSS in `CSS` constant if needed
4. Update JS in `JS` constant if needed

## Code Style

- **Formatter**: Black (run before every commit)
- **Line length**: 88 characters (Black default)
- **Imports**: Standard library, then third-party, then local
- **Docstrings**: Use for public functions with Args/Returns sections
- **Type hints**: Not required but welcome

## Dependencies

### Runtime Dependencies

- `click` - CLI framework
- `click-default-group` - Default command support
- `httpx` - HTTP client for API calls
- `jinja2` - Template rendering
- `markdown` - Markdown to HTML conversion
- `questionary` - Interactive prompts

### Dev Dependencies

- `pytest` - Testing framework
- `pytest-httpx` - HTTP mocking
- `syrupy` - Snapshot testing

## Important Notes

1. **All code is in one file**: `src/claude_code_transcripts/__init__.py` contains all Python code. This is intentional for simplicity.

2. **CSS and JS are embedded**: The `CSS` and `JS` constants contain all styles and scripts. Changes here affect all generated HTML.

3. **JSONL is primary format**: Local Claude Code sessions use JSONL format. The JSON format is for API imports.

4. **Gist support**: The `GIST_PREVIEW_JS` handles URL rewriting for gisthost.github.io.

5. **No database**: This is a file-based tool. No persistent storage beyond generated HTML files.

## Documentation

- `README.md` - User-facing documentation
- `docs/QUICK_START.md` - Quick start with examples
- `docs/USER_GUIDE.md` - Comprehensive user guide
- `docs/DEVELOPER_GUIDE.md` - Developer documentation
- `docs/ARCHITECTURE.md` - System architecture
- `docs/TROUBLESHOOTING.md` - Common issues and solutions

## Getting Help

- GitHub Issues: https://github.com/simonw/claude-code-transcripts/issues
- Author's Blog: https://simonwillison.net
