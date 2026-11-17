# Hi, I'm Danilo 👋

Computer Science student at **UFSCar** (expected 2028). I started in Electrical Engineering at **EESC-USP** (2022–2024) before transferring to Computer Science. I like building software that solves real problems and I enjoy working across areas: back-end, data, systems and AI. Recent work ranges from a telemetry tool my racing team uses to a real-time auction platform built in 8 hours.

## What I do

- **Software and back-end:** Python, Django, PostgreSQL and Docker, C, C++, C# and Java, with automated tests and CI.
- **Data and telemetry:** nearly 3 years in Formula SAE. I was part of **EESC-USP Formula SAE**, where I led the electronics and data acquisition subsystem, and today I build telemetry software at **Fórmula Route UFSCar**.
- **Building with AI:** I develop with LLMs (Claude, Gemini) every day, using shared context files for coding agents and automated tests to check what they generate.
- **Community and leadership:** Director of Content at **SECOMP UFSCar** (Computing Week).

## Featured projects

### [Katchau: real-time online auction](https://github.com/Gustag16/Hackathon-CatiJr) · 🥈 2nd place, CATI Cloud Labs Hackathon

A live auction platform built by a team of 3 in 8 hours and deployed on a VM. I owned the whole back-end.

- Django REST Framework, Django Channels (WebSocket), PostgreSQL, Redis and Docker Compose
- Concurrent bids without inconsistencies: row locks, idempotency keys and events broadcast only after commit, checked with a 50-simultaneous-bid stress test
- A worker that opens and closes auctions on time and survives restarts
- Team workflow with a shared API contract and an `AGENTS.md` file as common context for the team and its AI assistants

### [Route Telemetry Converter](https://github.com/DaniloSelliJunior/Route-Telemetry-Converter)

A Python desktop tool that turns binary logs from our ESP32 datalogger into **MoTeC i2 (.ld)** and **CSV** files. It made MoTeC usable for the team and cut hours of manual CSV work to 5–8 seconds per endurance log.

- Robust parser: resync after corrupted data, timestamp rollover, fixed-rate resampling and a data quality report
- KPI engine with session comparison and automated HTML/PDF reports
- Automated tests with **pytest** and CI on **GitHub Actions**
- **In progress:** a database of sessions and reports that AI agents can query for the team

Built with the help of AI assistants for code, tests and documentation, reviewed and tested by me.

### [Industrial defect detection (MVTec AD)](https://github.com/vtorlima/industrial-defect-detection)

Image processing course project, in a pair. Anomaly detection and localization on industrial images with classical computer vision, hypothesis-driven EDA and stratified cross-validation. Pixel AUROC went from 0.83 to 0.90 on the development set. *(In progress.)*

### [warehouse-fifo-db](https://github.com/DaniloSelliJunior/warehouse-fifo-db)

**PostgreSQL** database for warehouse addressing and stock control, with FIFO output and expiry date handling (academic group project).

## Currently learning

- Back-end development: REST APIs, authentication and testing
- Cloud computing
- AI agents applied to telemetry data

<!-- Uncomment when the repo exists and runs:
### In progress: Telemetry Sessions API
FastAPI + PostgreSQL + Docker, built on top of the Route Telemetry Converter parser.
-->

## Tech

![Python](https://img.shields.io/badge/Python-000?style=for-the-badge&logo=python)
![Django](https://img.shields.io/badge/Django-000?style=for-the-badge&logo=django)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-000?style=for-the-badge&logo=postgresql)
![Docker](https://img.shields.io/badge/Docker-000?style=for-the-badge&logo=docker)
![C](https://img.shields.io/badge/C-000?style=for-the-badge&logo=c)
![C++](https://img.shields.io/badge/C++-000?style=for-the-badge&logo=cplusplus)
![Java](https://img.shields.io/badge/Java-000?style=for-the-badge&logo=openjdk)
![NumPy](https://img.shields.io/badge/NumPy-000?style=for-the-badge&logo=numpy)
![pandas](https://img.shields.io/badge/pandas-000?style=for-the-badge&logo=pandas)
![scikit-learn](https://img.shields.io/badge/scikit--learn-000?style=for-the-badge&logo=scikitlearn)
![OpenCV](https://img.shields.io/badge/OpenCV-000?style=for-the-badge&logo=opencv)
![Linux](https://img.shields.io/badge/Linux-000?style=for-the-badge&logo=linux)
![Git](https://img.shields.io/badge/Git-000?style=for-the-badge&logo=git)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-000?style=for-the-badge&logo=githubactions)

## Contact

[LinkedIn](https://www.linkedin.com/in/danilo-selli-1006aa38b) · [djovanosellijr@gmail.com](mailto:djovanosellijr@gmail.com)
