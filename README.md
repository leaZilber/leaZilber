<h1 align="center">Hi, I'm Lea Zilber 👋</h1>

<h3 align="center">Full-Stack Developer · Backend-focused · Building with AI agents every day</h3>

<p align="center">
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white"/>
  <img src="https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white"/>
  <img src="https://img.shields.io/badge/SQLAlchemy-D71F00?style=for-the-badge&logo=sqlalchemy&logoColor=white"/>
  <img src="https://img.shields.io/badge/MySQL-4479A1?style=for-the-badge&logo=mysql&logoColor=white"/>
  <br/>
  <img src="https://img.shields.io/badge/React-20232A?style=for-the-badge&logo=react&logoColor=61DAFB"/>
  <img src="https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white"/>
  <img src="https://img.shields.io/badge/AWS-232F3E?style=for-the-badge&logo=amazonwebservices&logoColor=white"/>
  <img src="https://img.shields.io/badge/GitHub_Actions-2088FF?style=for-the-badge&logo=githubactions&logoColor=white"/>
</p>

---

## 🏛️ Featured Project: Chevra Kadisha Management System

### 🚀 A real production system, used daily by organizations in Jerusalem and Netanya
### 🔄 Replaces a 25-year-old Microsoft Access / Visual Basic system

> 🔒 *Private repository: happy to walk through the code and architecture in an interview*

---

### ⚙️ What I built and own

#### 🧱 Backend & Architecture
- **FastAPI + SQLAlchemy + MySQL on AWS RDS**
- **Multi-tenant isolation** enforced through JWT: every route scoped to its organization
- **Alembic migrations** kept in sync across local and cloud databases

#### 📦 Legacy Data Migration
- **ETL pipelines** importing decades of records from **DOS-era DBF files** (cp862 Hebrew encoding) and **Access databases**
- **Data validation and repair**: Israeli ID checksum fixes, duplicate detection, broken-link recovery
- Tens of thousands of historical records migrated and verified

#### 🧩 Reverse Engineering & Government Reporting
- **Reverse-engineered a legacy binary file format** used for National Insurance reports
- Built the full **generate → submit → ingest** pipeline, round-trip tested against real historical files

#### 🛠️ CI/CD & Packaging
- **GitHub Actions pipeline**: every version tag builds the backend + React app into **one Windows executable**
- ⚡ **Startup time cut from ~20s to ~5s** by moving the build from PyInstaller to Nuitka

#### 🔁 Self-Updating Launcher
- Checks for new releases automatically
- **SHA-256 integrity verification** on every download
- Safe version swap on running machines

#### 🌐 Server Mode
- One office machine runs as the **server**, and every other computer connects **through the browser over the local network**

> 🤝 *Frontend (React/TypeScript, RTL) co-developed with a teammate*

---

## 🤖 RAG Project
<!-- TODO: one sentence on what it does + link to the repo -->

---

## 💡 How I Work

| | |
|---|---|
| 🎯 **Ownership** | I own features from design to production, and fix them when they break |
| 🤖 **AI-native** | I build with AI coding agents (mainly Claude) daily and teach others to use them well. I review their output like a junior's PR |
| 🔐 **Curious about security** | Networking, security, and how the internet really works |
