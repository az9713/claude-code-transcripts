# Claude Code Transcripts - Development Guide

This file provides instructions for AI assistants (like Claude) working on this codebase.

## Project Overview

**claude-code-transcripts** is a Python CLI tool that converts Claude Code session files (JSON/JSONL) into clean, mobile-friendly HTML transcripts with pagination.

- **Author**: Simon Willison
- **License**: Apache-2.0
- **Repository**: https://github.com/simonw/claude-code-transcripts

## Features Summary

### Original Features (by Simon Willison)
- HTML transcript generation with pagination
- Tool renderers: Write, Edit, Bash, TodoWrite
- GitHub commit integration
- Gist publishing
- Batch conversion (`all` command)
- Session picker (local and web)
- Search functionality in archives

### Enhanced Features (Added)
- **Dark mode** - Toggle in header, localStorage persistence, system preference detection
- **Syntax highlighting** - Highlight.js via CDN
- **Image lazy loading** - `loading="lazy"` on img tags
- **7 new tool renderers** - Skill, WebFetch, WebSearch, Task, Read, Glob, Grep
- **Markdown export** - `--format markdown` option
- **Session filtering** - `--since`, `--until`, `--project`, `--min-size` for `all` command
- **Custom CSS** - `--css-file` option
- **Custom templates** - `--template-dir` option with ChoiceLoader
- **Parallel batch processing** - ThreadPoolExecutor with 4 workers
- **Type hints** - Added to core functions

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

| Function | Purpose |
|----------|---------|
| `generate_html()` | Main HTML generation from file |
| `generate_markdown()` | Generate Markdown from file |
| `generate_html_from_session_data()` | Generate from session dict |
| `generate_batch_html()` | Batch archive generation (parallel with ThreadPoolExecutor) |
| `parse_session_file()` | Parse JSON/JSONL files |
| `render_message()` | Render a single message to HTML |
| `render_message_to_markdown()` | Render a single message to Markdown |
| `render_content_block()` | Render content block (text, tool_use, etc.) |
| `set_custom_template_dir()` | Set custom Jinja2 template directory |
| `set_custom_css()` | Set custom CSS to append to defaults |
| `get_combined_css()` | Get default + custom CSS combined |

### Rendering Functions

Located in `__init__.py`:

- `render_todo_write()` - Render TodoWrite tool calls
- `render_write_tool()` - Render Write tool calls
- `render_edit_tool()` - Render Edit tool calls
- `render_bash_tool()` - Render Bash commands
- `render_skill()` - Render Skill tool calls
- `render_web_fetch()` - Render WebFetch tool calls
- `render_web_search()` - Render WebSearch tool calls
- `render_task()` - Render Task tool calls
- `render_read_tool()` - Render Read tool calls
- `render_glob_tool()` - Render Glob tool calls
- `render_grep_tool()` - Render Grep tool calls
- `render_user_message_content()` - User messages
- `render_assistant_message()` - Assistant responses

### Templates

Templates use Jinja2 with macros in `macros.html`:

- `message()` - Message wrapper with header
- `tool_use()` - Generic tool invocation display
- `tool_result()` - Tool output display
- `commit_card()` - Git commit card
- `todo_list()` - Task list with status icons
- `pagination()` - Page navigation links
- `write_tool()` - Write tool display
- `edit_tool()` - Edit tool with diff view
- `bash_tool()` - Bash command display
- `skill_tool()` - Skill invocation display
- `web_fetch_tool()` - WebFetch display with URL link
- `web_search_tool()` - WebSearch query display
- `task_tool()` - Task tool display
- `read_tool()` - Read tool with file path
- `glob_tool()` - Glob pattern display
- `grep_tool()` - Grep search display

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
- **Type hints**: Added to core functions (generate_*, parse_*, render_*)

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

2. **CSS and JS are embedded**: The `CSS` and `JS` constants contain all styles and scripts. Changes here affect all generated HTML. Includes dark mode CSS variables.

3. **JSONL is primary format**: Local Claude Code sessions use JSONL format. The JSON format is for API imports.

4. **Gist support**: The `GIST_PREVIEW_JS` handles URL rewriting for gisthost.github.io.

5. **No database**: This is a file-based tool. No persistent storage beyond generated HTML files.

6. **Multiple output formats**: Supports HTML (default) and Markdown via `--format` option.

7. **Parallel batch processing**: `generate_batch_html()` uses ThreadPoolExecutor (default 4 workers) for faster conversion.

8. **Customization support**: Custom CSS via `--css-file` and custom templates via `--template-dir` using Jinja2's ChoiceLoader.

9. **Syntax highlighting**: Uses Highlight.js loaded from CDN. Initializes automatically on page load.

10. **Session filtering**: The `all` command supports `--since`, `--until`, `--project`, and `--min-size` filters.

## Documentation

- `README.md` - User-facing documentation
- `docs/QUICK_START.md` - Quick start with examples
- `docs/USER_GUIDE.md` - Comprehensive user guide
- `docs/DEVELOPER_GUIDE.md` - Developer documentation
- `docs/ARCHITECTURE.md` - System architecture
- `docs/TROUBLESHOOTING.md` - Common issues and solutions

## Acknowledgements

This project is inspired by and built upon Simon Willison's work:
- **Blog post**: [A new way to extract detailed transcripts from Claude Code](https://simonwillison.net/2025/Dec/25/claude-code-transcripts/)
- **Original repository**: [simonw/claude-code-transcripts](https://github.com/simonw/claude-code-transcripts)

The enhanced features (dark mode, syntax highlighting, new tool renderers, markdown export, session filtering, custom CSS/templates, parallel processing, and type hints) along with their documentation were generated by **Claude Code** using **Claude Opus 4.5**.

## Getting Help

- GitHub Issues: https://github.com/simonw/claude-code-transcripts/issues
- Author's Blog: https://simonwillison.net
