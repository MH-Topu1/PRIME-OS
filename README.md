<div align="center">

# PRIME OS

### Interactive Operating System Simulator

**Explore. Simulate. Understand how an Operating System works.**

An educational desktop simulator that brings core Operating System concepts to life through interactive algorithms, visual timelines, and step-by-step state inspection.

<br/>

![Python](https://img.shields.io/badge/Python-3.10%2B-3776AB?style=for-the-badge&logo=python&logoColor=white)
![PySide6](https://img.shields.io/badge/PySide6-Qt%20for%20Python-41CD52?style=for-the-badge&logo=qt&logoColor=white)
![SQLite](https://img.shields.io/badge/SQLite-Database-003B57?style=for-the-badge&logo=sqlite&logoColor=white)
![pytest](https://img.shields.io/badge/Testing-pytest-0A9EDC?style=for-the-badge&logo=pytest&logoColor=white)
![Git](https://img.shields.io/badge/Version%20Control-Git-F05032?style=for-the-badge&logo=git&logoColor=white)

<br/>

**A safe, user-space simulation — your actual computer processes and files remain untouched.**

</div>

---

## Table of Contents

- [Overview](#-overview)
- [Why PRIME OS](#-why-prime-os)
- [Features and Modules](#-features-and-modules)
- [Technology Stack](#-technology-stack)
- [Architecture](#-architecture)
- [Project Structure](#-project-structure)
- [Installation](#-installation)
- [Run the Application](#-run-the-application)
- [Explore the Modules](#-explore-the-modules)
- [Run Tests](#-run-tests)
- [Safety and Scope](#-safety-and-scope)
- [Development Guidelines](#-development-guidelines)

---

## 🖥️ Overview

**PRIME OS** is a desktop-based educational Operating System simulator developed with **Python 3 and PySide6**. It demonstrates how important OS mechanisms work without changing, monitoring, or controlling the host computer's real hardware, processes, or files.

The application brings together process management, CPU scheduling, memory allocation, virtual memory, deadlock avoidance, file systems, disk scheduling, security, and a simulated command-line shell in one desktop environment.

> **Project goal:** Make complex Operating System concepts easier to understand through interaction, visualization, and experimentation.

## ✨ Why PRIME OS?

- **Learn by doing:** Change inputs and observe how algorithms behave.
- **Visual explanations:** Follow process states, memory blocks, page frames, and disk-head movement.
- **Compare algorithms:** Explore how different strategies produce different results.
- **Step-by-step simulation:** Move through simulation states instead of relying only on theory.
- **Safe by design:** All OS activities are simulated in user space.
- **Modular architecture:** Core algorithms are separated from the graphical interface for easier testing and maintenance.

## 🚀 Features and Modules

| # | Module | What you can explore |
|---:|---|---|
| 01 | **System Dashboard** | Simulated system metrics, module summaries, and quick navigation |
| 02 | **Process Management** | Process Control Block (PCB), process creation, dispatching, state transitions, and termination |
| 03 | **CPU Scheduling** | FCFS, Non-preemptive SJF, Round Robin, Gantt chart, waiting time, and turnaround time |
| 04 | **Memory Management** | First-Fit, Best-Fit, Worst-Fit, allocation, deallocation, and fragmentation |
| 05 | **Virtual Memory** | FIFO and LRU page replacement, frame visualization, page hits, and page faults |
| 06 | **Deadlock Avoidance** | Banker's Algorithm, safety checking, resource matrices, and safe sequences |
| 07 | **Virtual File System** | In-memory directories and files with commands such as `mkdir`, `touch`, `ls`, and `rm` |
| 08 | **Disk Scheduling** | FCFS, SSTF, SCAN, C-SCAN, LOOK, and C-LOOK with disk-head movement visualization |
| 09 | **Protection & Security** | Simulated users, roles, groups, Unix permissions, and access control |
| 10 | **Command-Line Shell** | A terminal-like interface connected to PRIME OS simulation modules |

### Highlights

<details>
<summary><strong>CPU Scheduling</strong></summary>

- First-Come, First-Served (FCFS)
- Non-preemptive Shortest Job First (SJF)
- Round Robin (RR) with configurable time quantum
- Interactive Gantt chart and scheduling metrics

</details>

<details>
<summary><strong>Memory Management</strong></summary>

- First-Fit, Best-Fit, and Worst-Fit allocation
- Allocation and deallocation of variable-sized blocks
- Adjacent free-block coalescing
- Internal and external fragmentation analysis

</details>

<details>
<summary><strong>Virtual Memory & Page Replacement</strong></summary>

- FIFO and LRU replacement policies
- Configurable page-frame slots
- Page hit and page fault tracking
- Playback controls: Reset, Previous, Play/Pause, Next, and Speed
- Side-by-side algorithm comparison

**Included demonstration:** Reference string `7, 0, 1, 2, 0, 3, 0, 4, 2, 3, 0, 3, 2` with 3 frames.

| Algorithm | Page Faults | Page Hits | Hit Ratio |
|---|---:|---:|---:|
| FIFO | 10 | 3 | 23.1% |
| LRU | 9 | 4 | 30.8% |

</details>

<details>
<summary><strong>Deadlock Avoidance — Banker's Algorithm</strong></summary>

- Allocation, Maximum, Need, and Available data structures
- Safe-state evaluation and safe-sequence generation
- Dynamic resource-request validation
- Speculative allocation and rollback when a request is denied

</details>

<details>
<summary><strong>Virtual File System</strong></summary>

- In-memory hierarchical directory tree
- File and directory creation, navigation, reading, writing, renaming, and removal
- Host filesystem isolation

</details>

<details>
<summary><strong>Disk Scheduling</strong></summary>

- FCFS, SSTF, SCAN, C-SCAN, LOOK, and C-LOOK
- Disk-head trajectory visualization
- Total head movement and average seek metrics
- Multi-algorithm comparison

</details>

## 🧰 Technology Stack

The following tools and technologies are used or planned for the project.

| Tool / Technology | Purpose |
|---|---|
| **Python 3.10+** | Core programming language |
| **PySide6 / Qt** | Desktop graphical user interface |
| **PyQtGraph / Matplotlib** | Charts and algorithm visualizations |
| **Qt Style Sheets (QSS)** | Light and dark themes |
| **SQLite 3** | User settings and simulation history |
| **pytest** | Automated testing |
| **Git** | Version control |

<div align="center">

[![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)](https://www.python.org/)
[![Qt](https://img.shields.io/badge/Qt-41CD52?style=flat-square&logo=qt&logoColor=white)](https://www.qt.io/)
[![SQLite](https://img.shields.io/badge/SQLite-003B57?style=flat-square&logo=sqlite&logoColor=white)](https://www.sqlite.org/)
[![Matplotlib](https://img.shields.io/badge/Matplotlib-11557C?style=flat-square&logo=python&logoColor=white)](https://matplotlib.org/)
[![pytest](https://img.shields.io/badge/pytest-0A9EDC?style=flat-square&logo=pytest&logoColor=white)](https://pytest.org/)
[![Git](https://img.shields.io/badge/Git-F05032?style=flat-square&logo=git&logoColor=white)](https://git-scm.com/)

</div>

## 🏗️ Architecture

PRIME OS follows a layered architecture. The core algorithms do not depend on PySide6, keeping the simulation logic independently testable.

| Layer | Responsibility |
|---|---|
| **Presentation (`ui/`)** | Main window, pages, navigation, reusable components, and QSS themes |
| **Application (`app/`)** | Application startup, lifecycle, navigation coordination, and theme control |
| **Core (`core/`)** | OS algorithms and domain logic, independent of the GUI |
| **Simulation (`simulation/`)** | Simulation lifecycle, timeline, and state history |
| **Models & Data (`models/`, `data/`)** | Shared domain models, settings, and presets |

## 📁 Project Structure

```text
PRIME_OS/
│
├── app/                         # Application entrypoint and Qt lifecycle
│   ├── __init__.py
│   ├── main.py
│   └── application.py
│
├── ui/                          # Presentation layer
│   ├── __init__.py
│   ├── qt_compat.py
│   ├── main_window.py
│   ├── pages/
│   │   ├── __init__.py
│   │   ├── dashboard_page.py
│   │   └── module_placeholder_page.py
│   ├── components/
│   │   ├── __init__.py
│   │   ├── sidebar.py
│   │   ├── header.py
│   │   ├── navigation_item.py
│   │   └── stat_card.py
│   └── themes/
│       ├── __init__.py
│       ├── theme_manager.py
│       ├── light.qss
│       └── dark.qss
│
├── core/                        # GUI-independent OS algorithms
│   ├── process/
│   ├── scheduling/
│   ├── memory/
│   ├── page_replacement/
│   ├── deadlock/
│   ├── file_system/
│   ├── disk/
│   ├── security/
│   └── shell/
│
├── simulation/                  # Simulation engine and time-travel
│   ├── __init__.py
│   ├── engine.py
│   ├── timeline.py
│   └── history.py
│
├── models/                      # Shared domain dataclasses
├── tests/                       # Automated test suites
│   ├── __init__.py
│   ├── test_theme_manager.py
│   ├── test_simulation_foundation.py
│   └── test_application_foundation.py
│
├── data/                        # Persistent settings and presets
├── resources/
│   └── icons/                   # Local graphical assets
├── docs/                        # Project documentation
│
├── requirements.txt
├── .gitignore
├── AGENTS.md
├── PRIME_OS_SRS.md
├── DEVELOPMENT_STATUS.md
└── README.md
```

## ⚙️ Installation

### Prerequisites

- Python **3.10 or newer**
- Git
- A supported desktop environment for Qt

### 1. Clone the repository

```bash
git clone <YOUR_REPOSITORY_URL>
cd PRIME_OS
```

If the project is already on your computer, open a terminal in the `PRIME_OS` project folder instead.

### 2. Create a virtual environment

**Windows (PowerShell):**

```powershell
python -m venv .venv
.venv\Scripts\Activate.ps1
```

**macOS / Linux:**

```bash
python3 -m venv .venv
source .venv/bin/activate
```

### 3. Install dependencies

```bash
python -m pip install --upgrade pip
pip install -r requirements.txt
```

## ▶️ Run the Application

From the project root, with the virtual environment activated:

```bash
python -m app.main
```

### Application experience

- Desktop window with a default size of 1200 × 800
- Fixed 220 px sidebar navigation
- Dashboard with module summaries and quick navigation
- Light and dark theme switching
- Dedicated pages for the planned OS modules
- Safe user-space simulation

## 🧪 Explore the Modules

### Example: Command-Line Shell

The integrated shell provides commands that interact with the simulated environment.

| Command | Example | Purpose |
|---|---|---|
| `help` | `help ps` | Show command help |
| `ps` | `ps` | List simulated processes |
| `run` | `run --name browser --burst 8` | Create a simulated process |
| `kill` | `kill 1` | Terminate a simulated process |
| `pwd` | `pwd` | Show the simulated current directory |
| `mkdir` | `mkdir /projects` | Create a directory |
| `cd` | `cd /projects` | Change directory |
| `touch` | `touch notes.txt` | Create a file |
| `write` | `write notes.txt Hello PRIME OS` | Write to a simulated file |
| `cat` | `cat notes.txt` | Read a simulated file |
| `ls` | `ls` | List directory contents |
| `rm` | `rm notes.txt` | Remove a simulated file |
| `whoami` | `whoami` | Show simulated user and role |
| `memory` | `memory` | Show simulated memory statistics |
| `disk` | `disk sstf` | Run disk scheduling simulation |
| `deadlock` | `deadlock` | Show Banker's Algorithm evaluation |
| `history` | `history` | Show current-session command history |
| `clear` | `clear` | Clear the shell display |
| `exit` | `exit` | Reset the shell session |

**Example session:**

```text
# Create and inspect a process
run --name web_browser --burst 8 --arrival 0 --priority 2
ps
kill 1

# Work with the virtual file system
mkdir /projects
cd /projects
touch notes.txt
write notes.txt Hello from PRIME OS Shell!
cat notes.txt
ls

# Inspect simulated system information
whoami
memory
disk sstf
deadlock
```

## ✅ Run Tests

Run the automated test suite from the project root:

```bash
pytest -v
```

Alternatively, use Python's built-in test runner:

```bash
python -m unittest discover tests
```

## 🔒 Safety and Scope

PRIME OS is an **educational simulator**, not a replacement for a real operating system.

- It does not modify host operating-system processes.
- It does not inspect or monitor physical hardware.
- Its virtual file system operates in memory and is isolated from the host filesystem.
- Process, memory, disk, and security operations are simulated within the application.

## 🧭 Development Guidelines

Before contributing or using an AI coding assistant on this project, consult:

- `AGENTS.md` — permanent development and contribution guidelines.
- `PRIME_OS_SRS.md` — software requirements specification and project source of truth.
- `DEVELOPMENT_STATUS.md` — current implementation progress and task tracking.

All implementation work should follow the approved requirements and preserve the layered architecture.

---

<div align="center">

### PRIME OS

**Making Operating System concepts visible, interactive, and easier to understand.**

Built with Python · Powered by PySide6 · Designed for learning

</div>
