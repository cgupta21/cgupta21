<!-- Profile Banner -->
<picture>
  <source
    media="(prefers-color-scheme: dark)"
    srcset="https://raw.githubusercontent.com/cgupta21/cgupta21/main/dark.svg">
  <source
    media="(prefers-color-scheme: light)"
    srcset="https://raw.githubusercontent.com/cgupta21/cgupta21/main/light.svg">
  <img
    alt="Chandan Kumar Gupta"
    src="https://raw.githubusercontent.com/cgupta21/cgupta21/main/light.svg"
    width="100%">
</picture>

<div align="center">

  <h1>Hi, I'm Chandan Kumar Gupta</h1>
  <p><strong>Integrated MCA Student | Full-Stack Developer</strong></p>
  <p>
    I build real-time applications, privacy-first tools, and browser-based software.
    Interested in software architecture, local-first systems, AI integration, and creating reliable applications that solve practical problems.
  </p>

  <a href="https://chandangupta.pages.dev/" target="_blank" rel="noopener noreferrer">
    <img src="https://img.shields.io/badge/Portfolio-Visit_Website-333333?style=for-the-badge&logo=googlechrome&logoColor=white" alt="Portfolio Website">
  </a>
  &nbsp;
  <a href="https://github.com/cgupta21" target="_blank" rel="noopener noreferrer">
    <img src="https://img.shields.io/badge/GitHub-Profile-181717?style=for-the-badge&logo=github&logoColor=white" alt="GitHub Profile">
  </a>
  &nbsp;
  <a href="https://www.linkedin.com/in/cgupta21/" target="_blank" rel="noopener noreferrer">
    <img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn">
  </a>

</div>

---

## About Me

- **Full-Stack Software Development:** Designing and building end-to-end web applications across TypeScript, React, Next.js, Bun, Node.js, and Python.
- **Real-Time Collaboration & Synchronization:** Working with CRDTs (Yjs), WebSockets, offline persistence (IndexedDB), and durable server-side state.
- **Local-First & Privacy-First Software:** Building client-side tools and PWAs that process files and data directly in the browser without uploading user content.
- **Browser-Based AI & ML Inference:** Running neural inference and OCR locally in Web Workers using ONNX Runtime Web, WebAssembly, and Transformers.js.
- **Architecture & Performance:** Focusing on clean system boundaries, capability gating, batched persistence, and responsive user interfaces.
- **Automated Testing & Security:** Writing unit, integration, and end-to-end tests with Vitest, Playwright, and Pytest alongside strict CSP and input validation.
- **Shipping Practical Applications:** Taking projects from architecture and implementation through CI/CD and production deployment.

---

## Featured Projects

### 01. Coherence — Flagship Project `Pre-release · v0.2.1`

> **Real-time, offline-first collaborative workspace** featuring CRDT synchronization across rich documents, quick notes, code workspaces, presentations, and spreadsheets, paired with temporary per-document session chat. Combines a Next.js client with a Bun and PostgreSQL sync server using Yjs CRDTs, IndexedDB offline drafts, and revision-specific durable persistence.

