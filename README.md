# Hi, I'm Danilo 👋

Computer Science student at **UFSCar** (expected 2028). I started in Electrical Engineering at **EESC-USP** (2022–2024) before transferring to Computer Science. I like building software that solves real problems and I enjoy working across areas: data, AI, back-end and embedded systems. Recent work ranges from a telemetry data pipeline my racing team uses to a real-time auction platform built in 8 hours.

## What I do

- **Data and telemetry:** nearly 3 years in Formula SAE. I was part of **EESC-USP Formula SAE**, where I led the electronics and data acquisition subsystem, and today I build telemetry software at **Fórmula Route UFSCar**.
- **Back-end:** REST APIs in Python with Django REST Framework, PostgreSQL and Docker, with automated tests and CI. I also program in C, C++ and Java.
- **Building with AI:** I develop with LLMs (Claude, Gemini) every day, using shared context files to orchestrate coding agents and automated tests to check what they generate.
- **Community and leadership:** Director of Content at **SECOMP UFSCar** (Computing Week).

## Featured projects

### [Route Telemetry Converter](https://github.com/DaniloSelliJunior/Route-Telemetry-Converter)

A Python data pipeline, packaged as a desktop tool, that turns binary logs from our ESP32 datalogger into **MoTeC i2 (.ld)** and **CSV** files. It replaced a manual workflow (CSVs opened by hand, ad-hoc scripts and incomplete plots) and processes an endurance log in 5–8 seconds, so the team can finally use MoTeC.

- Robust parser: resync after corrupted data, timestamp rollover, fixed-rate resampling and a data quality report
- KPI engine with session comparison and automated HTML/PDF reports
- Automated tests with **pytest** and CI on **GitHub Actions**
- **In progress:** a PostgreSQL database (Supabase) with the sessions and KPIs, to be queried by an AI agent

Built with the help of AI assistants for code, tests and documentation, reviewed and tested by me.

### [Katchau: real-time online auction](https://github.com/Gustag16/Hackathon-CatiJr) · 🥈 2nd place, Hackathon CATI Jr. + Cloud Labs

A live auction platform built by a team of 3 in 8 hours and deployed on a VM. I was responsible for the back-end and for orchestrating the team's AI agents.

- Django REST Framework, Django Channels (WebSocket), PostgreSQL, Redis and Docker Compose
- Concurrent bids without inconsistencies: row locks, idempotency keys and events broadcast only after commit, checked with a 50-simultaneous-bid stress test
- A worker that opens and closes auctions on time and survives restarts
- API contract written up front and an `AGENTS.md` file as shared context for the team's agents (Claude and Gemini)

### [pico-ecu-bench](https://github.com/DaniloSelliJunior/pico-ecu-bench)

A bench engine control unit (ECU) for a single-cylinder 4-stroke engine, in **MicroPython** on the **Raspberry Pi Pico**. The engine is simulated on the board, while the pedal, electronic throttle, ignition and injection pulses run on real hardware (computer architecture course project).

- Injection and ignition maps (RPM × throttle) with bilinear interpolation, closed-loop lambda correction, idle PI control, rev limiter and fuel cut on deceleration
- Timer interrupt every 5 ms with deferred processing and multi-rate tasks (200, 100, 50, 10 and 4 Hz)
- CSV telemetry over USB serial, with scripts to capture and plot on the PC

### [warehouse-fifo-db](https://github.com/DaniloSelliJunior/warehouse-fifo-db)

**PostgreSQL** database for warehouse addressing and stock control, with FIFO output and expiry date handling (academic group project). I implemented the database and the FIFO output rules in **PL/pgSQL**.

### Other

- [Industrial defect detection (MVTec AD)](https://github.com/vtorlima/industrial-defect-detection): image processing course project, in a pair. Classical computer vision with stratified cross-validation; pixel AUROC from 0.83 to 0.90 on the development set *(in progress)*.
- [competitive-programming](https://github.com/DaniloSelliJunior/competitive-programming): C++ solutions from Codeforces (weekly M@U sessions at UFSCar). Solutions from the Algorithm Design and Analysis course (beecrowd) are coming soon.

## Currently learning

- AI agents: LLM tool calling and text-to-SQL, starting with [route-telemetry-agent](https://github.com/DaniloSelliJunior/route-telemetry-agent)
- Machine learning fundamentals and model evaluation
- Cloud computing

## Tech

![Python](https://img.shields.io/badge/Python-000?style=for-the-badge&logo=python)
![Django](https://img.shields.io/badge/Django-000?style=for-the-badge&logo=django)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-000?style=for-the-badge&logo=postgresql)
![Docker](https://img.shields.io/badge/Docker-000?style=for-the-badge&logo=docker)
![C](https://img.shields.io/badge/C-000?style=for-the-badge&logo=c)
![C++](https://img.shields.io/badge/C++-000?style=for-the-badge&logo=cplusplus)
![Java](https://img.shields.io/badge/Java-000?style=for-the-badge&logo=openjdk)
![MicroPython](https://img.shields.io/badge/MicroPython-000?style=for-the-badge&logo=micropython)
![NumPy](https://img.shields.io/badge/NumPy-000?style=for-the-badge&logo=numpy)
![pandas](https://img.shields.io/badge/pandas-000?style=for-the-badge&logo=pandas)
![scikit-learn](https://img.shields.io/badge/scikit--learn-000?style=for-the-badge&logo=scikitlearn)
![OpenCV](https://img.shields.io/badge/OpenCV-000?style=for-the-badge&logo=opencv)
![Linux](https://img.shields.io/badge/Linux-000?style=for-the-badge&logo=linux)
![Git](https://img.shields.io/badge/Git-000?style=for-the-badge&logo=git)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-000?style=for-the-badge&logo=githubactions)

## Contact

[LinkedIn](https://www.linkedin.com/in/danilo-selli-1006aa38b) · [djovanosellijr@gmail.com](mailto:djovanosellijr@gmail.com)
