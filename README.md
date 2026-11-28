
# 🔍 PolicyLens: Terms & Conditions, Translated

> A "Grammarly + ChatGPT" for Terms & Conditions. Know what you're agreeing to in seconds, not hours.

## Problem
Nobody reads T&Cs or Privacy Policies. They're long, full of legal jargon, and users end up
agreeing to data collection and sharing they never knew about.

## Solution
A browser extension that detects policy pages automatically, summarizes them in plain
language, and flags risky clauses so users can decide quickly and confidently.

## Features
- **Auto-detection**: recognizes T&C / Privacy Policy pages as you browse
- **Plain-English summary**: short, easy-to-understand bullet points
- **Clause highlighting**:
  - Data collection (what info is taken)
  - Permissions (camera, location, contacts, etc.)
  - Data sharing (third parties, advertisers)
  - User rights (delete data, opt-out)
- **"What access does this site have?"**: clear, human-readable breakdown
  - "This site tracks your location"
  - "This site shares data with advertisers"
- **Risk verdict**: 🟢 Safe · 🟡 Proceed with caution · 🔴 Risky
- **Clean popup panel**: color-coded and visual

## How It Works
1. Content script detects a policy page (URL patterns, page title, keywords)
2. Page text is extracted and cleaned
3. Text is sent to an LLM for summarization and clause classification
4. Results are rendered in a summary panel with a risk score

## Tech Stack (suggested)
- **Extension**: Chrome Extension (Manifest V3), JavaScript/React
- **Backend**: Node.js / Python (FastAPI)
- **AI**: LLM API for summarization and risk analysis
- **UI**: Tailwind CSS

## Getting Started
```bash
git clone <repo-url>
cd policylens
npm install
npm run build
```
Then open `chrome://extensions` → enable Developer Mode → **Load unpacked** → select the `dist` folder.

## Roadmap
- Risk score history per website
- Multi-language support
- Compare policies across sites
- Firefox / Edge support

## Team
<your names here>