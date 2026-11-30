# Hi, I'm Ayush Patwari

### Computer Science @ Georgia Tech | Software Engineering, Systems & Architecture

I build software across **backend services, data-driven applications, and embedded systems**. I'm pursuing a B.S. in Computer Science at Georgia Tech, concentrating in **Systems & Architecture and Artificial Intelligence**.

My work spans API and database design, firmware and hardware interfaces, and applications that turn data into useful workflows. I'm especially interested in how software components fit together: clear interfaces, separation of concerns, runtime performance, and debugging through telemetry. Robotics and autonomy are also part of my background, alongside experience in web applications, avionics, and software tooling.

[![LinkedIn](https://img.shields.io/badge/LinkedIn-ayushpatwari-0A66C2?style=flat&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/ayushpatwari/)
[![Email](https://img.shields.io/badge/Email-ayushvpatwari%40gmail.com-B3A369?style=flat)](mailto:ayushvpatwari@gmail.com)

## Experience

- **Avionics Engineer, Yellow Jacket Space Program** — Developing embedded C firmware and peripheral drivers for STM32 avionics, including sensor acquisition, an IMU driver, and onboard SD-card logging.
- **Software Engineering Intern, Good Agriculture** — Developed **15 FastAPI endpoints** with SQL CRUD operations and QuickBooks integration. Designed the initial database schema and APIs for prospective-customer forms, implemented Alembic migrations and validation, and overhauled **16 Dash frontend pages**.
- **Undergraduate Researcher, Georgia Tech LIDAR Lab** — Collecting manipulation videos and training world action models for long-horizon, ambidextrous humanoid manipulation through the World Action Models VIP.
- **Software Engineering Intern (Robotics), System Technology Works** — Built Python control software integrating servos and sensors, designed dynamic self-balancing behavior, and prototyped YOLOv8 perception and LLM-powered voice interaction.
- **Founding Software Engineering Intern, Code Comprehend** — Evaluated parsers and static-analysis approaches for an AI-assisted legacy-code comprehension platform.

Previously, I served as **Robot Programming Lead and Engineering Lead** for [FRC Team 1683, the Techno Titans](https://github.com/TechnoTitans), integrating software with mechanical and electrical systems.

## Selected Engineering Work

### [RaySense](https://github.com/ayushpatwari/RaySense)
**C++20 · SFML · CMake · GoogleTest**

A C++20 simulation engine that turns virtual 360° LiDAR scans into noisy point clouds, obstacle clusters, and an occupancy map. An interactive SFML environment lets users drive a vehicle through a 2D world and compare known obstacles with the map built from sensor measurements.

The architecture separates geometry, scan generation, clustering, mapping, and rendering, with algorithms shared through a core library used by both the application and tests. Implements nearest-hit ray casting, adaptive scan-order clustering, and DDA grid traversal with bounded occupancy evidence.

### BAM Flight-Data Logging System
**Embedded C · STM32 · FatFs · SPI**

Developed embedded C firmware for the Yellow Jacket Space Program's BAM avionics board, integrating SD-card logging to record flight data at **200 Hz**. The work connects sensor acquisition with onboard storage using STM32 hardware interfaces, SPI, and FatFs.

Implemented batched buffering to accumulate samples before writing them to storage, reducing write frequency and the impact of storage operations on the main loop. This work combines peripheral integration, data handling, and attention to timing constraints in an embedded system, alongside my broader avionics work on sensor drivers and hardware interfaces.

### [TitanScouting](https://github.com/TechnoTitans/TitanScouting2025)
**Java · Android · Room · LiveData · PostgreSQL**

Co-led development of a Java-based Android scouting application that turns competition observations into data for team evaluation and match strategy. Built workflows spanning **1,200+ competition matches**, covering autonomous and driver-controlled data collection, match review, and QR-based data transfer.

The application uses a three-tier architecture separating the user interface, application logic, and database access, with Room and LiveData supporting Android data workflows and PostgreSQL included in the data stack. My contributions connected data-entry screens, persistence, and review functionality into a workflow scouts could use during competition, with clear boundaries between presentation and data handling.

### [TitanWare](https://github.com/TechnoTitans/TitanWare2026)
**Java · WPILib · PhotonVision · AdvantageKit**

Led development and integration of Java competition robot software across subsystem control, autonomous routines, vision, and simulation. The system coordinates motors, sensors, and cameras for autonomous and driver-controlled operation, including odometry, vision-based localization, target tracking, and trajectory following.

The architecture uses modular subsystem boundaries and real/simulated hardware interfaces to support development across robot hardware and simulation. Instrumented the software with **50–250 Hz telemetry** and used log-based debugging to diagnose runtime and autonomous behavior. As Robot Programming Lead and Engineering Lead, I also coordinated software integration with mechanical and electrical systems and supported competition tuning.

[2026 implementation](https://github.com/TechnoTitans/TitanWare2026)

### More Projects

- **[Directed Graph Generator](https://github.com/ayushpatwari/Directed-Graph-Generator)** — Python library for constructing, visualizing, and analyzing directed graphs, including connectivity and Eulerian path properties.
- **[Free Body Diagram Generator](https://github.com/ayushpatwari/Free-Body-Diagram-Generator)** — Python library for visualizing forces and calculating vector components, net force, and acceleration.
- **[Robotle](https://github.com/ayushpatwari/Robotle)** — An FRC-themed daily puzzle in development with React and TypeScript.
- **[MoSimulator Mod](https://github.com/ayushpatwari/MoSimulator-Public-1683Kaito)** — Unity/C# simulation work covering robot behavior, scoring-state transitions, automatic alignment, and physics tuning.

## Technical Toolkit

| Area | Technologies & Experience |
| --- | --- |
| Languages | C, C++, Python, Java, SQL, C#, TypeScript |
| Backend & applications | FastAPI, Dash, React, Android, REST APIs, data validation, third-party integrations |
| Databases | PostgreSQL, MySQL, Room, schema design, Alembic migrations |
| Systems & embedded | Linux, STM32, SPI, FatFs, peripheral drivers, sensor acquisition, batched buffering |
| Engineering tools | Git, STM32CubeIDE, telemetry, log-based debugging, NumPy |
| Robotics & simulation | WPILib, PhotonVision, AdvantageKit, Unity, odometry, localization, trajectory following |

**AWS certifications:** Solutions Architect – Associate · AI Practitioner · Cloud Practitioner
