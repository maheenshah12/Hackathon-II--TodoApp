# In-Memory Python Todo Console Application

A simple command-line todo application that manages tasks entirely in memory. Built using spec-driven development (SDD) with Claude Code and Spec-Kit Plus.

## Features

| Feature | Description |
|---------|-------------|
| **Add Task** | Create tasks with title and optional description |
| **View Tasks** | Display all tasks with their status |
| **Update Task** | Modify task title and/or description |
| **Delete Task** | Remove tasks from the list |
| **Mark Complete/Incomplete** | Toggle task completion status |

## Prerequisites

- Python 3.13 or higher
- UV (optional, for dependency management)

## Setup

### Using UV (Recommended)

```bash
# Install UV if not already installed
curl -LsSf https://astral.sh/uv/install.sh | sh

# Create virtual environment
uv venv

# Activate virtual environment
source .venv/bin/activate  # Linux/macOS
# or
.venv\Scripts\activate     # Windows

# Run the application
python -m src.main
```

### Using Standard Python

```bash
# Create virtual environment
python -m venv .venv

# Activate virtual environment
source .venv/bin/activate  # Linux/macOS
# or
.venv\Scripts\activate     # Windows

# Run the application
python -m src.main
```

## Usage

The application presents a menu-driven interface:

```
=== Todo Application ===
1. Add Task
2. View Tasks
3. Update Task
4. Delete Task
5. Mark Complete
6. Mark Incomplete
7. Exit

Enter your choice (1-7):
```

### Adding a Task

1. Select option `1`
2. Enter task title (required, max 100 characters)
3. Enter description (optional, max 500 characters)
4. Task is created with auto-assigned ID and "Incomplete" status

### Viewing Tasks

Select option `2` to see all tasks formatted as:

```
----------------------------------------------------------------------
ID: 1
Title: Buy milk
Description: Get 2%
Status: [ ] Incomplete
----------------------------------------------------------------------
```

### Updating a Task

1. Select option `3`
2. Enter the task ID to update
3. Enter new title (press Enter to keep current)
4. Enter new description (press Enter to keep current)

### Deleting a Task

1. Select option `4`
2. Enter the task ID to delete
3. Task is removed with confirmation message

### Toggling Status

- **Mark Complete**: Select option `5`, enter task ID
- **Mark Incomplete**: Select option `6`, enter task ID

## Project Structure

```
phase_1/
├── .specify/
│   ├── memory/
│   │   └── constitution.md      # Project principles
│   └── templates/
│       └── phr-template.prompt.md
├── specs/
│   └── todo/
│       ├── spec.md              # Feature specifications
│       ├── plan.md              # Architecture plan
│       └── tasks.md             # Implementation tasks
├── history/
│   ├── prompts/                 # Prompt history records
│   └── adr/                     # Architecture decision records
├── src/
│   ├── __init__.py
│   ├── main.py                  # Entry point
│   ├── model/
│   │   ├── __init__.py
│   │   └── task.py              # Task dataclass
│   ├── service/
│   │   ├── __init__.py
│   │   └── task_service.py      # CRUD operations
│   └── cli/
│       ├── __init__.py
│       └── menu.py              # CLI interface
├── tests/
│   ├── __init__.py
│   ├── unit/
│   └── integration/
├── README.md
├── CLAUDE.md
└── pyproject.toml
```

## Development

This project follows Spec-Driven Development (SDD):

1. **Constitution** - Core principles and constraints
2. **Specification** - Feature requirements and acceptance criteria
3. **Plan** - Architecture and implementation approach
4. **Tasks** - Atomic implementation steps
5. **Implementation** - Code execution following tasks
6. **Verification** - Manual testing of all features

## Limitations

- Tasks are stored in memory only (lost when application exits)
- No file or database persistence
- No task priorities, deadlines, or tags
- No authentication
- CLI interface only (no GUI)

## License

MIT
