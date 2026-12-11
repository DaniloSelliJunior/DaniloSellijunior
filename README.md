<div align="center">

<img src="assets/banner.svg" width="100%" alt="Hi, I'm Danilo" />

<a href="https://git.io/typing-svg">
  <img src="https://readme-typing-svg.demolab.com?font=Fira+Code&weight=500&size=21&duration=3000&pause=800&color=C9D1D9&center=true&vCenter=true&width=640&lines=Back-end+with+Python%2C+Django+REST+and+PostgreSQL;Data+pipelines%2C+ETL+and+automated+reports;SQL+%C2%B7+Docker+%C2%B7+CI+%C2%B7+automated+testing;Building+with+AI+agents" alt="Typing SVG" />
</a>

<br/>

<a href="https://www.linkedin.com/in/danilo-selli-1006aa38b"><img src="https://img.shields.io/badge/LinkedIn-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white" /></a>
<a href="mailto:djovanosellijr@gmail.com"><img src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white" /></a>

</div>

Computer Science student at **UFSCar** (expected 2028). I started in Electrical Engineering at **EESC-USP** (2022–2024) before transferring to Computer Science. I like building software that solves real problems and I enjoy working across areas: data, AI and back-end. Recent work ranges from a telemetry data pipeline my racing team uses to a real-time auction platform built in 8 hours.

## 🧭 What I do

- ⚙️ **Back-end:** REST APIs in Python with Django REST Framework, PostgreSQL and Docker, with automated tests and CI. I also program in C, C++ and Java.
- 📊 **Data engineering:** pipelines that parse, validate and resample raw binary data, with KPI engines and automated HTML/PDF reports, plus PostgreSQL databases with business rules in PL/pgSQL. My telemetry pipeline is used by my Formula SAE team.
- 🤖 **Building with AI:** I develop with LLMs (Claude, Gemini) every day, using shared context files to orchestrate coding agents and automated tests to check what they generate.
- 🏎️ **Formula SAE:** nearly 3 years in student racing teams. At **EESC-USP Formula SAE** I led the electronics and data acquisition subsystem (4th place overall at Formula SAE Brasil 2023), and today I build software and data tools at **Fórmula Route UFSCar**, supporting nearly every subsystem of the car.
- 🎤 **Community and leadership:** Director of Content at **SECOMP UFSCar** (Computing Week).

## 🛠️ Tech

<div align="center">
  <img src="https://skillicons.dev/icons?i=python,django,postgres,docker,redis,c,cpp,java,linux,git,githubactions,opencv&perline=12" />
  <br/><br/>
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

### [Salvaí](https://github.com/DaniloSelliJunior/salvai) · 🚧 in progress

A study app for university students: you upload your course files (schedule, syllabus, slides, problem sets, past exams) and the app organizes everything by semester and course. Nothing is saved without the student confirming it. The AI features (class and exam calendar, grade calculator, clickable topic map, Q&A that cites file and page) come in the next stages.

- Stage 1 of 10 is done: create semesters and courses, upload PDFs and images, and open them again after a restart
- TypeScript, Next.js, Tailwind CSS, SQLite with Drizzle ORM and Vitest; the AI provider sits behind my own interface so it can be swapped
- Full spec (user stories, screens, data model, UML and stages) written up front in `AGENTS.md`, the same way I coordinate coding agents on other projects

<details>
<summary><b>Other projects</b></summary>
<br/>

- [Industrial defect detection (MVTec AD)](https://github.com/vtorlima/industrial-defect-detection): image processing course project, in a pair. Classical computer vision with stratified cross-validation; pixel AUROC from 0.83 to 0.90 on the development set *(in progress)*.
- [competitive-programming](https://github.com/DaniloSelliJunior/competitive-programming): C++ solutions from Codeforces (weekly M@U sessions at UFSCar). Solutions from the Algorithm Design and Analysis course (beecrowd) are coming soon.
- [pico-ecu-bench](https://github.com/DaniloSelliJunior/pico-ecu-bench): bench engine control unit (ECU) in MicroPython on a Raspberry Pi Pico, with a simulated engine and real-time multi-rate control loops (computer architecture course project).

</details>

## 🌱 Currently learning

- AI agents: LLM tool calling and text-to-SQL, starting with [route-telemetry-agent](https://github.com/DaniloSelliJunior/route-telemetry-agent)
- Machine learning fundamentals and model evaluation
- Cloud computing
