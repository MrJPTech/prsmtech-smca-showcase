<div align="center">

# 🤖 PRSMTECH SMCA

<img src="https://readme-typing-svg.herokuapp.com?font=Fira+Code&weight=500&size=22&duration=3000&pause=1000&color=EC4899&center=true&vCenter=true&width=620&height=50&lines=Social+Media+Content+Automation;7+Autonomous+AI+Agents;12-Platform+Distribution;Original+Content+at+Scale" alt="Typing SVG" />

[![Status](https://img.shields.io/badge/Status-Production-10B981?style=for-the-badge&logo=statuspage&logoColor=white)](#)
[![Language](https://img.shields.io/badge/Python-3.12%2B-3776AB?style=for-the-badge&logo=python&logoColor=white)](#)
[![Agents](https://img.shields.io/badge/Agents-Google_ADK-4285F4?style=for-the-badge&logo=google&logoColor=white)](#)
[![Model](https://img.shields.io/badge/Model-Gemini_2.5_Flash-EC4899?style=for-the-badge&logo=google&logoColor=white)](#)
[![Distribution](https://img.shields.io/badge/Distribution-12_Platforms-F59E0B?style=for-the-badge&logo=buffer&logoColor=white)](#)

<img src="https://raw.githubusercontent.com/andreasbm/readme/master/assets/lines/rainbow.png" alt="rainbow line" />

**A seven-agent content automation pipeline — monitors source feeds, generates original posts and accompanying media, and cross-posts to twelve social platforms simultaneously.**

</div>

---

## 🎯 What It Is

PRSMTECH SMCA (Social Media Content Automation) is a closed-loop content system. Seven autonomous agents handle every stage end-to-end:

**Monitor → Research → Writer → Media → Distributor → Analytics → Orchestrator.**

The pipeline ingests news and Instagram feeds, synthesizes new content (≥85% originality enforced via a local FAISS embedding check), generates accompanying imagery and video via Imagen 3 + Veo 2, and fans the result out to twelve platforms in a single posting wave through Late.dev. A Next.js dashboard at `mysocialassistant.xyz` exposes the controls.

---

<details>
<summary><b>🛠️ Built With</b></summary>

| Layer | Technology |
|-------|------------|
| Language | Python 3.12+ |
| Agent Framework | Google ADK |
| Orchestration Model | Gemini 2.5 Flash |
| Image / Video | Imagen 3 + Veo 2 |
| Originality Check | Sentence Transformers + FAISS (local) |
| Distribution | Late.dev API (12 platforms) |
| Webhooks | FastAPI |
| Queue | Redis + RQ |
| Database | Supabase (Postgres + Storage) |
| Dashboard | Next.js 16, React 19 |
| Container | Docker |

</details>

<details>
<summary><b>🧠 The 7 Agents</b></summary>

| # | Agent | Role |
|---|-------|------|
| 1 | Monitor | Watches news + Instagram source feeds |
| 2 | Research | Pulls context for candidate stories |
| 3 | Writer | Composes original posts (uniqueness-checked) |
| 4 | Media | Generates image + video assets |
| 5 | Distributor | Cross-posts to 12 platforms via Late |
| 6 | Analytics | Tracks performance per platform |
| 7 | Orchestrator | Coordinates the other six |

</details>

---

<div align="center">

**Maintained by [@MrJPTech](https://github.com/MrJPTech)** · Part of the PRSMTECH portfolio

<img src="https://capsule-render.vercel.app/api?type=waving&color=gradient&customColorList=24,30,16&height=80&section=footer" width="100%" />

</div>
