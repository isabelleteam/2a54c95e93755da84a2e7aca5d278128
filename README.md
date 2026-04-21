# AI Use Disclosure Table Generator

A browser-based tool for generating structured AI use disclosure tables for academic papers. Fill out a form and export to **Markdown**, **LaTeX**, **Word (.docx)**, or **PDF** — no server, no data collection.

**Live tool → [your-username.github.io/ai-disclosure](https://your-username.github.io/ai-disclosure)**

---

## What it does

Generates a disclosure table covering five dimensions:

| # | Section |
|---|---------|
| 1 | **Purpose** — labelling, data generation, AI-participant interaction, other |
| 2 | **Model(s)** — version, access method, temperature, top P/K, batch size, caching, seed, use |
| 3 | **Prompt disclosure** — verbatim / exemplary / not disclosed + location |
| 4 | **Prompt variation** — yes / no |
| 5 | **Validation** — human (with sub-types), other models, other methods |

Supports **multiple models** — adds one column per model in the output table.

---

## Hosting on GitHub Pages

### Step 1 — Create the repository

```bash
# Option A: via GitHub CLI
gh repo create ai-disclosure --public
cd ai-disclosure

# Option B: create a new repo at github.com/new
# Name it: ai-disclosure
# Set to Public
# Do NOT initialise with README (you'll push your own files)
```

### Step 2 — Add the files

```bash
git init
git add index.html README.md
git commit -m "Initial release"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/ai-disclosure.git
git push -u origin main
```

### Step 3 — Enable GitHub Pages

1. Go to your repo on GitHub
2. **Settings → Pages**
3. Under *Source*, select **Deploy from a branch**
4. Branch: **main** / Folder: **/ (root)**
5. Click **Save**

Your site will be live at:
```
https://YOUR-USERNAME.github.io/ai-disclosure
```

GitHub usually takes 1–3 minutes to deploy. Check the **Actions** tab to watch progress.

---

## Updating the tool

```bash
# Edit index.html, then:
git add index.html
git commit -m "Update: describe your change"
git push
```

GitHub Pages redeploys automatically on every push to main.

---

## Local preview

Open `index.html` directly in your browser — no server needed. All exports (Word, PDF) work locally too.

---

## Exports

| Format | Notes |
|--------|-------|
| **Markdown** | GitHub-flavoured, pastes into Notion, Overleaf, HackMD |
| **LaTeX** | Uses `booktabs`; add `\usepackage{booktabs}` to your preamble |
| **Word (.docx)** | Generated client-side via docx.js |
| **PDF** | Landscape A4 via jsPDF + autotable |

---

## Dependencies (CDN, no install)

- [jsPDF](https://github.com/parallax/jsPDF) — PDF generation
- [jspdf-autotable](https://github.com/simonbengtsson/jsPDF-AutoTable) — table layout in PDF
- [docx.js](https://github.com/dolanmiu/docx) — Word file generation
- [Google Fonts](https://fonts.google.com) — Lora, Source Sans 3, JetBrains Mono

All loaded from public CDNs. No npm, no build step.

---

## License

MIT — use freely, modify freely, no attribution required.
