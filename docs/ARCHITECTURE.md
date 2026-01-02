# Architecture Guide

This document explains the internal architecture of claude-code-transcripts for developers who want to understand, modify, or extend the system.

---

## Table of Contents

1. [System Overview](#system-overview)
2. [Component Architecture](#component-architecture)
3. [Data Flow](#data-flow)
4. [File Formats](#file-formats)
5. [Rendering Pipeline](#rendering-pipeline)
6. [Template System](#template-system)
7. [CLI Architecture](#cli-architecture)
8. [Extension Points](#extension-points)

---

## System Overview

### High-Level Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                        CLI Layer (Click)                         │
│  local_cmd()  │  json_cmd()  │  web_cmd()  │  all_cmd()         │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                      Input Processing                            │
│  parse_session_file()  │  fetch_session()  │  find_sessions()   │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                     Core Processing                              │
│  generate_html()  │  generate_batch_html()                       │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                    Rendering Pipeline                            │
│  render_message()  │  render_content_block()  │  render_*()     │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                    Template System (Jinja2)                      │
│  base.html  │  page.html  │  index.html  │  macros.html         │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                      Output Layer                                │
│  HTML Files  │  Gist Upload  │  Browser Open                     │
└─────────────────────────────────────────────────────────────────┘
```

### Design Principles

1. **Single-file architecture**: All Python code in `__init__.py` for simplicity
2. **Stateless processing**: No database, each invocation is independent
3. **Template-based output**: HTML structure defined in Jinja2 templates (with override support)
4. **Progressive enhancement**: Core functionality works; extras (gist, GitHub links) are optional
5. **Multiple output formats**: HTML (default) and Markdown for different use cases
6. **Parallel processing**: ThreadPoolExecutor for efficient batch conversion
7. **Customizable styling**: CSS overrides and custom templates supported

---

## Component Architecture

### Component Diagram

```
┌─────────────────────────────────────────────────────────────────┐
│                         __init__.py                              │
├─────────────────────────────────────────────────────────────────┤
│                                                                  │
│  ┌──────────────┐    ┌──────────────┐    ┌──────────────┐       │
│  │  CLI Module  │    │ Input Module │    │ Core Module  │       │
│  │              │───▶│              │───▶│              │       │
│  │ - cli()      │    │ - parse_*()  │    │ - generate_* │       │
│  │ - local_cmd  │    │ - fetch_*()  │    │ - analyze_*  │       │
│  │ - json_cmd   │    │ - find_*()   │    │              │       │
│  │ - web_cmd    │    │              │    │              │       │
│  │ - all_cmd    │    │              │    │              │       │
│  └──────────────┘    └──────────────┘    └──────────────┘       │
│          │                                       │               │
│          │           ┌──────────────┐            │               │
│          │           │ Render Module│            │               │
│          │           │              │◀───────────┘               │
│          │           │ - render_*() │                            │
│          │           │ - format_*() │                            │
│          │           │              │                            │
│          │           └──────────────┘                            │
│          │                  │                                    │
│          │           ┌──────────────┐                            │
│          │           │Output Module │                            │
│          └──────────▶│              │                            │
│                      │ - create_gist│                            │
│                      │ - webbrowser │                            │
│                      └──────────────┘                            │
│                                                                  │
└─────────────────────────────────────────────────────────────────┘
                              │
                              ▼
┌─────────────────────────────────────────────────────────────────┐
│                       templates/                                 │
│  ┌────────┐ ┌────────┐ ┌────────┐ ┌────────┐ ┌──────────────┐  │
│  │base    │ │page    │ │index   │ │macros  │ │master/project│  │
│  │.html   │ │.html   │ │.html   │ │.html   │ │_index.html   │  │
│  └────────┘ └────────┘ └────────┘ └────────┘ └──────────────┘  │
└─────────────────────────────────────────────────────────────────┘
```

### Module Responsibilities

| Module | Functions | Responsibility |
|--------|-----------|----------------|
| **CLI** | `cli()`, `*_cmd()` | Parse arguments, orchestrate workflow |
| **Input** | `parse_*()`, `fetch_*()`, `find_*()` | Load and validate input data |
| **Core** | `generate_*()`, `analyze_*()` | Transform data, generate output structure |
| **Render** | `render_*()`, `format_*()` | Convert data structures to HTML |
| **Output** | `create_gist()`, file writing | Write files, upload to services |

---

## Data Flow

### Single Session Conversion

```
User Command                    Internal Processing
    │                                   │
    ▼                                   ▼
┌──────────┐                   ┌──────────────────┐
│ CLI args │───────────────────▶│ parse_session_   │
│          │                    │ file()           │
└──────────┘                    └────────┬─────────┘
                                         │
                                         ▼
                                ┌──────────────────┐
                                │ Raw loglines     │
                                │ [entry, entry...]│
                                └────────┬─────────┘
                                         │
                                         ▼
                                ┌──────────────────┐
                                │ Group into       │
                                │ conversations    │
                                └────────┬─────────┘
                                         │
                                         ▼
                                ┌──────────────────┐
                                │ Paginate         │
                                │ (5 per page)     │
                                └────────┬─────────┘
                                         │
                               ┌─────────┴─────────┐
                               │                   │
                               ▼                   ▼
                    ┌──────────────────┐  ┌──────────────────┐
                    │ Render each page │  │ Render index     │
                    │ page-001.html    │  │ index.html       │
                    │ page-002.html    │  │                  │
                    └──────────────────┘  └──────────────────┘
                               │                   │
                               └─────────┬─────────┘
                                         │
                                         ▼
                                ┌──────────────────┐
                                │ Write files to   │
                                │ output_dir       │
                                └──────────────────┘
```

### Data Transformations

**Stage 1: Raw Entry**
```python
# Input: JSONL line
{"type":"user","timestamp":"2024-01-15T10:00:00Z","message":{"content":"Help me"}}
```

**Stage 2: Parsed Entry**
```python
{
    "type": "user",
    "timestamp": "2024-01-15T10:00:00Z",
    "message": {"content": "Help me"}
}
```

**Stage 3: Conversation**
```python
{
    "user_text": "Help me",
    "timestamp": "2024-01-15T10:00:00Z",
    "messages": [
        ("user", '{"content": "Help me"}', "2024-01-15T10:00:00Z"),
        ("assistant", '{"content": [...]}', "2024-01-15T10:00:01Z"),
    ],
    "is_continuation": False
}
```

**Stage 4: Rendered HTML**
```html
<div class="message user">
    <div class="message-header">
        <span class="role-label">User</span>
        <time data-timestamp="2024-01-15T10:00:00Z">10:00</time>
    </div>
    <div class="message-content">Help me</div>
</div>
```

---

## File Formats

### JSONL Input Format (Local Sessions)

Claude Code stores sessions as JSONL (JSON Lines) files:

```
{"type":"summary","summary":"Session summary text"}
{"type":"user","timestamp":"...","message":{"content":"..."}}
{"type":"assistant","timestamp":"...","message":{"content":[...]}}
{"type":"user","timestamp":"...","message":{"content":[...]}}
...
```

**Entry Types:**
- `summary` - Session summary (optional, used for display in picker)
- `user` - User message
- `assistant` - Assistant response

**User Message Content Formats:**
```python
# String format (simple text)
{"content": "Help me with this code"}

# Array format (with images, tool results, etc.)
{"content": [
    {"type": "text", "text": "Here's my question"},
    {"type": "image", "source": {"type": "base64", "data": "..."}}
]}
```

**Assistant Message Content Blocks:**
```python
{"content": [
    {"type": "text", "text": "I'll help you..."},
    {"type": "thinking", "thinking": "Let me analyze..."},
    {"type": "tool_use", "name": "Write", "id": "...", "input": {...}},
    {"type": "tool_result", "tool_use_id": "...", "content": "..."}
]}
```

### JSON Input Format (Web API)

Web sessions from the API use standard JSON:

```json
{
    "id": "session_abc123",
    "title": "Session Title",
    "created_at": "2024-01-15T10:00:00Z",
    "loglines": [
        {"type": "user", "timestamp": "...", "message": {...}},
        {"type": "assistant", "timestamp": "...", "message": {...}}
    ]
}
```

### Output HTML Structure

```
output_dir/
├── index.html          # Timeline/overview page
├── page-001.html       # Transcript page 1 (prompts 1-5)
├── page-002.html       # Transcript page 2 (prompts 6-10)
└── page-NNN.html       # Additional pages as needed
```

---

## Rendering Pipeline

### Content Block Rendering

The `render_content_block()` function is the central dispatcher:

```python
def render_content_block(block):
    block_type = block.get("type", "")

    if block_type == "image":
        # Render base64 image
        return _macros.image_block(media_type, data)

    elif block_type == "thinking":
        # Render thinking block (yellow box)
        return _macros.thinking(content_html)

    elif block_type == "text":
        # Render markdown text
        return _macros.assistant_text(content_html)

    elif block_type == "tool_use":
        # Dispatch to specific tool renderer
        if tool_name == "TodoWrite":
            return render_todo_write(tool_input, tool_id)
        elif tool_name == "Write":
            return render_write_tool(tool_input, tool_id)
        elif tool_name == "Edit":
            return render_edit_tool(tool_input, tool_id)
        elif tool_name == "Bash":
            return render_bash_tool(tool_input, tool_id)
        else:
            return _macros.tool_use(tool_name, description, input_json, tool_id)

    elif block_type == "tool_result":
        # Check for special content (git commits)
        # Render result box (green or red for errors)
        return _macros.tool_result(content_html, is_error)
```

### Rendering Flow

```
┌──────────────┐     ┌──────────────┐     ┌──────────────┐
│ render_      │     │ render_      │     │ Template     │
│ message()    │────▶│ content_     │────▶│ Macros       │
│              │     │ block()      │     │              │
└──────────────┘     └──────────────┘     └──────────────┘
       │                    │                    │
       │                    │                    │
       ▼                    ▼                    ▼
┌──────────────┐     ┌──────────────┐     ┌──────────────┐
│ Determines   │     │ Dispatches   │     │ Returns      │
│ user/asst    │     │ by block     │     │ HTML         │
│ styling      │     │ type         │     │ strings      │
└──────────────┘     └──────────────┘     └──────────────┘
```

### Special Renderers

| Function | Handles | Special Features |
|----------|---------|------------------|
| `render_todo_write()` | Task lists | Status icons, progress indicators |
| `render_write_tool()` | File creation | Path display, content preview |
| `render_edit_tool()` | File edits | Diff-like old/new display |
| `render_bash_tool()` | Shell commands | Command + description |
| `render_skill()` | Skill invocations | Skill name and arguments |
| `render_web_fetch()` | WebFetch calls | URL link and prompt |
| `render_web_search()` | WebSearch queries | Search query display |
| `render_task()` | Task tool | Subagent type and description |
| `render_read_tool()` | Read tool | File path with filename |
| `render_glob_tool()` | Glob patterns | Pattern and path display |
| `render_grep_tool()` | Grep searches | Pattern and output mode |

---

## Template System

### Template Hierarchy

```
templates/
├── base.html           # Base layout (CSS/JS injection points)
├── page.html           # Transcript page layout
├── index.html          # Session index (timeline)
├── macros.html         # Reusable components
├── master_index.html   # Archive: all projects
├── project_index.html  # Archive: project sessions
└── search.js           # Search functionality
```

### Macro System

Macros are reusable HTML components defined in `macros.html`:

```html
{% macro message(role_class, role_label, msg_id, timestamp, content_html) %}
<div class="message {{ role_class }}" id="{{ msg_id }}">
    <div class="message-header">
        <span class="role-label">{{ role_label }}</span>
        <a href="#{{ msg_id }}" class="timestamp-link">
            <time data-timestamp="{{ timestamp }}">{{ timestamp }}</time>
        </a>
    </div>
    <div class="message-content">
        {{ content_html|safe }}
    </div>
</div>
{% endmacro %}
```

**Usage in Python:**
```python
# Load macros module
_macros_template = _jinja_env.get_template("macros.html")
_macros = _macros_template.module

# Use a macro
html = _macros.message("user", "User", msg_id, timestamp, content)
```

### Available Macros

| Macro | Purpose | Parameters |
|-------|---------|------------|
| `message()` | Message container | role_class, role_label, msg_id, timestamp, content |
| `tool_use()` | Tool invocation | tool_name, description, input_json, tool_id |
| `tool_result()` | Tool output | content_html, is_error |
| `thinking()` | Thinking block | content_html |
| `commit_card()` | Git commit | hash, message, github_repo |
| `todo_list()` | Task list | todos, tool_id |
| `write_tool()` | File write | file_path, content, tool_id |
| `edit_tool()` | File edit | file_path, old, new, replace_all, tool_id |
| `bash_tool()` | Bash command | command, description, tool_id |
| `pagination()` | Page navigation | current_page, total_pages |

### Template Customization

Templates support customization through Jinja2's ChoiceLoader:

```python
# Set custom template directory
def set_custom_template_dir(template_dir):
    """Override default templates with custom ones."""
    custom_loader = FileSystemLoader(template_dir)
    _jinja_env = Environment(
        loader=ChoiceLoader([custom_loader, _default_loader]),
        autoescape=True,
    )
```

Custom templates take precedence; missing templates fall back to defaults.

### CSS Architecture

CSS is embedded in the `CSS` constant using CSS custom properties:

```css
:root {
    /* Light mode color scheme */
    --bg-color: #f5f5f5;
    --card-bg: #ffffff;
    --user-bg: #e3f2fd;
    --user-border: #1976d2;
    --assistant-bg: #f5f5f5;
    --assistant-border: #9e9e9e;
    --thinking-bg: #fff8e1;
    --tool-bg: #f3e5f5;
    --tool-result-bg: #e8f5e9;
    /* ... */
}

/* Dark mode overrides */
[data-theme="dark"] {
    --bg-color: #1a1a1a;
    --card-bg: #2d2d2d;
    --user-bg: #1e3a5f;
    --user-border: #64b5f6;
    /* ... */
}
```

**CSS customization:**
```python
# Append custom CSS
def set_custom_css(css_content):
    """Append custom CSS to default styles."""
    global _custom_css
    _custom_css = css_content

def get_combined_css():
    """Get default CSS combined with any custom CSS."""
    return CSS + "\n/* Custom CSS */\n" + _custom_css if _custom_css else CSS
```

**Component classes:**
- `.message.user` - User messages
- `.message.assistant` - Assistant messages
- `.message.tool-reply` - Tool results
- `.thinking` - Thinking blocks
- `.tool-use` - Tool invocations
- `.todo-list` - Task lists
- `.commit-card` - Git commits

---

## CLI Architecture

### Click Framework Structure

```python
@click.group(cls=DefaultGroup, default="local", default_if_no_args=True)
@click.version_option(...)
def cli():
    """Convert Claude Code session JSON to mobile-friendly HTML pages."""
    pass

@cli.command("local")
@click.option("-o", "--output", ...)
@click.option("--gist", ...)
def local_cmd(output, gist, ...):
    """Select and convert a local Claude Code session."""
    # Implementation
```

### Command Execution Flow

```
                                cli()
                                  │
                   ┌──────────────┼──────────────┐
                   │              │              │
                   ▼              ▼              ▼
             local_cmd()    json_cmd()     web_cmd()
                   │              │              │
                   ▼              ▼              ▼
           ┌─────────────────────────────────────────┐
           │           Common Processing              │
           │  - Determine output directory            │
           │  - Call generate_html()                  │
           │  - Handle --gist option                  │
           │  - Handle --open option                  │
           └─────────────────────────────────────────┘
```

### Option Handling Pattern

```python
def local_cmd(output, output_auto, repo, gist, include_json, open_browser, limit):
    # 1. Determine output directory
    auto_open = output is None and not gist and not output_auto
    if output_auto:
        output = Path(output) / session_file.stem if output else session_file.stem
    elif output is None:
        output = Path(tempfile.gettempdir()) / f"claude-session-{session_file.stem}"

    # 2. Generate HTML
    generate_html(session_file, output, github_repo=repo)

    # 3. Include source file if requested
    if include_json:
        shutil.copy(session_file, output / session_file.name)

    # 4. Upload to gist if requested
    if gist:
        inject_gist_preview_js(output)
        gist_id, gist_url = create_gist(output)

    # 5. Open browser if appropriate
    if open_browser or auto_open:
        webbrowser.open((output / "index.html").as_uri())
```

---

## Extension Points

### Adding a New Tool Renderer

1. **Create the render function:**
```python
def render_my_tool(tool_input, tool_id):
    """Render MyTool calls."""
    param = tool_input.get("param", "")
    return _macros.my_tool(param, tool_id)
```

2. **Add dispatch in `render_content_block()`:**
```python
elif block_type == "tool_use":
    tool_name = block.get("name", "")
    if tool_name == "MyTool":
        return render_my_tool(tool_input, tool_id)
```

3. **Create the macro in `macros.html`:**
```html
{% macro my_tool(param, tool_id) %}
<div class="tool-use my-tool" id="{{ tool_id }}">
    <div class="tool-header">MyTool</div>
    <pre>{{ param }}</pre>
</div>
{% endmacro %}
```

4. **Add CSS in the `CSS` constant:**
```css
.my-tool {
    background: #custom-color;
    border: 1px solid #border-color;
}
```

### Adding a New CLI Command

```python
@cli.command("mycommand")
@click.option("--myoption", help="Description")
def mycommand_cmd(myoption):
    """Description of what this command does."""
    # Your implementation
```

### Adding a New Output Format

Two formats are supported: HTML (default) and Markdown. To add another:

1. Create a new generator function:
```python
def generate_my_format(json_path, output_file):
    """Generate MyFormat from session file."""
    data = parse_session_file(json_path)
    # Convert to format
```

2. Add a message renderer:
```python
def render_message_to_my_format(log_type, message_json, timestamp):
    """Render a single message to MyFormat."""
    # Return formatted string
```

3. Add to CLI format option:
```python
@click.option("--format", type=click.Choice(["html", "markdown", "myformat"]))
def json_cmd(format_type, ...):
    if format_type == "myformat":
        generate_my_format(...)
```

### Parallel Processing

Batch conversion uses ThreadPoolExecutor for parallel processing:

```python
def generate_batch_html(source_folder, output_dir, max_workers=4):
    """Convert multiple sessions in parallel."""
    with ThreadPoolExecutor(max_workers=max_workers) as executor:
        futures = {
            executor.submit(convert_session, session): session
            for session in sessions
        }
        for future in as_completed(futures):
            # Handle results with thread-safe progress tracking
```

### Session Filtering

The `all` command supports filtering sessions:

```python
# Filter by date
if since:
    sessions = [s for s in sessions if s['timestamp'] >= since]
if until:
    sessions = [s for s in sessions if s['timestamp'] <= until]

# Filter by project name
if project_filter:
    projects = [p for p in projects if project_filter.lower() in p['name'].lower()]

# Filter by file size
if min_size:
    sessions = [s for s in sessions if s['size_kb'] >= min_size]
```

---

## Performance Considerations

### Memory Usage

- Sessions are loaded entirely into memory
- Large sessions (>100MB) may cause issues
- Consider streaming for very large files

### Disk I/O

- All pages are generated before any are written
- Consider progressive writing for large archives

### Parallel Processing

- Batch conversion uses ThreadPoolExecutor (default: 4 workers)
- Thread-safe progress tracking prevents race conditions
- Configurable via `max_workers` parameter
- Each session is processed independently

### Network

- API calls use httpx with 30-60 second timeouts
- Gist creation uploads all files in one call
- Highlight.js loaded from CDN (requires internet for syntax highlighting)

---

## Security Considerations

### Input Validation

- JSON parsing uses standard library (safe)
- File paths are sanitized through Path objects
- User content is HTML-escaped before rendering

### API Credentials

- On macOS, credentials come from keychain
- On other platforms, passed via command line
- Never stored in files by this tool

### Output Safety

- All user content is escaped with `html.escape()`
- Jinja2 autoescape is enabled
- JavaScript in output is minimal and static
