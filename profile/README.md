<div align="center">
  <img src="../assets/arden-logo.png" alt="ARDEN Logo" width="72"/>
  <h1>ARDEN — AI-Driven Game Narrative Editor</h1>
  <p><strong>McMaster University · COMPSCI 4ZP6 Capstone · Team 30</strong></p>
  <p>Cathy Xu &nbsp;·&nbsp; Duzhi Wu &nbsp;·&nbsp; Moein Roghani &nbsp;·&nbsp; Xingjian Zheng</p>
  <p>
    <a href="https://arden-dev.com"><strong>🌐 arden-dev.com</strong></a>
    &nbsp;·&nbsp;
    <a href="https://youtu.be/L2KalKY0AOI"><strong>▶ Demo Video</strong></a>
  </p>
</div>

---

## Try the Application

> The app is **fully deployed** — no local setup needed.

1. Go to **[arden-dev.com](https://arden-dev.com)**
2. Click **Get Started → Create Account** and register with any email and password
3. Save your credentials — you can log back in anytime
4. Create a project and start chatting with the AI narrative assistant

---

## Demo Video

[![ARDEN Demo Video](https://img.youtube.com/vi/L2KalKY0AOI/maxresdefault.jpg)](https://youtu.be/L2KalKY0AOI)

---

## Submission Documents

| Document | Link |
|---|---|
| Software Requirements Specification (SRS) | [Group_30_SRS.pdf](https://arden-mc.github.io/docs/Group_30_SRS.pdf) |
| Design & Verification and Validation | [Group_30_Design_VnV.pdf](https://arden-mc.github.io/docs/Group_30_Design_VnV.pdf) |
| Final Reflection | [Group_30_Reflection.pdf](https://arden-mc.github.io/docs/Group_30_Reflection.pdf) |
| Capstone Poster | [ARDEN_Capstone_Poster.pdf](https://arden-mc.github.io/docs/ARDEN_Capstone_Poster.pdf) |

---

## Repositories

| Repository | Stack | Description |
|---|---|---|
| [arden-studio-web](https://github.com/ARDEN-MC/arden-studio-web) | React | Multi-panel SPA — graph editor, AI chat, lore bible, storyline inspector |
| [arden-studio-api](https://github.com/ARDEN-MC/arden-studio-api) | Python · FastAPI · LangGraph | Multi-agent AI orchestration, session management, authentication |
| [arden-studio-data-service](https://github.com/ARDEN-MC/arden-studio-data-service) | Node.js · Express · PostgreSQL | Data service — Sequelize ORM, connection pooling |
| [arden-unity](https://github.com/ARDEN-MC/arden-unity) | C# · Unity | Runtime narrative engine plugin — DAG state machine, variable store, editor tools |

---

## What ARDEN Does

ARDEN extends Microsoft's GENEVA research (IEEE CoG 2024) into a full production platform. It is the only tool that unifies AI-assisted narrative generation with a live visual graph editor in a single interface.

- Users converse naturally with an AI that directly reads, creates, and modifies narrative graphs and world-building data
- Every AI change is instantly reflected in the visual graph editor
- Narratives export as structured JSON, directly playable in Unity via the `NarrativeTool` plugin

### Multi-Agent AI Architecture

Three independent LLM instances, each with its own prompt engineering and model configuration:

```
Supervisor Agent  (ReAct + MemorySaver · GPT · temp 1.0)
   ├── delegate → Lore Bible Expert     (stateless · precontex_agent_base)
   └── delegate → Narrative Graph Expert (stateless · precontex_agent_base)
                       ↓
              read_file / edit_file / write_file
                       ↓
              PostgreSQL  (via Node.js data service)
```

**Key innovation — `EditFileTool`:** Two-phase simulate-then-apply with automatic rollback and read-back verification on every write. Zero data corruption incidents in production.

### System Architecture

```
React SPA  (arden-dev.com)
    ↕
Python / FastAPI API  ←→  LangGraph Multi-Agent System
    ↕
Node.js / Express Data Service
    ↕
PostgreSQL 17
```

All four services are containerized with Docker Compose and deployed on DigitalOcean.

---

## P0 / P1 Completion

- **P0 (MVP): 97%** — All core requirements deployed to production
- **P1 (Next Feature Set): 89%** — 8 of 9 requirements at 100%; version tracking deferred to future work

---

<div align="center">
  <sub>© 2026 ARDEN-MC &nbsp;·&nbsp; McMaster University Computer Science Undergraduate Capstone &nbsp;·&nbsp; Supervisor: Dr. Mehdi Moradi</sub>
</div>
