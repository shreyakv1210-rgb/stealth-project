# stealth-project
# SYS.TASK // TERMINAL

A lightweight, command-line inspired task manager and daily planner built with vanilla HTML, CSS, and JavaScript. Designed with a retro CRT terminal aesthetic, real-time ASCII progress tracking, and persistent browser storage.

## Features

- **Command-Line Interface:** Minimalist terminal prompt (`root@planner:~$`) with instant keyboard entry.
- **Live ASCII Telemetry:** Dynamic progress bar (`[████░░░░░░]`) and real-time system clock in the header.
- **Persistent Local Memory:** Automatically saves and syncs tasks to the browser's `localStorage` with zero backend setup.
- **CRT Visual Styling:** Subtle scanline overlay and phosphor-green glow effects built purely with CSS.
- **Zero Dependencies:** Packaged entirely inside a single `index.html` file for instant deployment.

## Usage

| Action | Control |
| :--- | :--- |
| **Add Directive** | Type task in the prompt and press `Enter` |
| **Toggle Complete** | Click any task row to mark `[OK]` |
| **Purge Entry** | Click the `RM` button next to a task |

## Deployment

Hosted directly via **GitHub Pages**:

1. Open **Settings** → **Pages** in this repository.
2. Under **Build and deployment**, set the source branch to `main` and folder to `/ (root)`.
3. Click **Save** to publish the live web app.
