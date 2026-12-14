<h1 align="center">📊 AlgoVizz — Sorting Algorithm Visualizer</h1>

<p align="center">
  An interactive web app that animates popular sorting algorithms step by step, so learners can <b>see</b> how each one works.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/HTML5-E34F26?style=flat-square&logo=html5&logoColor=white" />
  <img src="https://img.shields.io/badge/CSS3-1572B6?style=flat-square&logo=css3&logoColor=white" />
  <img src="https://img.shields.io/badge/JavaScript-F7DF1E?style=flat-square&logo=javascript&logoColor=black" />
  <img src="https://img.shields.io/badge/Prism.js-Code%20Highlighting-1E1E1E?style=flat-square" />
</p>

---

## 📋 Table of Contents
- [Overview](#-overview)
- [Features](#-features)
- [Algorithms Covered](#-algorithms-covered)
- [Tech Stack](#-tech-stack)
- [Project Structure](#-project-structure)
- [Getting Started](#-getting-started)
- [How It Works](#-how-it-works)
- [Future Improvements](#-future-improvements)

---

## 🔎 Overview
**AlgoVizz** turns an array into a row of bars and animates every comparison, swap and merge of a sorting algorithm in real time. Each algorithm also has its own page explaining the idea, its time/space complexity and the code, with syntax highlighting.

## ✨ Features
- 🎞️ **Live animation** of each sorting step, with colour-coded bars (comparing, swapping, sorted)
- 📏 **Adjustable array size** (5 – 35 elements) and **"New Array"** generator
- ⚡ **Speed slider** to slow down or speed up the animation
- ⏸️ **Pause / Reset** controls
- 🧭 **Dynamic legends** that explain what each colour means for the selected algorithm
- 📚 **Dedicated pages per algorithm** with explanation, complexity table and highlighted source code
- 🔒 Sorting buttons are disabled while an animation runs to prevent conflicting states

## 🧮 Algorithms Covered
| Algorithm | Best | Average | Worst | Space |
|---|---|---|---|---|
| Bubble Sort | O(n) | O(n²) | O(n²) | O(1) |
| Selection Sort | O(n²) | O(n²) | O(n²) | O(1) |
| Insertion Sort | O(n) | O(n²) | O(n²) | O(1) |
| Merge Sort | O(n log n) | O(n log n) | O(n log n) | O(n) |
| Quick Sort | O(n log n) | O(n log n) | O(n²) | O(log n) |

## 🛠️ Tech Stack
| Layer | Technology |
|---|---|
| Markup | HTML5 |
| Styling | CSS3 (custom, responsive) |
| Logic & animation | Vanilla JavaScript (async/await + DOM manipulation) |
| Code highlighting | Prism.js |

No frameworks or build tools — it runs directly in the browser.

## 📁 Project Structure
```
Algorithm-Visualizerr/
├── index.html              # Home page + visualizer
├── js_files/
│   ├── sorting.js          # Shared helpers: swap, delay, array generation, controls, legends
│   ├── bubble.js           # Bubble sort animation
│   ├── selection.js        # Selection sort animation
│   ├── insertion.js        # Insertion sort animation
│   ├── merge.js            # Merge sort animation
│   ├── quick.js            # Quick sort animation
│   └── prism.js            # Syntax highlighting
├── views/                  # One explanation page per algorithm
│   ├── Bubble.html  Selection.html  Insertion.html  Merge.html  Quick.html
└── static/                 # Images, logo and CSS (Home, Complexity, prism)
```

## 🚀 Getting Started
```bash
git clone https://github.com/Sarfarajzkhan/Algorithm-Visualizerr.git
cd Algorithm-Visualizerr
```
Then open `index.html` in any modern browser — or serve it locally:
```bash
npx serve .        # or: python -m http.server 8000
```

## ⚙️ How It Works
1. Each array value is rendered as a `<div>` bar whose **height** represents the value.
2. Algorithms are written as `async` functions; after every comparison/swap they `await` a small delay, which produces the animation.
3. The speed slider changes that delay; the size slider regenerates the bars.
4. Bars are recoloured at each step, and a legend explains the colours for the active algorithm.

## 🔮 Future Improvements
- Add Heap Sort, Counting Sort and Radix Sort
- Step-forward / step-back controls and a comparison/swap counter
- Side-by-side race mode to compare two algorithms
- Deploy on GitHub Pages for a live demo

---
<p align="center">Made with ❤️ by <a href="https://github.com/Sarfarajzkhan">Sarfaraj Khan</a></p>
