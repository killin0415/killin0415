<h1 align="center">嗨,我是 Tzu-Min Liao(廖子閔)👋</h1>

<p align="center">
  <a href="mailto:f74124765@gs.ncku.edu.tw"><img src="https://img.shields.io/badge/Email-f74124765%40gs.ncku.edu.tw-d14836?style=flat-square&logo=gmail&logoColor=white"></a>
  <a href="https://github.com/killin0415"><img src="https://img.shields.io/github/followers/killin0415?style=flat-square&label=Follow"></a>
  <img src="https://img.shields.io/badge/台南-台灣-1f6feb?style=flat-square&logo=googlemaps&logoColor=white">
</p>

> 國立成功大學資工系大學部(特殊選才入學,排名 3,預計 2027 年 6 月畢業)。
> 主攻**高併發分散式系統**、**非阻塞反應式後端**、與 **AI 整合平台** — 通常一端 Kotlin + Spring Boot,另一端 Python。

---

### 🧭 目前專注的方向

- **系統架構與後端**:Reactive Pipeline(Spring WebFlux + Virtual Threads)、事件驅動訊息(Kafka / RabbitMQ)、儲存層(PostgreSQL、TimescaleDB、Elasticsearch、Redis)。
- **AI 整合**:Hybrid Search(BM25 + 向量)、Multi-Agent System + RAG、LLM 內容生成(Gemini、Ollama)。
- **全端交付**:原生 Android(Jetpack Compose)、React 19 / TypeScript 前端、自架 k3s + GitHub Actions CI/CD。

---

### 🛠 技術棧

**語言** — Kotlin · Python · Java · C / C++
**框架** — Spring Boot · Ktor · Django · FastAPI · Android SDK · KMP · React
**資料層** — PostgreSQL · TimescaleDB · Elasticsearch · Redis
**基礎設施** — Kubernetes(k3s)· Kafka · RabbitMQ · gRPC · Docker · Linux · Git

---

### 🚀 主要專案

#### 🏛 [memoir](https://github.com/killin0415/memoir) — 外國旅客文化體驗平台 *(預計 2026/06)*
> `Kotlin` · `Spring Boot` · `Jetpack Compose` · `Python` · `Gemini API` · `PostgreSQL` · `Redis` · `Kubernetes`

多端平台(Android / Kiosk Web / Admin CMS),重新設計外國旅客理解台灣文化的方式 — 台南試點。核心是故事導向的 **「Suggested Shot / Why Special / Memory Prompt」Heritage Exploration Mission**、抵達古蹟的 geofence 觸發、以及由 Gemini(Ollama fallback)生成的旅程敘事。部署於自架 k3s 叢集,搭配 Prometheus + Grafana + Loki + GlitchTip 的觀測棧。

#### 🚦 [smart-traffic-system](https://github.com/killin0415/smart-traffic-system) — Multi-Agent 智慧交通導航與對話平台 *(預計 2026/06)*
> `Spring Boot` · `Kafka` · `TimescaleDB` · `Redis` · `gRPC` · `YOLO` · `MAS`

事件驅動的 Multi-Agent System,結合 **YOLO CCTV 視覺** 與 **RAG**,提供即時車流預測與可解釋的路線推薦。Kafka 串流管線將 YOLO 偵測事件寫入 TimescaleDB,支援毫秒級 LLM 查詢;gRPC + Redis 分散式鎖避免壅塞高峰時的重複路徑運算。

#### 🔬 [KSBSearch](https://github.com/killin0415/KSBSearch) — HybridSearch-ES(NCHC 實習原型)*(2025/07 – 2025/08)*
> `Kotlin` · `Spring Boot 3 (WebFlux)` · `Elasticsearch` · `PostgreSQL` · `Redis` · `RabbitMQ`

為 LLM 微調工作流打造的高併發分散式檢索系統 — 管理 **5,000 萬+ 筆紀錄**,P95 查詢延遲 **< 600ms**。以 WebFlux + Virtual Threads 構築非阻塞反應式後端,Elasticsearch 提供 BM25 / 向量混合檢索,並支援串流式 ZIP/TAR 壓縮、RabbitMQ 非同步任務處理。

#### 🛩 [AEPH Web Interface](https://github.com/killin0415/AEPH_frontend) — NCKU 航太系合作 *(進行中)*
> `React 19` · `TypeScript` · `Vite` · `Tailwind CSS` · `YAML`

為 **AEPH(Anisotropic Elastic Plates – Hwu)** 這套處理異向性彈性與邊界元素分析的 Matlab 舊版求解器打造現代化 Web 前端。以 YAML 驅動的動態表單引擎渲染材料屬性編輯器(彈性 / 熱 / 壓電 / 黏彈);序列化層將 UI 狀態轉成 Matlab 求解器要求的嚴格位置式文字格式。

---

### 🏆 獎項與經歷

- 🥉 **銅牌**,2023 ICPC Asia Taoyuan Regional Contest
- 🏅 **前 5 名**,g0v 公民科技獎助金 Demo Day 2021-22(學習夥伴媒合 — Django + Discord Bot)
- 📊 **157 / 743 名**,AI Cup 2022 Spring
- 👨‍🏫 **教學助理**,《Linux 系統管理與開源軟體》,NCKU(2024/09 – 2025/01)
- 🧑‍💻 **軟體工程實習生**,國家高速網路與計算中心(NCHC),2025/07 – 2025/08
- 🎯 參與 — SITCON Hackathon 2024 · 聯發科 Future Star · PAIA 冬令營助教

---

### 📊 GitHub 數據

<p align="center">
  <img src="https://github-readme-stats.vercel.app/api?username=killin0415&show_icons=true&hide_border=true&count_private=true">
  <img src="https://github-readme-stats.vercel.app/api/top-langs/?username=killin0415&layout=compact&hide_border=true&langs_count=8">
</p>

---

<sub>📫 <a href="mailto:f74124765@gs.ncku.edu.tw">f74124765@gs.ncku.edu.tw</a> · 台灣 · 台南</sub>
