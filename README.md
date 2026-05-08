# ⚡ HWLAB — Hardware Project Portfolio

A personal hardware project tracker and portfolio. Built for managing cybersecurity, robotics, and embedded systems builds.

## Features

- **Project Dashboard** — overview with progress bars, budget tracking, and status badges
- **Task Management** — phase-based checklists with clickable completion tracking
- **Shopping Lists** — track parts, prices, and what you've bought
- **Notes** — jot down links, ideas, and gotchas per project
- **Import/Export** — sync data between machines via JSON backup files
- **Fully Offline** — runs as a single HTML file, no server needed
- **Persistent** — data saves to your browser's localStorage

## Live Demo

👉 **[https://YOUR_USERNAME.github.io/hwlab-portfolio](https://YOUR_USERNAME.github.io/hwlab-portfolio)**

## Syncing Between Machines

Since data is stored in each browser's localStorage, use the **Export/Import** buttons to transfer your data:

1. Click **↓ Export** on your current machine — saves a `.json` backup
2. Move the file to another machine (USB, email, cloud drive)
3. Click **↑ Import** on the other machine — restores everything

## Setup

No build tools required. Just one `index.html` file.

### Deploy to GitHub Pages

1. Create a new repository on GitHub
2. Upload `index.html` to the repo
3. Go to **Settings → Pages → Source** → select `main` branch
4. Your site will be live at `https://YOUR_USERNAME.github.io/REPO_NAME`

### Run Locally

Just double-click `index.html` — opens in any browser.

## Tech Stack

- Vanilla JavaScript (no frameworks, no dependencies)
- CSS3 with custom properties
- localStorage for persistence
- IBM Plex Mono + IBM Plex Sans typography

## Author

**Josh W.** — Cayman Islands  
Cybersecurity student · Hardware hacker · Builder

---

*Built with ⚡ by Josh W.*
