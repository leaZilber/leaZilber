Hi, I'm Lea Zilber 👋

Full-stack developer (~70% backend) at 5 Systems. I build production systems end to end, from database design to CI/CD and deployment, and I use AI coding agents every day.

Stack: Python · FastAPI · SQLAlchemy · Alembic · MySQL · React · TypeScript · AWS (RDS, S3, Lambda) · GitHub Actions

🏛️ Featured work: Chevra Kadisha management system

Private repository, available to walk through in an interview

A production management system for burial societies. It replaces a 25-year-old Microsoft Access / Visual Basic system and is in use at organizations in Jerusalem and Netanya.

What I built and own:

Backend: FastAPI + SQLAlchemy + MySQL on AWS RDS, with multi-tenant isolation enforced through JWT (organization-scoped data across all routers)
Legacy data migration: ETL pipelines that import decades of records from DOS-era DBF files (cp862 Hebrew encoding) and Access databases, with data validation (for example, Israeli ID checksum repair) and duplicate detection
Government reporting: reverse-engineered a legacy binary file format for National Insurance reports and built the full generate / ingest pipeline, round-trip tested against real historical files
CI/CD and packaging: a GitHub Actions pipeline that packages the backend + React build into a single Windows executable on every version tag. Moving the build from PyInstaller to Nuitka cut startup time from ~20s to ~5s
Self-updating launcher: checks for new releases, verifies downloads with SHA-256, and swaps versions safely on running machines
Server mode: one office machine acts as the server and every other computer connects through the browser over the local network
Schema management: Alembic migrations kept in sync across local and cloud databases

Frontend (React/TypeScript, RTL) co-developed with a teammate.

🤖 RAG project
<!-- TODO: one sentence on what it does + link to the repo -->
🤝 How I work
I own features from design to production, including fixing them when they break
I build with AI coding agents (mainly Claude) daily and teach others to use them well. I review their output the way I'd review a junior's PR
Interested in security, networking, and how the internet really works
