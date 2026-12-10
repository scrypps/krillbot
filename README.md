<div align="center">

<br />

# 🦐 KrillBot
### Minimal Rarity Engine & Live Screen Scanner for **Krillion**

A fast, zero-backend trivia companion powered 100% by a local `answers.json` archive—featuring smart keyword search, all 6 rarity tiers, an interactive date calendar, and hands-free live screen scanning.

<br />

[![Live App](https://img.shields.io/badge/Launch_KrillBot-scrypps.github.io%2Fkrillbot-f43f5e?style=flat&logo=githubpages&logoColor=white)](https://scrypps.github.io/krillbot)
[![Days](https://img.shields.io/badge/77_Days_Archived-0f172a?style=flat&labelColor=0f172a&color=38bdf8)](https://scrypps.github.io/krillbot)
[![Prompts](https://img.shields.io/badge/537_Prompts-0f172a?style=flat&labelColor=0f172a&color=a855f7)](https://scrypps.github.io/krillbot)
[![Answers](https://img.shields.io/badge/46%2C164_Answers-0f172a?style=flat&labelColor=0f172a&color=10b981)](https://scrypps.github.io/krillbot)

<br />

</div>

---

## ✨ Highlights

| Feature | What it does |
| :--- | :--- |
| **🔎 Smart Search** | IDF-weighted, typo-tolerant search with live clickable suggestions (`↑` `↓` `Enter` `Esc`) that prioritizes real keywords over filler words. |
| **📡 KrillBot Live** | 100% local screen scanner that reads full multi-line Krillion prompt boxes in real time using a 4-font `12×14` NCC glyph bank—no external OCR API. |
| **📅 Archive Calendar** | Interactive monthly calendar with quick-jump date pills to inspect any day's prompts or load an entire day onto the main board. |
| **📖 Live Definitions** | Lazy-loads concise definitions on answer cards via the Free Dictionary API and Wikipedia REST API with in-memory caching. |
| **📦 Vault & Audio** | Bookmark favorite answers, roll random picks, one-click copy any pill, and toggle Tone.js rarity chimes. |

---

## 🏆 Rarity Tiers

<div align="center">

![One in a Krillion](https://img.shields.io/badge/👑_One_in_a_Krillion-100_pts-f59e0b?style=flat&labelColor=0f172a)
![Deep cut](https://img.shields.io/badge/🟣_Deep_cut-85_pts-a855f7?style=flat&labelColor=0f172a)
![Rare](https://img.shields.io/badge/🔴_Rare-60_pts-f43f5e?style=flat&labelColor=0f172a)
![Schooler](https://img.shields.io/badge/🔵_Schooler-30_pts-3b82f6?style=flat&labelColor=0f172a)
![Too clever](https://img.shields.io/badge/⚪_Too_clever-15_pts-64748b?style=flat&labelColor=0f172a)
![Plankton](https://img.shields.io/badge/🟢_Plankton-10_pts-10b981?style=flat&labelColor=0f172a)

</div>

---

## 📊 Archive Coverage

> Local `answers.json` dataset covering **July 16 – September 30**

<div align="center">

| Days Archived | Total Prompts | Total Answers |
| :---: | :---: | :---: |
| **77** | **537** | **46,164** |

</div>

---

## 🖼️ Preview

<div align="center">

| | |
| :---: | :---: |
| <img src="Images/img1.png" alt="KrillBot Screenshot 1" width="380"> | <img src="Images/img2.png" alt="KrillBot Screenshot 2" width="380"> |
| <img src="Images/img3.png" alt="KrillBot Screenshot 3" width="380"> | <img src="Images/img4.png" alt="KrillBot Screenshot 4" width="380"> |
| <img src="Images/img5.png" alt="KrillBot Screenshot 5" width="380"> | <img src="Images/img6.png" alt="KrillBot Screenshot 6" width="380"> |

</div>

---

<details>
<summary><strong>🚀 Running Locally & Tech Stack</strong></summary>

<br />

Because KrillBot fetches `./answers.json` in the browser, run it from a local static server:

```bash
git clone https://github.com/scrypps/krillbot.git
cd krillbot
python3 -m http.server 8000
```

Open **`http://localhost:8000/krillbot.html`** (or `index.html`).

**Built with:**
- Single-file HTML5, Vanilla JS, Tailwind CSS, Font Awesome
- Tone.js for synthesized rarity audio
- HTML5 Canvas & `getDisplayMedia` for local 4-font NCC screen scanning
- Free Dictionary API & Wikipedia REST API for card definitions

</details>
