#  OS Kernel Scheduling & Memory Management Simulator

An interactive, zero-dependency, single-file web simulator for **Virtual Memory Page Replacement** and **Secondary Storage Disk I/O Head Scheduling**. Built to transform static textbook traces into step-by-step visual simulations with live performance comparison charts, automated anomaly detection, and multi-language support.

![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=flat&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=flat&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-ES2022-F7DF1E?style=flat&logo=javascript&logoColor=black)
![Dependencies](https://img.shields.io/badge/Dependencies-Zero-00B894?style=flat)
[![Live Demo](https://img.shields.io/badge/Live_Demo-GitHub_Pages-2ea44f?style=flat&logo=github)](https://kalyankumarn-777.github.io/OS-kernel-scheduling-simulator/)

##  Live Demo

 **Try the live deployed simulator here:** [https://kalyankumarn-777.github.io/OS-kernel-scheduling-simulator/](https://kalyankumarn-777.github.io/OS-kernel-scheduling-simulator/)

##  Key Features

### 1. Virtual Memory & Page Replacement Simulator

* **Side-by-Side Execution:** Simulates **FIFO** (First-In, First-Out), **LRU** (Least Recently Used), and **Optimal (Belady's OPT)** simultaneously across configurable memory frames (`1` to `7` frames).

* **Interactive Reference Tape:** Click any token in the reference string ribbon to jump directly to that execution step.

* **Eviction Transparency:** Color-coded **Page Hit** / **Page Fault** badges with plain-language explanations of every victim page evicted.

* **Belady's Anomaly Detector (1–6 Frame Sweep):** Automatically evaluates frame counts `1` through `6` on your active workload, plots fault curves, and flags an alert whenever FIFO exhibits a non-monotonic fault increase (e.g., `1, 2, 3, 4, 1, 2, 5, 1, 2, 3, 4, 5` jumping from **9 faults at 3 frames** to **10 faults at 4 frames**).

### 2. Disk I/O & Head Scheduling Simulator

* **Six Disk Scheduling Policies:** Benchmarks **FCFS**, **SSTF**, **SCAN (Elevator)**, **C-SCAN**, **LOOK**, and **C-LOOK** across configurable cylinder bounds (`0` to `Max-1`), initial head positions, and initial sweep directions.

* **Interactive HTML5 Canvas Track Plot:** Multi-algorithm trajectory diagram with toggleable overlays and hover tooltips showing step numbers, cylinder coordinates, and cumulative seek distance.

* **Step-by-Step Seek Trace & Comparison Charts:** Live transition table (`From → To`, $|\Delta|$ seek jump, cumulative seek) paired with a total and average seek distance bar chart.

### 3. Controls, Accessibility & Localization

* **Time-Travel Playback:** **Play**, **Pause**, **Previous Step**, **Next Step**, **Show All**, and **Reset** controls with an adjustable playback speed slider (`0.2s` to `1.8s`).

* **Multi-Language Support:** Instant UI translation across **English**, **Kannada (ಕನ್ನಡ)**, **Hindi (हिन्दी)**, and **Spanish (Español)**.

* **Dual Themes & Presets:** High-contrast **Dark Mode** and **Light Mode**, built-in textbook presets, and random workload generators.

##  Quick Start (Online or Local)

### Option 1: Run Live in Browser (GitHub Pages)
Open the deployed web application directly at **[https://kalyankumarn-777.github.io/OS-kernel-scheduling-simulator/](https://kalyankumarn-777.github.io/OS-kernel-scheduling-simulator/)** — no installation required.

### Option 2: Run Locally
Because the entire application is self-contained inside **`index.html`**, there are **no servers, build steps, or packages** to install:

1. **Clone or download** this repository:

   ```bash
   git clone https://github.com/kalyankumarN-777/OS-kernel-scheduling-simulator.git
   cd OS-kernel-scheduling-simulator
   ```

2. **Open `index.html`** directly in any modern browser (Chrome, Edge, Firefox, Safari).

##  Tech Stack & Architecture

| Layer | Technology | Purpose | 
| ----- | ----- | ----- | 
| **Structure** | HTML5 | Semantic layout, tabbed navigation, preset selectors, `<canvas>` & `<svg>` viewports. | 
| **Styling** | CSS3 (Grid, Flexbox, Custom Properties) | Responsive multi-column layouts and instant Dark/Light theme switching. | 
| **Simulation Core** | Vanilla JavaScript (ES2022) | Deterministic snapshot engines for paging and disk scheduling + playback timer state machine. | 
| **Track Visualization** | HTML5 Canvas API | High-DPI (`devicePixelRatio`-scaled) disk head movement lines with interactive hover hit-testing. | 
| **Analytics Charts** | Inline Scalable Vector Graphics (SVG) | Resolution-independent comparison bar charts and 1–6 frame Belady sweep line charts. | 
| **Localization** | Embedded JSON Dictionary | Client-side key-value translation engine (`data-i18n`) without page reloads. | 

##  Sample Benchmark Highlights

* **Page Replacement (`7, 0, 1, 2, 0, 3, 0, 4, 2, 3, 0, 3, 2, 1, 2, 0, 1, 7, 0, 1`, 3 Frames):**

  * **FIFO:** 15 Faults (25.0% Hit Ratio)

  * **LRU:** 12 Faults (40.0% Hit Ratio)

  * **Optimal:** 9 Faults (55.0% Hit Ratio)

* **Disk Scheduling (`98, 183, 37, 122, 14, 124, 65, 67`, Head `53`, Range `0–199`):**

  * **FCFS:** 640 cylinders | **C-SCAN:** 382 cylinders | **SCAN:** 331 cylinders | **C-LOOK:** 322 cylinders | **LOOK:** 299 cylinders | **SSTF:** 236 cylinders

##  Repository Structure

```text
├── index.html   # Complete self-contained simulator (HTML + CSS + JS) deployed on GitHub Pages
└── README.md    # Project overview, live demo link, features, and usage documentation
```
##  Individual Project

**Project Author:** Kalyan Kumar N (`2023BCSE07AED129`)  
**Alliance School of Advanced Computing, Alliance University, Bengaluru**  
*B.Tech in Computer Science and Engineering (AI & ML)*
