<div align="center">

# 🦐 KrillBot
### Universal Answer & Rarity Engine for **Krillion**

A fast, zero-backend trivia companion that uses a local `answers.json` archive to instantly look up **Krillion** prompts, break down answers across all 6 rarity tiers, and scan live gameplay directly from your screen.

[![Live App](https://img.shields.io/badge/Live_App-scrypps.github.io%2Fkrillbot-f43f5e?style=for-the-badge&logo=githubpages&logoColor=white)](https://scrypps.github.io/krillbot)
![Prompts](https://img.shields.io/badge/Prompts-537-38bdf8?style=for-the-badge)
![Answers](https://img.shields.io/badge/Answers-46%2C164-a855f7?style=for-the-badge)
![Days Archived](https://img.shields.io/badge/Days_Archived-77-10b981?style=for-the-badge)

</div>

---

## ✨ Features

- **🔎 Smart Prompt Search & Autocomplete** — IDF-weighted, typo-tolerant search that prioritizes meaningful keywords over filler words (e.g., searching `"pancake type"` surfaces *"Name a pancake or flatbread from any cuisine"* first). Includes live clickable suggestions with keyboard navigation (`↑` `↓` `Enter` `Esc`) and reverse answer lookup.
- **📡 KrillBot Live (Screen Scanner)** — Hands-free, 100% local screen-capture scanner that automatically detects active Krillion prompts on your screen and displays top rarity answers in real time—no external OCR API required.
  - Built with a 4-font 12×14 Normalized Cross-Correlation (NCC) glyph bank (`JetBrains Mono`, `IBM Plex Mono`, `Pixelify Sans`, and a calibrated Krillion pixel bitmap).
  - Full-box multi-line detection with anti-fish color filtering and an optional live scanner debug preview.
- **📅 Prompt Archive Calendar** — Interactive monthly calendar highlighting every archived date, complete with quick-jump date pills and a day inspector to browse prompts individually or load an entire day onto the main board.
- **📖 Live Definitions on Answer Cards** — Automatically lazy-loads concise definitions for answers using the **Free Dictionary API** and **Wikipedia REST Summary API**, with in-memory caching.
- **📦 Saved Rarity Vault & Random Roller** — Bookmark favorite answers across prompts into your Vault, roll random "Mystery Drop" answers, and enjoy optional synthesized rarity sound effects powered by **Tone.js**.
- **⚡ One-Click Copy & Quick View** — Copy any rarity pill or card with a single click, or open the compact Quick View modal to copy an entire prompt's answer pool at once.

---

## 🏆 Rarity Tiers

Every prompt is broken down into all 6 official **Krillion** scoring tiers:

| Tier | Badge | Points | Description |
| :--- | :---: | :---: | :--- |
| **One in a Krillion** | 👑 | **100 pts** | Ultra-rare top-scoring answers |
| **Deep cut** | 🟣 | **85 pts** | Obscure, high-value picks |
| **Rare** | 🔴 | **60 pts** | Uncommon answers |
| **Schooler** | 🔵 | **30 pts** | Mid-tier answers |
| **Too clever** | ⚪ | **15 pts** | Creative or tricky picks |
| **Plankton** | 🟢 | **10 pts** | Most common answers |

---

## 📊 Data Coverage

The local `answers.json` database currently archives Krillion trivia data from **July 16 – September 30**:

| Metric | Total |
| :--- | :---: |
| **Days Archived** | **77** |
| **Total Prompts** | **537** |
| **Total Answers** | **46,164** |

---

## 🖼️ Screenshots

| | |
| :---: | :---: |
| <img src="Images/img1.png" alt="KrillBot Screenshot 1" width="400"> | <img src="Images/img2.png" alt="KrillBot Screenshot 2" width="400"> |
| <img src="Images/img3.png" alt="KrillBot Screenshot 3" width="400"> | <img src="Images/img4.png" alt="KrillBot Screenshot 4" width="400"> |
| <img src="Images/img5.png" alt="KrillBot Screenshot 5" width="400"> | <img src="Images/img6.png" alt="KrillBot Screenshot 6" width="400"> |

---

## 🚀 Running Locally

Because KrillBot fetches `./answers.json` using the browser `fetch` API, serve the project folder with any local static web server:

```bash
# Clone the repository
git clone https://github.com/scrypps/krillbot.git
cd krillbot

# Start a local server (Python 3)
python3 -m http.server 8000
```

Then open **`http://localhost:8000/krillbot.html`** (or `index.html`) in your browser.

---

## 🛠️ Tech Stack

- **Frontend:** Single-file HTML5, Vanilla JavaScript, [Tailwind CSS](https://tailwindcss.com/), [Font Awesome](https://fontawesome.com/)
- **Audio:** [Tone.js](https://tonejs.github.io/) for rarity unlock chimes
- **Vision / OCR:** Custom client-side HTML5 Canvas & `getDisplayMedia` multi-font NCC scanner
- **Definitions:** [Free Dictionary API](https://dictionaryapi.dev/) & [Wikipedia REST API](https://en.wikipedia.org/api/rest_v1/)
