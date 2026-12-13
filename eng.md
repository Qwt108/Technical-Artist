# 🖥️ AI Data Center Empire — A hardcore Roblox simulation sandbox

A next-generation Roblox realistic simulation management game that emphasizes **"ultimate freedom, realistic electrical wiring and hardware engineering"**. The game rejects simplified one-click automation; from configuring fuse-less switches in an empty electrical box and point-to-point physical wiring, to assembling NVIDIA H100 servers, configuring custom water cooling systems, and managing the AI ​​R&D team's tax affairs, everything is built by the player.

---

## ✨ Core Features

* **⚡ Ultimate Custom Breaker Panel & Wiring System**

* Start with a completely empty DIN rail switch box, freely install **standard fuse-less switches (MCBs)** and **residual current circuit breakers (ELCBs)**.

* Manually connect the live, neutral, and ground wires; incorrect connections will trigger a short circuit spark, overload will cause an overload trip, and only a correctly configured ELCB circuit can protect expensive hardware from burnout in case of water cooling system leaks.

* **🔧 Full Range of Real-World Hardware & Custom Loop Liquid Cooling**

* Covers consumer-grade to data center-grade hardware: **Intel Xeon / AMD EPYC**, **DDR5 ECC Memory**, **NVIDIA RTX 4090 / A100 / H100 / B200**, **CRPS 1+1 Redundant Power Supply (PSU)**.

* Supports air cooling, AIO (All-in-One) liquid cooling, and highly customizable **open-type liquid cooling** (manual connection of pump, water block, and radiator).

* The server defaults to no display; you must pull back the maintenance monitor and manually connect the power cord and HDMI cable to boot the system.

* **🧵 Physical Cabling and ISP Network Infrastructure (Physics-Based Cable Management)**

* Utilizes `RopeConstraint` suspension cables with gravity-based physical cabling and segmented cable clips for secure mounting.

* Fiber optic network must be ordered from the telecom provider for the virtual computer. The data center only gains external bandwidth after the logistics delivers the network receiver and the fiber optic cables are connected.

* **🧠 Real-World AI Model Development and Corporate Taxation (AI R&D, Database & Taxation)**

* Builds a storage array database, recruits a team of AI algorithm engineers and data scientists, consumes H100 computing power to train models, and generates revenue through API provision.

* Built-in real-world industrial electricity billing, employee payroll, and corporate tax systems; late payments will result in fines or asset seizure.

* **🤝 Up to 9 players can connect and collaborate, with access control (9-Player Co-op)**

* Each server supports 9 independent data center blocks, with a detailed whitelist of permissions (visitors/electricians/partners), allowing for collaborative tasks such as wiring, hardware setup, and protection against malicious attacks.

---

## 📂 Project Structure

This project uses **[Rojo](https://rojo.space)** for standardized Luau module development and version control:

```text

├── default.project.json # Rojo project mapping configuration file

├── src/

│ ├── shared/

│ │ └── Catalog.luau # Database of all hardware specifications, power consumption, computing power, and electrical components

│ ├── server/

│ │ ├── Main.server.luau # Server-side main entry point and RemoteEvent network authentication

│ │ ├── Core/

│ │ │ ├── Simulation.luau # Core simulation engine (circuit graph tracing, heat dissipation, AI training, and tax settlement)

│ │ │ └── SaveStore.luau # Player server room and persistent asset storage system

│ │ └── Services/

│ │ └── PlotService.luau # 9-player server room block allocation and collaborative permission control service

│ └── client/

│ └── Main.client.luau # Client physical cable preview, hardware assembly interaction and UI control

└── tests/

├── run.luau # Luau core logic unit test script

└── smoke.py # Automated smoke test script (Smoke Test)

```

---

## 🚀 Quick Start and Local Development

### 1. Environment Requirements

* [Roblox] [Studio](https://roblox.com)

* [Rojo](https://rojo.space) (Recommended v7.4+)

* Python 3.10+ (For automated testing)

### 2. Enabling Rojo Synchronization

Open a terminal in the project root directory and start the local server:

```bash
rojo serve default.project.json

``` Then open Roblox Studio and click **Plugins -> Rojo -> Connect** to instantly synchronize the code in `src/`.

### 3. Performing Automated Testing The project includes a built-in smoke test script to ensure the core modules (`Catalog`, `Simulation`, `PlotService`) function correctly:

```bash python tests/smoke.py

```

---

## 🛠️ Tech Stack

* **Language**: Luau (Strict Type Checking)

* **Synchronization and Building Tools**: Rojo

* **Rendering and Physics**: Roblox Future Lighting, PBR SurfaceAppearance, RopeConstraint Physics System
