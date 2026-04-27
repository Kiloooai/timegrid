# TimeGrid

**Visual time blocking for focused productivity.** Plan your day in chunks, track focus, and get more done.

> Simple, satisfying, and actually used.

![TimeGrid Preview](https://raw.githubusercontent.com/Kiloooai/timegrid/main/assets/preview.png)

## ✨ Features

- **Visual Time Blocking** — Drag-and-drop tasks onto a daily grid. See your day at a glance.
- **Focus Mode** — One-click focus timer with ambient sounds and deep work tracking.
- **Weekly Insights** — Learn where your time goes. Trends, bottlenecks, wins.
- **Gentle Reminders** — Smart, non-disruptive nudges to keep you on track.
- **Calendar Sync** — Connect Google Calendar or Outlook. Meetings block automatically.
- **Team Plans** — Coordinate focus blocks, see availability, respect deep work hours together.

## 📸 Demo

The live demo is deployed at: https://kiloooai.github.io/timegrid/

It's a single-page marketing site with:

- Animated gradient blobs background
- Feature cards with hover effects
- Interactive time-grid mockup
- Simple 3-tier pricing table
- Smooth scrolling navigation

## 🚀 Getting Started (as a user)

TimeGrid is a SaaS product. To use the actual app (not the landing page):

1. Visit [timegrid.app](https://timegrid.app) (launching soon)
2. Sign up for a free account
3. Connect your calendar and start blocking time

## 🛠 Running the Landing Page Locally

The landing page is a static HTML file with embedded CSS and JS — no build step required.

```bash
# Clone the repo
git clone https://github.com/Kiloooai/timegrid.git
cd timegrid

# Open in browser
open index.html        # macOS
xdg-open index.html    # Linux
start index.html       # Windows
```

Or serve it locally:

```bash
python3 -m http.server 8000
# Visit http://localhost:8000
```

## 📁 Structure

```
timegrid/
├── index.html          # Single-file app (HTML + CSS + JS)
└── README.md           # This file
```

Everything is in one file. Zero dependencies. Just open and go.

## 🎨 Design Notes

- **Colors:** Deep dark theme (#0a0a0f base) with violet accent (#6c7fff) and pink secondary (#ff6b9d)
- **Typography:** System font stack for maximum performance
- **Animations:** CSS-based floating blobs, hover lifts, smooth scroll
- **Responsive:** Mobile-first, works on all screen sizes

## 📄 License

MIT — Free for personal and commercial use.

## 🙋 Contact

Built by [Kiloooai](https://github.com/Kiloooai). For questions or feedback, open an issue or reach out on Twitter.

---

*Time blocking made beautiful.*
