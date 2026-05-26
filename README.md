# ☁️ CloudVault

> Cloud Storage Manager — AI-generated full-stack web application

Secure cloud file management with drag-and-drop upload, folder organization, and real-time storage analytics dashboard.

**Built by [MiMo](https://100t.xiaomimimo.com/)** 🤖

---

## 📸 Screenshots

### Dashboard View
![CloudVault Dashboard](screenshots/project_CloudVault_dashboard.png)

### Full Page
![CloudVault Full Page](screenshots/project_CloudVault_full.png)

---

## ✨ Features

- File upload with drag & drop
- Folder tree navigation
- Storage usage analytics
- File sharing with links
- Recent files timeline
- Search & filter system

---

## 🏗️ Architecture

```
┌─────────────────────────────────────────────────┐
│                  CloudVault Frontend                  │
├─────────────────────────────────────────────────┤
│  ┌──────────┐  ┌──────────┐  ┌──────────────┐  │
│  │ index.html│  │ style.css │  │  script.js   │  │
│  │  (Layout) │  │ (Styling) │  │ (Logic+Data) │  │
│  └──────────┘  └──────────┘  └──────────────┘  │
│        │              │              │           │
│        └──────────────┼──────────────┘           │
│                       │                          │
│              ┌────────▼────────┐                 │
│              │   DOM Rendering  │                 │
│              │   Event Handlers │                 │
│              │   Chart Canvas   │                 │
│              └─────────────────┘                 │
└─────────────────────────────────────────────────┘
```

---

## 🚀 Quick Start

```bash
# Clone
git clone https://github.com/Kania-agent/CloudVault.git
cd CloudVault

# Install & Run
npm install
npm start
```

---

## 🛠️ Tech Stack

- **HTML5** — Semantic markup
- **CSS3** — Flexbox + Grid layout, responsive design
- **JavaScript** (ES6+) — DOM manipulation, Canvas API
- **Canvas API** — Data visualization charts

---

## 📄 License

MIT © Kania-agent

---

*This project was built as part of the [MiMo](https://100t.xiaomimimo.com/) developer grant program.*
