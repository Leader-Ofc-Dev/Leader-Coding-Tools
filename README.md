<div align="center">

<a href="https://www.google.lk" target="_blank" rel="noopener noreferrer">
  <img src="Media%20source/file_0000000020608208808ffa15b716ecf7.png" alt="LEADER TOOLS preview" width="100%" />
</a>

<br />
<br />

<a href="Download/ToolApp.apk">
  <img src="https://img.shields.io/badge/Download-Android%20APK-3DDC84?style=for-the-badge&logo=android&logoColor=white" alt="Download Android APK" />
</a>

<br />
<br />

# LEADER TOOLS

**Neo-Brutalist coding platform. Write, run and export code in 40 languages from the browser.**

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black)
![Vercel](https://img.shields.io/badge/Deployed_on-Vercel-000000?style=flat-square&logo=vercel&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-FFE600?style=flat-square&labelColor=000000)

[Report a Bug](https://github.com/Leader-Ofc-Dev/Leader-Coding-Tools/issues) | [Request a Feature](https://github.com/Leader-Ofc-Dev/Leader-Coding-Tools/issues)

</div>

---

## Overview

LEADER TOOLS is a browser-based developer platform. Choose a language, open its tool, write code and see the result. No installation, no account and no backend are required.

---

## Features

- 40 languages with search and category filters
- Live HTML preview and in-browser Python (Pyodide)
- Light and dark themes with selectable accent colours
- Greeting and live clock with day and local temperature
- Responsive layout, two-column grid on desktop
- Android app available as an APK download
- Client-side only: your code stays in your browser

---

## Supported Languages

HTML, CSS, JavaScript, Python, SQL, Java, C, C++, PHP, TypeScript, JSON, Go, Rust, Kotlin, Ruby, Bash, C#, Swift, Dart, R, Lua, Perl, Scala, Haskell, Elixir, Julia, MATLAB / Octave, Assembly, Objective-C, Solidity, GraphQL, YAML, XML, Markdown, PowerShell, Groovy, Fortran, COBOL, Zig, Nim

| Status | Tools |
|---|---|
| Available | HTML, Python |
| In development | All other languages |

---

## Screenshots

<div align="center">

| | | |
|:---:|:---:|:---:|
| <img src="Src/Ss1.jpg" alt="Screenshot 1" width="100%" /> | <img src="Src/ss2.jpg" alt="Screenshot 2" width="100%" /> | <img src="Src/ss3.jpg" alt="Screenshot 3" width="100%" /> |

</div>

---

## Project Structure

```text
Leader-Coding-Tools/
├── index.html            # Homepage
├── vercel.json           # Vercel configuration
├── Page/                 # One page per tool, named after the language
│   ├── HTML.html         # HTML tool
│   ├── PYTHON.html       # Python tool
│   └── ...
├── Src/                  # Images
│   ├── previewimg.jpg
│   ├── logo.png
│   ├── Ss1.jpg
│   ├── ss2.jpg
│   └── ss3.jpg
├── Download/
│   └── ToolApp.apk       # Android app
├── Media source/
│   └── file_0000000020608208808ffa15b716ecf7.png
└── README.md
```

---

## Getting Started

```bash
git clone https://github.com/Leader-Ofc-Dev/Leader-Coding-Tools.git
cd Leader-Coding-Tools
python -m http.server 5500
```

Open `http://localhost:5500` in your browser.

---

## Deployment

The project is deployed on Vercel as a static site.

1. Import the repository in Vercel.
2. Set **Framework Preset** to `Other`. Leave the build command and output directory empty.
3. Deploy.

---

## Tech Stack

HTML5, CSS3, vanilla JavaScript (ES2024), Prism.js, Pyodide, sql.js, Devicon, Font Awesome, Open-Meteo.

---

## Privacy

Code is processed in the browser and is never uploaded. The only external request made by the site's own features is the weather lookup for the live clock, which sends an approximate location to Open-Meteo.

---

## Developer

| | |
|---|---|
| **Name** | [Vithukshan](https://github.com/Leader-Ofc-Dev) |
| **Role** | Fullstack Developer |
| **Source** | [GitHub](https://github.com/Leader-Ofc-Dev/Leader-Coding-Tools) |

---

## License

Distributed under the MIT License.
