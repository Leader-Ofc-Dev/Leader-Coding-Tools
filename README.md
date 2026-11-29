<div align="center">

<!-- 👇 Click the preview image to open Google Sri Lanka. Put your image path in src. -->
<a href="https://www.google.lk" target="_blank" rel="noopener noreferrer">
  <img src="Media source/file_0000000020608208808ffa15b716ecf7.png" alt="LEADER TOOLS preview" width="100%" />
</a>

<br />

# LEADER TOOLS

### Neo-Brutalist Coding Platform

**Write, run and export code in 40 languages, straight from your browser.**

<br />

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![Status](https://img.shields.io/badge/Status-Active-A3FF00?style=for-the-badge&labelColor=000000)
![License](https://img.shields.io/badge/License-MIT-FFE600?style=for-the-badge&labelColor=000000)

[Live Demo](https://YOUR-USERNAME.github.io/leader-tools/) · [Report a Bug](https://github.com/YOUR-USERNAME/leader-tools/issues) · [Request a Feature](https://github.com/YOUR-USERNAME/leader-tools/issues)

</div>

---

## Table of Contents

- [About the Project](#about-the-project)
- [Features](#features)
- [Supported Languages](#supported-languages)
- [Tech Stack](#tech-stack)
- [Getting Started](#getting-started)
- [Project Structure](#project-structure)
- [Customization](#customization)
- [Browser Support](#browser-support)
- [Privacy](#privacy)
- [Developer](#developer)
- [License](#license)

---

## About the Project

**LEADER TOOLS** is a zero-clutter, Neo-Brutalist developer platform built for instant coding. Pick a language, open its tool, write code and see the result, with no installation, no sign-up and no backend.

The interface uses a high-contrast Neo-Brutalist design: thick borders, hard shadows, sharp typography and tactile hover feedback. It is optimized for desktop and works on phones and tablets too.

---

## Features

| | Feature | Description |
|---|---|---|
| ⚡ | **Fast loading** | Syntax-highlighting libraries load only when an editor opens, and external styles never block the first paint. |
| 🎞️ | **Chasing-boxes loader** | A clean, text-free loading animation that hides as soon as fonts and icons are ready. |
| 👋 | **Live greeting chip** | Shows a time-aware greeting (Good Morning / Afternoon / Evening / Night), then the live clock with seconds, the day and the local temperature. It loops with smooth fade-up transitions. |
| 🔎 | **Search and filters** | Instantly search across languages and filter by category: Website, Games, Mobile Apps, AI & Data, System & Backend, Web3 & Blockchain. |
| 🖥️ | **Desktop-first layout** | Responsive grid that switches to two columns on wide screens. |
| 🌗 | **Light / Dark themes** | Theme and accent colour options in Settings, remembered between visits. |
| 🪟 | **Smooth modals** | About, Privacy, FAQ, Developer and Settings dialogs fade and pop in, and the page behind them is scroll-locked. |
| ♿ | **Accessible** | Keyboard navigation, visible focus outlines and `prefers-reduced-motion` support. |
| 🔒 | **Private by design** | Your code stays in your browser. |

---

## Supported Languages

LEADER TOOLS lists **40 languages**:

`HTML` `CSS` `JavaScript` `Python` `SQL` `Java` `C` `C++` `PHP` `TypeScript` `JSON` `Go` `Rust` `Kotlin` `Ruby` `Bash` `C#` `Swift` `Dart` `R` `Lua` `Perl` `Scala` `Haskell` `Elixir` `Julia` `MATLAB / Octave` `Assembly` `Objective-C` `Solidity` `GraphQL` `YAML` `XML` `Markdown` `PowerShell` `Groovy` `Fortran` `COBOL` `Zig` `Nim`

**Tool availability**

| Status | Languages |
|---|---|
| ✅ Live tools | HTML (live preview), Python (Pyodide) |
| 🚧 In development | All other languages (shown with a "coming soon" notice) |

---

## Tech Stack

- **HTML5**, semantic markup
- **CSS3** with custom properties, Grid, Flexbox and the Web Animations API
- **Vanilla JavaScript (ES2024)**, no framework and no build step
- **[Prism.js](https://prismjs.com/)** for syntax highlighting (lazy-loaded)
- **[Pyodide](https://pyodide.org/)** for in-browser Python
- **[sql.js](https://sql.js.org/)** for in-browser SQL
- **[Devicon](https://devicon.dev/)** and **[Font Awesome](https://fontawesome.com/)** for icons
- **[Open-Meteo](https://open-meteo.com/)** for the temperature in the live chip

---

## Getting Started

No build tools are required.

### Run locally

```bash
# 1. Clone the repository
git clone https://github.com/Leader-Ofc-Dev/leader-tools.git

# 2. Open the project folder
cd leader-tools

# 3. Open index.html in your browser
```

For the best experience, serve it with any static server:

```bash
# Python
python -m http.server 5500

# or Node.js
npx serve .
```

Then visit `http://localhost:5500`.

### Deploy with GitHub Pages

1. Make sure the main file is named **`index.html`**.
2. Go to **Settings → Pages** in your repository.
3. Under **Source**, choose the `main` branch and the `/ (root)` folder.
4. Save. Your site will be live at `https://Leader-Ofc-Dev.github.io/leader-tools/`.

---

## Project Structure

```text
leader-tools/
├── index.html         # Main platform (UI, language list, logic)
├── HtmlTool.html      # HTML live-preview tool
├── PythonTool.html    # Python (Pyodide) tool
├── Media Source/
│   └── preview.png    # README preview image
    └── Screen shots.jpg
    └── Screen shots.jpg
└── README.md
```

---

## Customization

| What | Where |
|---|---|
| Name shown after the greeting | `Leader-Ofc-Dev` constant in the script |
| Greeting / live-info switch interval | `PILL_PHASE_MS` (default `8000` ms) |
| Developer GitHub link | `https://github.com/Leader-Ofc-Dev/` constant in the script |
| Language list, descriptions and tool files | `LANGUAGES` array in the script |

---

## Browser Support

Works in the latest versions of Chrome, Edge, Firefox and Safari.

---

## Privacy

Everything runs client-side. Your code is never uploaded to a server.

The only external request the page makes for its own features is the live weather chip, which asks Open-Meteo for the temperature using an approximate location. No code or personal data is sent.

---

## Developer

<div align="center">

| | |
|---|---|
| **Name** | [**VITHUKSHAN**](https://github.com/YOUR-USERNAME) |
| **Skills** | Fullstack Developer |
| **Project Source** | [GitHub](https://github.com/YOUR-USERNAME/leader-tools) |

</div>

If you like this project, please consider giving it a ⭐ on GitHub.

---

## License

Distributed under the MIT License. See `LICENSE` for more information.

<div align="center">

**OFFICIAL LEADER DEVS SITE [Vithukshan](https://github.com/YOUR-USERNAME)**

</div>
