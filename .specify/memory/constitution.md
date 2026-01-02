<!--
Sync Impact Report:
- Version change: [NEW] -> 1.0.0
- List of modified principles:
  - [NEW] I. Modular OOP Architecture
  - [NEW] II. Pure CLI Interaction
  - [NEW] III. JSON State Management
  - [NEW] IV. Spec-Driven Lifecycle
  - [NEW] V. Robust Error Handling
- Added sections: Technology Stack, Development Workflow
- Removed sections: None
- Templates requiring updates: ✅ None (Templates are generic enough)
- Follow-up TODOs: None
-->

# CLI Todo App Constitution

## Core Principles

### I. Modular OOP Architecture
The codebase must be structured using Object-Oriented Programming (OOP) principles. Logic must be encapsulated in classes (e.g., `TodoItem`, `TodoManager`) rather than loose scripts. Modules should be separated by concern (e.g., models vs. interface vs. storage) to ensure maintainability and testability.

### II. Pure CLI Interaction
The application operates exclusively via the command line interface (CLI). Five core features must be supported: `add`, `delete`, `update`, `view`, and `complete`. All user feedback, including errors and success messages, must be communicated via standard output streams (stdout/stderr). No GUI or web interface is permitted.

### III. JSON State Management
Data persistence is strictly file-based using `todo_memory.json`. No external database engines (SQL, NoSQL, etc.) are allowed. The application must load state from this file on startup (if exists) and save state immediately upon modification. The data structure must be valid JSON.

### IV. Spec-Driven Lifecycle
All development must rigorously follow the SpecKit Plus workflow. Changes begin with documentation: `/specify` (Constitution/Spec), `/plan` (Architecture), and `/task` (Work breakdown) must precede `/implement`. Code is the artifact of the spec, not the origin.

### V. Robust Error Handling
The application must never crash due to predictable errors. It must gracefully handle scenarios such as missing `todo_memory.json` (create it), corrupt JSON data (alert user/backup), invalid IDs, or malformed input. Exceptions must be caught and converted into user-friendly error messages.

## Technology Stack

- **Language**: Python 3.10+
- **Standard Library**: Preferred for JSON handling (`json`), file I/O, and argument parsing (`argparse` or standard input handling).
- **External Dependencies**: Permitted only if necessary for CLI UX (e.g., `rich`, `typer`) but core logic must remain dependency-free.
- **Persistence**: Local File System (`todo_memory.json`).

## Development Workflow

1.  **Specify**: Define the feature or change in the spec.
2.  **Plan**: Determine the architectural impact (class changes, data model updates).
3.  **Task**: Break down into atomic, testable steps.
4.  **Implement**: Write code fulfilling the tasks.
5.  **Verify**: Ensure all 5 core features work as expected and persistence holds.

## Governance

This Constitution serves as the primary source of truth for architectural constraints.
- **Amendments**: Must be ratified via a version bump in this file.
- **Code Review**: PRs must be checked against Modular OOP and JSON constraints.
- **Compliance**: Any deviation from JSON persistence or CLI-only interface is a critical violation.

**Version**: 1.0.0 | **Ratified**: 2026-01-01 | **Last Amended**: 2026-01-01