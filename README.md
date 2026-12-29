<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-dark.svg">
  <img alt="Ronit Jaiswal: software engineer working on systems, applied ML and full-stack" src="assets/banner-light.svg" width="100%">
</picture>

<p align="center">
  <a href="https://ronitjaiswal1.github.io/"><img alt="Portfolio" src="https://img.shields.io/badge/Portfolio-ronitjaiswal1.github.io-c2410c?style=for-the-badge"></a>
  <a href="https://ronitjaiswal1.github.io/rebuilt-pixel/"><img alt="Rebuilt Pixel" src="https://img.shields.io/badge/Studio-Rebuilt%20Pixel-1c1b19?style=for-the-badge"></a>
  <a href="https://www.linkedin.com/in/ronitjaiswal-rj/"><img alt="LinkedIn" src="https://img.shields.io/badge/LinkedIn-ronitjaiswal--rj-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white"></a>
  <a href="mailto:satyamjeeisc@gmail.com"><img alt="Email" src="https://img.shields.io/badge/Email-satyamjeeisc%40gmail.com-2f6f4f?style=for-the-badge&logo=gmail&logoColor=white"></a>
</p>

B.Tech CSE (AI & ML) at the **University of Delhi** · **IASc–INSA–NASI Summer Research Fellow 2026** (IIT Bombay) · IEEE Student Chapter Vice Chair.

I build software that comes with its own evidence: Windows diagnostics confirmed by **ETW traces**, ML pipelines scored on **frozen held-out sets**, and production web apps that real students and recruiters use. Every number below keeps the conditions it was measured under.

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/numbers-dark.svg">
  <img alt="Key results: 341x fewer CPU cycles (WinPulse), 0.965 leaderboard F0.5 (Amazon ML Challenge, team), 1.8 to 3.9% speed MAPE (traffic CV, synthetic), protected-span loss 30 to 0 of 39 (techdoc), 2,000+ automated tests, 5 live deployments" src="assets/numbers-light.svg" width="100%">
</picture>

## Selected work

