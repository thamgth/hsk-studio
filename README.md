# HSK Studio — Editorial Mandarin Chinese Learning Suite

![HSK 1](https://img.shields.io/badge/HSK_1-300_Words_·_20_Lessons-C93B2B?style=flat-square)
![HSK 2](https://img.shields.io/badge/HSK_2-500_New_Words_·_25_Lessons-1D4ED8?style=flat-square)
![Total](https://img.shields.io/badge/Total_Vocabulary-800_Unique_Words-0F766E?style=flat-square)
![Stack](https://img.shields.io/badge/Stack-Vanilla_HTML_·_CSS_·_JS-0F172A?style=flat-square)
![License](https://img.shields.io/badge/License-MIT-526074?style=flat-square)

**HSK Studio** is a pair of standalone, zero-backend Mandarin Chinese learning web applications designed with distinct editorial art directions, Hanzi-first pedagogy, native Mandarin audio synthesis, and independent local progress tracking.

- **800 unique vocabulary words** (300 HSK 1 + 500 brand-new HSK 2 with **zero overlap**)
- **45 progressive thematic lessons** and **180 complete example sentences**
- **Single-file architecture** — open either HTML file directly in any modern browser or host via GitHub Pages with no build step required
- **Bilingual translations** — every word and example sentence includes both **English** and **French** translations (UI labels are primarily in French)

> **Launch Hub:** Open [`index.html`](./index.html) to switch between both applications from a unified portal page.

![HSK Studio Launch Hub](./assets/screenshots/portal-home.png)

---

## Applications Overview

| Feature | HSK 1 Studio | HSK 2 Studio |
| :--- | :--- | :--- |
| **File** | [`HSK_1_Studio_-_Apprendre_le_Chinois.html`](./HSK_1_Studio_-_Apprendre_le_Chinois.html) | [`HSK_2_Studio_-_Apprendre_le_Chinois.html`](./HSK_2_Studio_-_Apprendre_le_Chinois.html) |
| **Art Direction** | *Washi & Vermilion* (`#F9F7F3` / `#C93B2B` / `#1F6E58`) | *Qinghua Porcelain Cobalt & Celadon* (`#F3F6FA` / `#1D4ED8` / `#0F766E`) |
| **Typography** | `Instrument Serif` · `Inter` · `Noto Serif SC` | `Newsreader` · `DM Sans` · `Noto Serif SC` |
| **Seal Mark** | `汉` (Vermilion Seal) | `进` (Cobalt Porcelain Seal) |
| **Vocabulary** | **300** essential words (Core 1–150 + Extension 151–300) | **500** new words — 0 overlap with HSK 1 (Core 1–200 + Extension 201–500) |
| **Lessons** | **20** thematic lessons (15 words each) | **25** thematic lessons (20 words each) |
| **Sentences** | **80** complete sentences (4 per lesson) | **100** complete sentences (4 per lesson) |
| **Handwriting Tab** | — | **Dedicated Quizlet-style `米字格` Calligraphy Studio** |
| **Storage Key** | `hsk1_studio_editorial_v2` | `hsk2_studio_editorial_v1` |

---

## Key Features

### 1. Editorial Bento Dashboard & 4-Stage Randomized Lessons
- Clean Bento hero featuring the active lesson resume card, live **next-word preview** (audio + optional Pinyin toggle), **circular SVG progress ring**, **7-day regularity chart**, and quick-access cards.
- **Coherent Fisher-Yates randomization** on every lesson replay so answers cannot be memorized by position:
  - **Stage 1 — Vocabulary:** Theme words presented in a fresh randomized order.
  - **Stage 2 — Listening & Recognition Quiz:** Balanced 3 oral + 3 reading mix in randomized order, prioritizing same-theme distractors.
  - **Stage 3 — Sentence Practice:** Balanced 2 listening + 2 sentence-building mix in randomized order, prioritizing same-theme distractors and non-trivial token shuffles.
  - **Stage 4 — Summary:** Accuracy score, unlocked flashcard count, and one-click replay.

| HSK 1 Studio (Washi & Vermilion) | HSK 2 Studio (Qinghua Cobalt & Celadon) |
| :---: | :---: |
| ![HSK 1 Dashboard](./assets/screenshots/hsk1-dashboard.png) | ![HSK 2 Dashboard](./assets/screenshots/hsk2-dashboard.png) |

---

### 2. Smart Flashcards & Dual-Mode Sentence Builder
- **Strict 3-step active recall:** Hanzi first → reveal **Pinyin** (tone-colored) → reveal **English / French meaning & example sentence**.
- Self-rate cards as **À revoir** (review), **Presque** (almost), or **Maîtrisé** (mastered) with dynamic filtering and automatic re-queueing.
- **Interactive Sentence Construction** (available automatically at Step 3 of `Cartes` and standalone via the `Phrases` tab):
  - **`Mots` (Word Tiles Mode):** Shuffled target words mixed with plausible distractors (*intrus*). Selecting a word moves it into the answer zone while leaving an **empty, fixed-width greyed-out placeholder slot** in the bank (zero layout shift). Click any placed word to snap it back into its exact original slot.
  - **`Taper` (Free Chinese Typing Mode):** Type the Hanzi sentence directly with full **Chinese IME composition safety** (no DOM re-render on `input`, ignores `Enter` while composing candidates). Spaces and punctuation are optional during validation. Wrong submissions display a **character-by-character visual diff** alongside the full correction and audio.

| Word Tiles Mode (`Mots`) with Fixed Slots & Distractors | Chinese Typing Mode (`Taper`) with Character Diff |
| :---: | :---: |
| ![HSK 1 Sentence Builder](./assets/screenshots/hsk1-sentence-builder.png) | ![HSK 1 Typing Mode](./assets/screenshots/hsk1-typing-mode.png) |

---

### 3. HSK 2 Handwriting Studio (Quizlet-Style Calligraphy Practice)
Exclusive to **HSK 2 Studio**, accessible from the top navigation (`Handwriting`) and mobile bottom bar (`Écriture`):

- **English-first prompt** with optional on-demand **French (`FR`)**, **Pinyin**, and **Audio** hints.
- **Retina-crisp (`devicePixelRatio`) canvas** supporting mouse, touch, and stylus/Apple Pencil with smooth quadratic Bézier strokes and velocity/pressure-sensitive ink width.
- **Multi-character slot persistence:** Words with 2–4 characters let you draw each character in its own box while preserving ink across switches.
- **Traditional guide grids:** Toggle between **`米字格`** (star grid), **`田字格`** (crosshair grid), and **blank paper**, plus **Undo**, **Clear**, and **Ink Color** (Slate Ink / Cobalt Blue).
- **Solution & Ghost Overlay (`Calquer`):** Clicking **`Afficher la solution`** reveals the target word, tone-colored Pinyin, EN/FR translations, example sentence, and automatically projects a translucent reference character behind your strokes for instant visual self-grading.
- **Quizlet-style spaced review & persistence:**
  - **`Non, raté` (`1` / `←`):** Marks the word as *Still learning* (`À revoir`), resets its streak, and **automatically re-inserts it 2–3 cards later** in the current round.
  - **`Oui, réussi` (`2` / `→`):** Marks the word as *Known* (`Réussi`), increments its mastery streak, and advances the session.
  - Filter by status (`Tous`, `À revoir`, `Nouveaux`, `Réussis`, `Mots vus`), by lesson (`01`–`25`), and by round length (`10`, `20`, or all), with a segmented mastery bar and round summary screen.

![HSK 2 Handwriting Studio](./assets/screenshots/hsk2-handwriting.png)

---

### 4. Vertical Shorts Feed & Searchable Lexicon
- **Shorts:** Mobile-first vertical snap-scrolling exercise feed mixing **Quiz Audio**, **Flash Caractère**, **Phrase à trous** (cloze), and **Vrai ou Faux**, complete with streak tracking, source filter (`Mes mots vus` / `Tous`), and quick action rail (normal audio, slow audio, Pinyin toggle, bookmark to Flashcards).
- **Lexicon:** Instant search across **Hanzi, tone-marked Pinyin, plain Pinyin (no accents), English, and French**, with lesson/status filters, normal & slow Mandarin audio, per-word Pinyin reveal, and toggleable **4-tone color coding**.

| HSK 2 Lexicon (500 Words · Tone Colors) | HSK 1 Shorts | HSK 2 Shorts (Midnight Indigo) |
| :---: | :---: | :---: |
| ![HSK 2 Lexicon](./assets/screenshots/hsk2-lexique.png) | ![HSK 1 Shorts](./assets/screenshots/hsk1-shorts.png) | ![HSK 2 Shorts](./assets/screenshots/hsk2-shorts.png) |

---

### 5. Mobile-First Responsive Experience
Both apps adapt cleanly from widescreen desktop (`1280px+`) and compact laptops (`1024px`) down to narrow mobile viewports (`360px`–`390px`), featuring a glassmorphic bottom navigation bar, single-line filter pills, and zero horizontal overflow.

![Mobile Showcase — HSK 1 Dashboard & HSK 2 Handwriting](./assets/screenshots/mobile-showcase.png)

---

## Quick Start

### Option 1 — Run Locally (No Build Required)
1. Clone this repository:
   ```bash
   git clone https://github.com/MycroftXIII/hsk-studio.git
   cd hsk-studio
   ```
2. Open `index.html`, `HSK_1_Studio_-_Apprendre_le_Chinois.html`, or `HSK_2_Studio_-_Apprendre_le_Chinois.html` directly in any modern browser (Chrome, Safari, Firefox, Edge).

### Option 2 — Deploy via GitHub Pages
1. Go to **Repository Settings → Pages**.
2. Set **Source** to `Deploy from a branch`, select `main` and `/ (root)`.
3. Share the live URL — `index.html` automatically serves as the portal linking both apps.

---

## Technical Details

- **Zero dependencies / build pipeline:** Self-contained HTML files using Tailwind CSS (Play CDN with custom theme tokens), Google Fonts, and vanilla ES6+ JavaScript.
- **Audio Engine:** Uses the browser's built-in **Web Speech API** (`zh-CN` voice with graceful fallback and normal `1.0×` / slow `0.65×` playback rates).
- **Local Persistence:** Progress is stored strictly client-side in `localStorage` under two independent keys so HSK 1 and HSK 2 never conflict:
  - HSK 1: `hsk1_studio_editorial_v2`
  - HSK 2: `hsk2_studio_editorial_v1` (includes `handwriting.progress` & `handwriting.stats`)
- **Keyboard Shortcuts (HSK 2 Handwriting):** `Space` / `Enter` to reveal solution, `1` / `←` for *Non, raté*, `2` / `→` for *Oui, réussi*, `Z` to undo the last stroke.

---

## License

Released under the [MIT License](./LICENSE).
