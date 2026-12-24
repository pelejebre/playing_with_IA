<div align="center">
<h1 align="center">🧪 Explorando la Inteligencia Artificial (<code>playing_with_IA</code>)</h1>
<p align="center">
  <img src="https://flagcdn.com/w20/es.png" width="18" alt="Español"> <strong>Español</strong>
  &nbsp;·&nbsp;
  <a href="README_en.md"><img src="https://flagcdn.com/w20/gb.png" width="18" alt="English"> English</a>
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

## 📌 Qué hay aquí

Este repositorio es mi cuaderno de pruebas para entender **qué tan bien programan los modelos de lenguaje en la práctica**. En lugar de quedarme en la teoría, pongo a distintos LLMs frente al mismo *prompt* o los uso para prototipar herramientas web pequeñas en **HTML, CSS, JavaScript y TypeScript** y comparar qué sale bien, qué falla y cuánto hay que tocar a mano.

## 🖼️ Vista rápida de los experimentos

| 🐍 [Snake Game (15 LLMs)](snake_game/README.md) | 🎨 [Extractores de Paleta](paleta_colores/README.md) | 📊 [Dashboard de Ventas](dashboard_sales/README.md) | 📈 [Visualizador CSV](visualizador_forecasting/README.md) |
| :---: | :---: | :---: | :---: |
| <img src="snake_game/images/Claude_Opus_4.5.png" height="140" alt="Snake Game"> | <img src="paleta_colores/images/Gemini_2.5_Pro_Preview_03_25.png" height="140" alt="Extractor de paleta"> | <img src="dashboard_sales/Dashboard_01.png" height="140" alt="Dashboard de ventas"> | <img src="visualizador_forecasting/csv_temporal_visualizer.png" height="140" alt="Visualizador CSV"> |
| Mismo *prompt* one-shot en 15 modelos | Comparativa de 6 modelos | Prototipo completo en &lt; 5 min | Exploración de series temporales con Plotly |

## 📂 Proyectos incluidos

- 🐍 **[`snake_game/`](snake_game/README.md)** — **Comparativa de 15 LLMs bajo el mismo *prompt*** (`GPT-4o`, `GPT-5 Codex`, `GPT-6.3 Astra`, `Claude 3.5 / 4.5 / Opus 4.5 / Opus 5.5`, `Gemini 2.0 / 2.5 Pro / Helium`, `DeepSeek R1`, `Grok Code Fast1`, `Llama 3.3`, `Phi 4`, `Qwen 2.5`). Evalúa si cumplen todas las reglas en un único HTML sin segundas oportunidades.
- 🎨 **[`paleta_colores/`](paleta_colores/README.md)** — **Extractores de paleta de colores**: seis implementaciones (`GPT-4 Turbo`, `Gemini 2.5 Pro`, `Deepsite`, `Gemini Helium`, `Claude Opus 5.5`, `GPT-6.3 Astra`) comparadas en algoritmo de extracción, manejo de `canvas`, CSS y experiencia de uso.
- 📊 **[`dashboard_sales/`](dashboard_sales/README.md)** — **Dashboard de ventas**: prototipo interactivo generado con Claude 3.5 Sonnet en 3 iteraciones (< 5 minutos) sobre datos CSV ficticios, con mapa de calor, barras apiladas y filtros dinámicos.
- 📈 **[`visualizador_forecasting/`](visualizador_forecasting/README.md)** — **Visualizador de series temporales CSV**: herramienta web hecha con Papa Parse y Plotly.js para revisar tendencia, estacionalidad, histogramas, *boxplots* con detección de outliers (IQR) y autocorrelación (ACF).
- 🇬🇧 **[`aprende_ingles/`](aprende_ingles/README.md)** — **Aprende Inglés**: aplicación interactiva construida con React, TypeScript y Vite para practicar vocabulario y frases, con soporte opcional para `GEMINI_API_KEY`.

## 🎯 Qué busco comprobar

- 🔍 Hasta dónde llega un modelo en **una sola pasada** frente a un requisito concreto.
- ⚡ Qué tan rápido se puede pasar de una idea a un prototipo funcional en el navegador.
- 🛠️ Dónde sigue siendo imprescindible revisar, depurar y entender el código generado.

## 🚀 Cómo probarlos en local

> [!TIP]
> Los experimentos de `snake_game/`, `paleta_colores/`, `dashboard_sales/` y `visualizador_forecasting/` son archivos HTML/JS autocontenidos: no requieren instalación de dependencias.

1. **Para las aplicaciones HTML / JS**, inicia un servidor local en la raíz del repositorio:

   ```bash
   python -m http.server 8000
   ```

   Abre `http://localhost:8000` en el navegador y entra en la carpeta que quieras probar.

2. **Para [`aprende_ingles/`](aprende_ingles/README.md)** (React + Vite):

   ```bash
   cd aprende_ingles
   npm install
   npm run dev
   ```

   Opcionalmente, crea un archivo `.env.local` con `GEMINI_API_KEY` para habilitar el feedback asistido por IA.

> [!NOTE]
> Si activas **GitHub Pages** en *Settings → Pages* sobre la rama principal, todas las demos HTML quedan navegables directamente online sin clonar el repositorio.
