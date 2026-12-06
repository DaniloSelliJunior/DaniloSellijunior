<div align="center">

<img src="assets/header.svg" width="100%" alt="Hi, I'm Danilo" />

<a href="https://git.io/typing-svg">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=21&duration=3000&pause=800&color=C9D1D9&center=true&vCenter=true&width=640&lines=Software+%26+Data+Engineering+%40+F%C3%B3rmula+Route;Python+%C2%B7+SQL+%C2%B7+C%2B%2B;Telemetry%2C+data+pipelines+and+embedded+systems;Building+with+AI+agents+every+day" alt="Typing SVG" />
</a>

<br/>

<a href="https://www.linkedin.com/in/danilo-selli-1006aa38b"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" /></a>
<a href="mailto:djovanosellijr@gmail.com"><img src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white" /></a>

</div>

Computer Science student at **UFSCar** (expected 2028). I started in Electrical Engineering at **EESC-USP** (2022–2024) before transferring to Computer Science. I like building software that solves real problems and I enjoy working across areas: data, AI, back-end and embedded systems. Recent work ranges from a telemetry data pipeline my racing team uses to a real-time auction platform built in 8 hours.

## 🧭 What I do

- 🏎️ **Data and telemetry:** nearly 3 years in Formula SAE. I was part of **EESC-USP Formula SAE**, where I led the electronics and data acquisition subsystem, and today I build telemetry software at **Fórmula Route UFSCar**.
- ⚙️ **Back-end:** REST APIs in Python with Django REST Framework, PostgreSQL and Docker, with automated tests and CI. I also program in C, C++ and Java.
- 🤖 **Building with AI:** I develop with LLMs (Claude, Gemini) every day, using shared context files to orchestrate coding agents and automated tests to check what they generate.
- 🎤 **Community and leadership:** Director of Content at **SECOMP UFSCar** (Computing Week).

<div align="center">
  <img src="assets/eesc-usp-formula-sae.png" height="210" alt="EESC-USP Formula SAE car on track" />
  <img src="assets/formula-route-ufscar.png" height="210" alt="Fórmula Route UFSCar car on track" />
  <br/>
  <sub><b>EESC-USP Formula SAE</b> (Head of Electronics & Data Acquisition) &nbsp;·&nbsp; <b>Fórmula Route UFSCar</b> (Software & Data Engineering)</sub>
</div>

## 🛠️ Tech

<div align="center">
  <img src="https://skillicons.dev/icons?i=python,django,postgres,docker,redis,c,cpp,java,linux,git,githubactions,sklearn,opencv,raspberrypi&perline=14" />
  <br/><br/>
  <img src="https://img.shields.io/badge/MicroPython-2B2728?style=flat-square&logo=micropython&logoColor=white" />
  <img src="https://img.shields.io/badge/NumPy-013243?style=flat-square&logo=numpy&logoColor=white" />
  <img src="https://img.shields.io/badge/pandas-150458?style=flat-square&logo=pandas&logoColor=white" />
  <img src="https://img.shields.io/badge/pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white" />
</div>

## 🚀 Featured projects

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

<details>
<summary><b>Other projects</b></summary>
<br/>

- [Industrial defect detection (MVTec AD)](https://github.com/vtorlima/industrial-defect-detection): image processing course project, in a pair. Classical computer vision with stratified cross-validation; pixel AUROC from 0.83 to 0.90 on the development set *(in progress)*.
- [competitive-programming](https://github.com/DaniloSelliJunior/competitive-programming): C++ solutions from Codeforces (weekly M@U sessions at UFSCar). Solutions from the Algorithm Design and Analysis course (beecrowd) are coming soon.

</details>

## 🌱 Currently learning

- AI agents: LLM tool calling and text-to-SQL, starting with [route-telemetry-agent](https://github.com/DaniloSelliJunior/route-telemetry-agent)
- Machine learning fundamentals and model evaluation
- Cloud computing

<img src="assets/footer.svg" width="100%" alt="race car crossing the finish line" />