| Project | What it is | Stack | Links |
|---|---|---|---|
| **WinPulse** | Windows performance diagnostics: C++ collector, ETW-confirmed findings | C++17 · Win32/PDH · ETW · C# · Python · React | private (walkthrough on request) |
| **FabricOps** | Multi-tenant platform reliability on Kubernetes: autoscaling, failover, noisy-neighbour isolation | k3s · Helm · Celery · Redis · Prometheus · Jaeger · k6 | local (walkthrough on request) |
| **Return Evidence Integrity Engine** | Explainable risk score for e-commerce return photos (pHash reuse, ELA forensics, SKU match) | FastAPI · NumPy · React · Docker | [live demo](https://ronitjaiswal1.github.io/return-evidence-integrity-engine/) · [code](https://github.com/Ronitjaiswal1/return-evidence-integrity-engine) |
| **Multilingual Entity Resolution** | 1.73M business records across 3 countries, Amazon ML Challenge 2026 (team of 4) | LightGBM · E5 · cross-encoder | not published yet (team) |
| **techdoc** | English → Hindi technical documents with LaTeX preserved byte-for-byte | PaddleOCR · IndicTrans2 · FastAPI · Next.js | [live demo](https://ronitjaiswal1.github.io/techdoc/) · [code](https://github.com/Ronitjaiswal1/techdoc) |
| **Traffic Impedance System** | Single-camera vehicle speed on curved roads and level of service (IIT Bombay) | YOLOv8 · ByteTrack · OpenCV | private |
| **Driftline** | Quant-finance learning platform with server-graded questions | Next.js 16 · PostgreSQL · Drizzle | [live](https://quanthelp.vercel.app) |
| **DU TnP Cell website** | Official placement-cell site + CMS, in production (team) | Next.js · Strapi 5 · GCP Cloud Run | [live](https://tnpfot.du.ac.in) |
| **Tally Tide** | Privacy-first Android app that counts the short videos you watch, with no network access | Kotlin · Compose · Room | private |
| **India GIS simulations** | SEIR epidemic on Old Delhi's real street network (IIST) | NetLogo · Mesa | [code](https://github.com/Ronitjaiswal1/India-GIS-Agent-Based-Simulations) |

<details>
<summary><b>WinPulse: how it works and what it measured</b></summary>

<br>

- **Collector (C++17):** PDH system counters plus per-process CPU, memory and I/O via Toolhelp32 and `GetProcess*`. Threads feed a bounded producer–consumer queue that streams NDJSON.
- **Analysis (Python):** SQLite store, anomaly detection and a rule-based bottleneck classifier. Each finding is either *confirmed* by an overlapping ETW trace (C# / .NET 8 analyzer on Microsoft TraceProcessor) or *supported* by a controlled re-run.
- **Benchmarks:** event-wait used **341× fewer CPU cycles** than busy-wait [95% CI 331–353], and buffer reuse cut page faults **2,000×** (2-vCPU CI VM, 30 interleaved reps, bootstrap CIs).
- **Classifier:** held-out micro-F1 went from **0.64 to 0.88** on CI VMs. On a busy laptop it scored only 0.49; I reported that rather than tuning it away.
- **Quality:** 621 pytest, 127 Vitest, 71 xUnit and 14 CTest suites; MSVC `/analyze` and AddressSanitizer in CI.

</details>

<details>
<summary><b>Return Evidence Integrity Engine: five explainable signals</b></summary>

<br>

1. Image quality baseline
2. Evidence reuse via a from-scratch **DCT perceptual hash** with Hamming-distance matching
3. Product/SKU consistency by cosine similarity
4. Claim-vs-photo consistency
5. Digital integrity: **Error Level Analysis**, noise and EXIF forensics

These feed a transparent aggregator, which outputs a 0–100 score, a LOW/MEDIUM/HIGH tier, a recommended action and the merchant's ₹ impact. **366 tests**, including red-team cases, and a **SHA-256-frozen** evaluation holdout that is re-verified in CI.

</details>

<details>
<summary><b>Entity resolution at scale: Amazon ML Challenge 2026 (team “shree”)</b></summary>

<br>

5 sparse TF-IDF channels plus multilingual-E5 dense retrieval generate candidates. A **63-feature LightGBM** matcher scores them, and a fine-tuned **bge-reranker-v2-m3** cross-encoder handles uncertain pairs. **140M candidate pairs** were streamed on a 15 GB laptop. Results: **0.965** public-leaderboard macro F0.5 and **0.979** held-out with the META-A meta-model.

</details>

<details>
<summary><b>techdoc: translating technical pages without breaking the maths</b></summary>

<br>

PP-StructureV3 parses layout, OCR, formulas and reading order. IndicTrans2 translates with protected spans masked, and the page is rebuilt as HTML (KaTeX), Markdown and JSON. Jobs run on a **lease/heartbeat queue** (SQLite/Alembic), so a crashed worker's task is reclaimed. Masking cut protected-span loss from **30/39 to 0/39**, and all **83/83** math spans are kept. 123 pytest tests.

</details>

## Toolbox

**Languages**&nbsp;
![C++](https://img.shields.io/badge/C++17-00599C?logo=cplusplus&logoColor=white)
![Python](https://img.shields.io/badge/Python-3776AB?logo=python&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?logo=typescript&logoColor=white)
![C#](https://img.shields.io/badge/C%23-512BD4?logo=dotnet&logoColor=white)
![Kotlin](https://img.shields.io/badge/Kotlin-7F52FF?logo=kotlin&logoColor=white)
![SQL](https://img.shields.io/badge/SQL-336791?logo=postgresql&logoColor=white)

**Systems**&nbsp;
![Windows](https://img.shields.io/badge/Win32%20·%20PDH%20·%20ETW-0078D4?logo=windows&logoColor=white)
![.NET](https://img.shields.io/badge/.NET%208-512BD4?logo=dotnet&logoColor=white)
![CMake](https://img.shields.io/badge/CMake-064F8C?logo=cmake&logoColor=white)

**ML**&nbsp;
![PyTorch](https://img.shields.io/badge/PyTorch-EE4C2C?logo=pytorch&logoColor=white)
![Hugging Face](https://img.shields.io/badge/Transformers-FFD21E?logo=huggingface&logoColor=black)
![LightGBM](https://img.shields.io/badge/LightGBM-2E7D32)
![OpenCV](https://img.shields.io/badge/OpenCV-5C3EE8?logo=opencv&logoColor=white)
![YOLOv8](https://img.shields.io/badge/YOLOv8-111F68)
![scikit-learn](https://img.shields.io/badge/scikit--learn-F7931E?logo=scikitlearn&logoColor=white)

**Web & backend**&nbsp;
![Next.js](https://img.shields.io/badge/Next.js-000000?logo=nextdotjs&logoColor=white)
![React](https://img.shields.io/badge/React-20232A?logo=react&logoColor=61DAFB)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?logo=fastapi&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white)
![Strapi](https://img.shields.io/badge/Strapi%205-4945FF?logo=strapi&logoColor=white)
![Jetpack Compose](https://img.shields.io/badge/Jetpack%20Compose-4285F4?logo=jetpackcompose&logoColor=white)

**Infrastructure & quality**&nbsp;
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub%20Actions-2088FF?logo=githubactions&logoColor=white)
![Google Cloud](https://img.shields.io/badge/Cloud%20Run-4285F4?logo=googlecloud&logoColor=white)
![Vercel](https://img.shields.io/badge/Vercel-000000?logo=vercel&logoColor=white)
![Playwright](https://img.shields.io/badge/Playwright-2EAD33?logo=playwright&logoColor=white)
![pytest](https://img.shields.io/badge/pytest-0A9EDC?logo=pytest&logoColor=white)

## Experience

- **IIT Bombay**: research intern as an IASc–INSA–NASI Summer Research Fellow (Jun – Jul 2026). Built the Traffic Impedance System.
- **Indian Institute of Space Science & Technology**: research intern, agent-based modelling (Jun – Jul 2025). NetLogo models on GIS data.
- **Training & Placement Cell, Faculty of Technology, University of Delhi**: web developer, team (2026). Built and deployed the official site on Google Cloud.
- **Rebuilt Pixel**: founder. An AI & tech services studio offering AI solutions, web and app development, data & ML, and cloud/DevOps.

## Recognition

- **IASc–INSA–NASI Summer Research Fellow 2026**
- **International Space Games 2026** (HSE University, Russia): Team India researcher; space life-support research at Earth Laboratory, IIT Roorkee
- **Smart India Hackathon 2024**: National Grand Finale finalist (DTC bus-scheduling prototype)
- **Amazon ML Challenge**: rank 1906 in 2026, top 5% in 2025
- **Cloudflare Hackathon** winner · **1st**, Kirori Mal College Hackathon 2025 · **3rd**, IIIT Delhi Tech Crisis 2025
- Finalist: India Innovates 2026 · GfG Hack for Viksit Bharat 2026
- **IEEE Student Chapter Vice Chair**, Faculty of Technology, University of Delhi

<details>
<summary><b>More projects</b></summary>

<br>

- **FoodOS** (Hacknite, team of 4): perishable-inventory decision system driven by one objective function. [code](https://github.com/NISHANT-GUPTA1/FoodOS)
- **Parametric3D**: synthetic 3D dataset generator (twist, bend and taper deformations; RGB, mask and depth renders). [site](https://ronitjaiswal1.github.io/3d_synthetic_dataset/)
- **CORE physiotherapy platform** (client): bookings with `SELECT … FOR UPDATE` slot locking and HMAC-verified payment webhooks.
- **Drishti Edge** (contributor): on-device retail analytics from store cameras.

</details>

<br>

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Ronitjaiswal1/Ronitjaiswal1/output/snake-dark.svg">
  <img alt="Contribution graph being eaten by a snake, regenerated daily" src="https://raw.githubusercontent.com/Ronitjaiswal1/Ronitjaiswal1/output/snake-light.svg" width="100%">
</picture>

<p align="center"><sub>Full write-ups, filters and more at <a href="https://ronitjaiswal1.github.io/">ronitjaiswal1.github.io</a></sub></p>