- **Primary Technologies:** `Next.js` `React` `TypeScript` `Yjs` `Bun` `PostgreSQL` `Vercel` `Render` `Neon`
- **Links:** [Source Code](https://github.com/cgupta21/coherence) · [Live Demo](https://coherence-dev.vercel.app)

---

### 02. CACHEX `Stable · v1.0.0`

Redis-inspired in-memory key-value database built from scratch in **Go** (standard library only, zero external Go dependencies) featuring five binary-safe data types, indexed skip lists, concurrent TCP/TLS networking, RESP2 protocol, transactions, Pub/Sub, eight eviction policies, CRC32C AOF/snapshot crash recovery, and authenticated TLS primary-replica replication — paired with a real-time React/TypeScript administration dashboard. Verified at **678K+ GET ops/s** (pipelined), **1M keys**, and **1,000 simultaneous TCP connections** with zero leaked connections, plus green CI across Linux, Windows, Docker, `redis-cli` interop, and Playwright.

- **Primary Technologies:** `Go` `React` `TypeScript` `RESP2` `TCP/IP` `TLS` `Docker` `GitHub Actions`
- **Links:** [Source Code](https://github.com/cgupta21/cachex) · [Release v1.0.0](https://github.com/cgupta21/cachex/releases/tag/v1.0.0)

### 03. TENSORIX `Stable · v1.0.0`

CPU-first deep learning framework built from scratch in **Python and NumPy** (sole core runtime dependency) featuring a NumPy-backed tensor engine, custom reverse-mode autograd with iterative topological traversal, neural network modules, CNNs, normalization, dropout, optimizers, safe JSON+NPZ serialization (`allow_pickle=False`), a bounded FastAPI worker backend, and Docker packaging — paired with a **12-workspace React/TypeScript visual laboratory**. Verified on the official 10,000-image MNIST test set at **98.84% CNN accuracy** (**9,098 trainable parameters**) and **98.35% Dense MLP accuracy** with `0.000e+00` reload difference, plus **8/8 passing CI jobs** across Linux, Windows, packaging, security audits, Playwright (Chromium/Firefox/WebKit), and Docker restart persistence.

- **Primary Technologies:** `Python` `NumPy` `FastAPI` `React` `TypeScript` `SQLite` `Docker` `GitHub Actions`
- **Links:** [Source Code](https://github.com/cgupta21/tensorix) · [Release v1.0.0](https://github.com/cgupta21/tensorix/releases/tag/v1.0.0)

### 04. LEXSIFT `Beta · v1.0.0-beta.6`

Privacy-first, browser-based document extraction, OCR, and calibrated AI-text likelihood estimation running locally in Web Workers with explicit user consent and offline Cache Storage.

- **Primary Technologies:** `TypeScript` `React` `Vite` `ONNX Runtime` `WebAssembly` `Transformers.js` `Web Workers` `Cloudflare Pages`
- **Links:** [Source Code](https://github.com/cgupta21/lexsift) · [Live Demo](https://lexsift.pages.dev/)

### 05. Gravipress `Production · v1.3.2`

Browser-based file compression toolkit for PDF documents, raster images, native browser audio/video, batch processing, and lossless ZIP/GZIP archives with offline PWA support.

- **Primary Technologies:** `JavaScript` `Web Workers` `WebCodecs` `pdf-lib` `fflate` `Cloudflare Pages`
- **Links:** [Source Code](https://github.com/cgupta21/gravipress) · [Live Demo](https://gravipress.pages.dev/)

### 06. Prismex `Stable · v1.0.2`

Local-first universal file converter supporting images, documents, spreadsheets, data, audio, video, archives, fonts, and ebooks with runtime capability gating, layout-preserving DOCX-to-PDF conversion, batch ZIP export, and offline PWA functionality.

- **Primary Technologies:** `TypeScript` `React` `Vite` `WebCodecs` `Vitest` `Playwright`
- **Links:** [Source Code](https://github.com/cgupta21/prismex) · [Live Demo](https://prismex.pages.dev/)

### 07. Arsenic `Stable`

GitHub developer intelligence dashboard that transforms public GitHub REST and GraphQL activity into 365-day contribution analytics, repository health insights, side-by-side developer comparisons, and exportable PNG/PDF reports.

- **Primary Technologies:** `TypeScript` `React` `Vite` `Node.js` `Express` `GitHub API` `Vercel`
- **Links:** [Source Code](https://github.com/cgupta21/Arsenic) · [Live Demo](https://arsenic-rho.vercel.app)

### 08. UNBOUND `Stable`

Browser-based 3D open-world driving, flight, and exploration game set in a coastal city featuring cars, motorcycles, helicopters, speedboats, missions, police pursuits, and persistent browser save progress.

- **Primary Technologies:** `JavaScript` `WebGL` `HTML5` `CSS3` `GitHub Pages`
- **Links:** [Source Code](https://github.com/cgupta21/UNBOUND) · [Live Demo](https://cgupta21.github.io/UNBOUND/)

---

## Tech Stack

<div align="center">

| Category | Technologies |
|:---|:---|
| **Programming** | `TypeScript` `JavaScript` `Python` `Java` `Go` |
| **Frontend** | `React` `Next.js` `Vite` `HTML5` `CSS3` |
| **Backend** | `Bun` `Node.js` `Express.js` `FastAPI` `Go` |
| **Databases** | `PostgreSQL` `MongoDB` `MySQL` `SQLite` |
| **AI & Browser Technologies** | `NumPy` `ONNX Runtime` `WebAssembly` `Web Workers` `Yjs` `Transformers.js` |
| **Testing** | `Vitest` `Playwright` `Pytest` |
| **Cloud & Deployment** | `Docker` `Cloudflare Pages` `Vercel` `Render` `Neon` `GitHub Actions` |
| **Development Tools** | `Git` `GitHub` `Antigravity` `Android Studio` |

<br>

<p align="center">
  <img src="https://skillicons.dev/icons?i=ts,js,py,java,go,react,nextjs,vite,html,css,bun,nodejs,express,fastapi,postgres,mongodb,mysql,sqlite,wasm,vitest,cloudflare,vercel,githubactions,git,github,androidstudio&perline=9" alt="Tech Stack Icons">
</p>

</div>

---

## GitHub Streak

<div align="center">

  <img
    width="100%"
    src="https://streak-stats.demolab.com/?user=cgupta21&hide_border=true&background=0A101F&stroke=22D3EE&ring=A78BFA&fire=10B981&currStreakLabel=22D3EE&sideLabels=94A3B8&currStreakNum=F8FAFC&sideNums=F8FAFC&dates=64748B&titleColor=22D3EE&card_width=1180"
    alt="GitHub Streak Stats">

</div>

---

## Contribution Snake

<div align="center">
  <picture>
    <source
      media="(prefers-color-scheme: dark)"
      srcset="https://raw.githubusercontent.com/cgupta21/cgupta21/output/github-snake-dark.svg">
    <source
      media="(prefers-color-scheme: light)"
      srcset="https://raw.githubusercontent.com/cgupta21/cgupta21/output/github-snake.svg">
    <img
      alt="GitHub Contribution Snake"
      src="https://raw.githubusercontent.com/cgupta21/cgupta21/output/github-snake.svg"
      width="100%">
  </picture>
</div>

---

## Connect with Me

<div align="center">

  <a href="https://www.linkedin.com/in/cgupta21/" target="_blank" rel="noopener noreferrer">
    <img
      src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white"
      alt="LinkedIn">
  </a>
  &nbsp;

  <a href="https://github.com/cgupta21" target="_blank" rel="noopener noreferrer">
    <img
      src="https://img.shields.io/badge/GitHub-181717?style=for-the-badge&logo=github&logoColor=white"
      alt="GitHub">
  </a>
  &nbsp;

  <a href="mailto:guptachandan2690@gmail.com">
    <img
      src="https://img.shields.io/badge/Gmail-D14836?style=for-the-badge&logo=gmail&logoColor=white"
      alt="Gmail">
  </a>
  &nbsp;

  <a href="https://www.instagram.com/cgupta.21/" target="_blank" rel="noopener noreferrer">
    <img
      src="https://img.shields.io/badge/Instagram-E4405F?style=for-the-badge&logo=instagram&logoColor=white"
      alt="Instagram">
  </a>
  &nbsp;

  <a href="https://www.facebook.com/guptachandan21" target="_blank" rel="noopener noreferrer">
    <img
      src="https://img.shields.io/badge/Facebook-1877F2?style=for-the-badge&logo=facebook&logoColor=white"
      alt="Facebook">
  </a>

</div>
