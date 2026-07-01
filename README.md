# One Minute. — Trump Tariff Insider Trade Analysis

An investigative financial analysis examining suspicious cryptocurrency trading patterns around President Trump's October 2025 tariff announcement.

## 🔍 Overview

This is a single-page, cinematic scroll-story that investigates a $1.1 billion cryptocurrency short position executed with impossible timing — one minute before Trump announced 100% tariffs on China. The analysis walks through the timeline of the trade, the fallout, and ranks the top 10 individuals most likely to have had the capability and opportunity to execute it, based on:

- Blockchain evidence
- Cryptocurrency expertise
- Trump administration proximity
- Financial capability
- Trading sophistication

## 📊 Key Features

- **Cinematic scroll narrative**: hero, timeline, fallout stats, and pattern sections reveal as you scroll
- **Animated stat counters** for the headline figures ($180M profit, 1.66M liquidations, $560B erased, 86,000 BTC)
- **Interactive suspects list**: the top 3 ranked individuals open a full dossier overlay with a confidence-metric breakdown; the remaining 7 are shown for context
- **Fully responsive**, dark, mobile-first layout
- **Zero build step** — plain HTML/CSS/JS, no frameworks or bundler required

## 🚀 Deployment on Vercel

This is a static site with no build command, so Vercel needs no special configuration — `vercel.json` in this repo just adds security headers and clean URLs.

### Deploy via GitHub (recommended)

1. Push this repository to GitHub (already done if you're reading this from the repo).
2. Go to [vercel.com/new](https://vercel.com/new) and sign in.
3. Click **Import Project** and select this GitHub repository.
4. Vercel will auto-detect it as a static site:
   - **Framework Preset**: Other
   - **Build Command**: (leave empty)
   - **Output Directory**: `.` (repo root)
5. Click **Deploy**. Vercel will build a preview on every push and a production deployment on every push to `main`.
6. (Optional) Add a custom domain under **Project Settings → Domains**.

### Deploy via Vercel CLI

```bash
npm i -g vercel
vercel        # preview deployment
vercel --prod # production deployment
```

## 📁 Project Structure

```
trump-tariff-insider-analysis/
├── index.html      # The entire site — markup, styles, and JS (self-contained)
├── vercel.json     # Vercel headers / routing config (no build needed)
└── README.md       # This file
```

## 🎨 Customization

The site is fully self-contained in `index.html`:

1. Edit the HTML content directly for copy changes.
2. The `suspects` array near the top of the `<script>` block drives the ranked list and dossier overlay — edit names, scores, tags, metrics, and detail entries there.
3. Colors, spacing, and type are controlled by the CSS custom properties at the top of the `<style>` block.

## 📋 Content Sections

1. **Hero** — "One Minute." headline and case summary
2. **01 — The Setup** — who the trader is and how the position was built
3. **02 — The Sixty Seconds** — timeline from the final short to the tariff announcement to the payout
4. **03 — The Fallout** — carnage counters and the traced wallet
5. **04 — The Field** — ranked list of 10 possible suspects, with dossiers for the top 3:
   - Howard Lutnick (Commerce Secretary)
   - Cameron & Tyler Winklevoss (Bitcoin Billionaires)
   - Barron Trump (DeFi Visionary)
6. **05 — The Pattern** — two prior suspiciously-timed trades in 2025
7. **06 — Methodology** — the five research streams behind the analysis
8. **Close** — the unanswered question and disclaimers

## ⚠️ Disclaimer

This report presents analysis based on publicly available information. No allegations of criminal conduct are proven. All individuals are presumed innocent. This analysis identifies capability and opportunity, not guilt.

## 📜 License

This project is provided for educational and research purposes only.

## 🤝 Contributing

This is an investigative analysis report. For corrections or additional evidence, please open an issue with documented sources.

## 📧 Contact

For questions or additional information, please open an issue in this repository.

---

**Built with:** HTML, CSS, vanilla JS (no frameworks or build step)
**Deployment:** Vercel
**Status:** Active Research
