<div align="center">
<h1 align="center">🧪 Exploring Artificial Intelligence (<code>playing_with_IA</code>)</h1>
<p align="center">
  <a href="README.md"><img src="https://flagcdn.com/w20/es.png" width="18" alt="Español"> Español</a>
  &nbsp;·&nbsp;
  <img src="https://flagcdn.com/w20/gb.png" width="18" alt="English"> <strong>English</strong>
</p>
<p align="center">
  <img src="https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white" alt="HTML5">
  <img src="https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white" alt="CSS3">
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black" alt="JavaScript">
  <img src="https://img.shields.io/badge/React%20%2B%20TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white" alt="TypeScript">
  <img src="https://img.shields.io/badge/LLM%20Benchmarks-6E40C9?style=flat-square" alt="LLM Benchmarks">
</p>
</div>

---

## 📌 What this is

This repository is my hands-on sandbox to test **how well language models actually code in practice**. Instead of staying purely theoretical, I give different LLMs the exact same prompt—or use them to prototype small web tools in **HTML, CSS, JavaScript, and TypeScript**—to compare what works, what breaks, and how much manual cleanup is still needed.

## 🖼️ Visual preview

| 🐍 [Snake Game (15 LLMs)](snake_game/README.md) | 🎨 [Palette Extractors](paleta_colores/README.md) | 📊 [Sales Dashboard](dashboard_sales/README.md) | 📈 [CSV Visualizer](visualizador_forecasting/README.md) |
| :---: | :---: | :---: | :---: |
| <img src="snake_game/images/Claude_Opus_4.5.png" height="140" alt="Snake Game"> | <img src="paleta_colores/images/Gemini_2.5_Pro_Preview_03_25.png" height="140" alt="Color Palette Extractor"> | <img src="dashboard_sales/Dashboard_01.png" height="140" alt="Sales Dashboard"> | <img src="visualizador_forecasting/csv_temporal_visualizer.png" height="140" alt="CSV Visualizer"> |
| Same one-shot prompt across 15 models | 6-model comparison | Full prototype in &lt; 5 min | Time series explorer with Plotly |

## 📂 Included projects

- 🐍 **[`snake_game/`](snake_game/README.md)** — **15-LLM same-prompt benchmark** (`GPT-4o`, `GPT-5 Codex`, `GPT-6.3 Astra`, `Claude 3.5 / 4.5 / Opus 4.5 / Opus 5.5`, `Gemini 2.0 / 2.5 Pro / Helium`, `DeepSeek R1`, `Grok Code Fast1`, `Llama 3.3`, `Phi 4`, `Qwen 2.5`), evaluating one-shot adherence to rules in a single HTML file.
- 🎨 **[`paleta_colores/`](paleta_colores/README.md)** — **Color palette extractors**: six implementations (`GPT-4 Turbo`, `Gemini 2.5 Pro`, `Deepsite`, `Gemini Helium`, `Claude Opus 5.5`, `GPT-6.3 Astra`) compared on extraction logic, `canvas` handling, CSS, and UX.
- 📊 **[`dashboard_sales/`](dashboard_sales/README.md)** — **Sales dashboard**: interactive prototype generated with Claude 3.5 Sonnet in 3 iterations (< 5 minutes) on sample CSV data, featuring heatmaps, stacked bars, and dynamic filters.
- 📈 **[`visualizador_forecasting/`](visualizador_forecasting/README.md)** — **CSV time series visualizer**: browser tool built with Papa Parse and Plotly.js for trend/seasonality, histograms, IQR outlier boxplots, and autocorrelation (ACF).
- 🇬🇧 **[`aprende_ingles/`](aprende_ingles/README.md)** — **Aprende Inglés**: interactive web app built with React, TypeScript, and Vite for vocabulary and phrase practice, with optional `GEMINI_API_KEY` support.

## 🎯 What I'm testing

- 🔍 How far a model can get in a **single shot** against a concrete spec.
- ⚡ How fast an idea can turn into a working browser prototype.
- 🛠️ Where human review, debugging, and understanding the generated code remain essential.

## 🚀 Running locally

> [!TIP]
> The experiments in `snake_game/`, `paleta_colores/`, `dashboard_sales/`, and `visualizador_forecasting/` are self-contained HTML/JS apps—no dependency install required.

1. **For HTML / JS apps**, start a local server from the repository root:

   ```bash
   python -m http.server 8000
   ```

   Open `http://localhost:8000` in your browser and navigate to the folder you want to try.

2. **For [`aprende_ingles/`](aprende_ingles/README.md)** (React + Vite):

   ```bash
   cd aprende_ingles
   npm install
   npm run dev
   ```

   Optionally, add `GEMINI_API_KEY` to a `.env.local` file to enable AI-assisted feedback.

> [!NOTE]
> Enabling **GitHub Pages** under *Settings → Pages* on the default branch makes every HTML demo directly playable online without cloning.
