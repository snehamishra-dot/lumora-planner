# Lumora — Personal Planner

A responsive, dark glassmorphism personal planner built with HTML, CSS and vanilla JavaScript. Designed for desktop and mobile, with local-first storage and no build step.

## Features
- Dashboard with daily progress, tasks, crystal collection and goals
- Tasks with categories, due dates, priorities, editing and completion
- Commitment check-ins when switching or postponing an active task
- Focus timer with presets, pause/resume, completion chime and browser notification support
- Goals with progress cards and a visual crystal shelf
- Two-week timetable view
- Learning path and intentional learning boundaries
- Wishlist vault
- Reward room with rotating general-interest facts and achievement milestones
- Settings, JSON export/import and local data reset
- Responsive mobile navigation

## Run locally
Open `index.html` in a modern browser. For best results, use a local server (for example VS Code Live Server) because browser notification permissions and some browser APIs behave better on localhost.

## Publish on GitHub Pages
1. Create a new GitHub repository, for example `lumora-planner`.
2. Upload `index.html`, `styles.css`, `app.js`, and `README.md` to the repository root.
3. In the repository, open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**, select `main` and `/ (root)`, then save.
5. Wait for GitHub Pages to publish the site.

## Data and limitations
- Planner data is stored in the current browser's LocalStorage. It does not automatically sync between devices or browsers.
- Use Settings → Export my planner data to make a backup, then Import backup on another device.
- Browser notifications require permission. Timers and alarms work while the page is open; this static site cannot guarantee alarms after the browser or device has closed/suspended it.
- The reward room includes curated general-interest facts. Live BTS/news updates are not fabricated or automatically fetched in this starter version; a real live feed would need a trusted API or source integration.
- The accountability check-in encourages thoughtful rescheduling but is never an emergency lock. You can disable it in Settings.

## Tech
HTML5 · CSS3 · Vanilla JavaScript · LocalStorage · Web Notifications API · Web Audio API

The site also includes a small web app manifest and service worker, so supported mobile browsers can offer an **Add to Home Screen / Install** option and cache the app shell for offline opening. Browser/device support varies.
