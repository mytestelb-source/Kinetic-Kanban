# Kinetic Kanban (Portable)

Minimalist, local-first Kanban task management tool designed for fast workflow, project organization, and offline privacy.

## Features & Capabilities

* **Standalone & Portable**: Runs as a single `.exe` binary without requiring Node.js or external runtime installations.
* **Local-First & Private**: Stores all tasks in a local `kanban.json` file on your machine — no cloud sync, no tracking.
* **Three-Column Workflow**: Classic `TO DO`, `IN PROGRESS`, and `DONE` layout with quick task navigation (left/right column shifts).
* **Project Management & Filtering**: Create custom projects, assign cards to specific projects, and filter the entire board with a single click.
* **On-Hold Tasks (Hold Area)**: Move tasks to a dedicated "On Hold" buffer to pause work without cluttering active columns.
* **Card Color Coding**: Assign custom pastel colors and Google Keep-style notes to visually categorize priorities.
* **File Attachments**: Upload and bind images, documents, PDFs, and code snippets directly to cards (stored locally in `/uploads`).
* **Time Planning & Tracking**: Set planned hours and run integrated live stopwatches per card to measure actual spent time.
* **Reports & Analytics**: Generate summary statistics and progress reports for tasks and projects.

## System Requirements & Prerequisites

* **Operating System**: Windows 10 / Windows 11 (64-bit).
* **Software Dependencies**: None. Zero external installations required (no Node.js, Python, or database engines needed).
* **Web Browser**: Any modern web browser (Google Chrome, Microsoft Edge, Mozilla Firefox, Brave, Opera).
* **Hardware Specifications**:
  * **Processor (CPU)**: 1.0 GHz or faster (x64 architecture).
  * **Memory (RAM)**: 100 MB available RAM (lightweight memory footprint).
  * **Disk Space**: ~60 MB free disk space for the executable plus storage for your local attachments (`uploads/`).
* **Network & Ports**:
  * Fully offline-capable (no internet access required).
  * Free local network port `3000` (loopback `127.0.0.1`).

## Quick Start

1. Download the executable `planner.exe`.
2. Run `planner.exe`.
3. The board will automatically launch in your default browser at `http://localhost:3000`.
4. All data will be saved alongside the executable in `kanban.json`.
