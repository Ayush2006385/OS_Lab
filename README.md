# PCCSL407 — Operating Systems Lab (2024 Scheme)

![KTU](https://img.shields.io/badge/University-KTU-blue?style=flat-square)
![Scheme](https://img.shields.io/badge/Scheme-2024-green?style=flat-square)
![Language](https://img.shields.io/badge/Language-C-orange?style=flat-square)
![Platform](https://img.shields.io/badge/Platform-Linux-yellow?style=flat-square)
![License](https://img.shields.io/badge/License-MIT-lightgrey?style=flat-square)

> Complete implementation of all Operating Systems Lab experiments as per **KTU 2024 Syllabus**.

---

## 📋 Table of Contents

- [⏱️ Process & System Time](#️-process--system-time)
- [🔀 Process Creation & Management](#-process-creation--management)
- [📨 Inter-Process Communication](#-inter-process-communication)
- [🧵 Multithreading](#-multithreading)
- [🖥️ CPU Scheduling](#️-cpu-scheduling)
- [🔒 Synchronization & Deadlock](#-synchronization--deadlock)
- [🧠 Memory Management](#-memory-management)
- [💿 Disk Scheduling](#-disk-scheduling)
- [🚀 Getting Started](#-getting-started)
- [🤝 Contributing](#-contributing)
- [👨‍💻 Author](#-author)

---

## ⏱️ Process & System Time

| # | Experiment | Source Code | Status |
|---|------------|-------------|--------|
| 3 | Print System Time & Analyze /proc | [📄 View Code](./exp3/) | ✅ |

---

## 🔀 Process Creation & Management

| # | Experiment | Source Code | Status |
|---|------------|-------------|--------|
| 4 | Fork & Process Tree using pstree | [📄 View Code](./exp4/) | ✅ |
| 5 | Fork + execvp with myadder | [📄 View Code](./exp5/) | ✅ |
| 6 | Fork with wait — PCCSL407 & OS Lab | [📄 View Code](./exp6/) | ✅ |

---

## 📨 Inter-Process Communication

| # | Experiment | Source Code | Status |
|---|------------|-------------|--------|
| 7a | IPC using Pipe — Expression Evaluation | [📄 View Code](./exp7a/) | ✅ |
| 7b | IPC using Message Queue — Palindrome Check | [📄 View Code](./exp7b/) | ✅ |
| 7c | IPC using Shared Memory — String Flip Case | [📄 View Code](./exp7c/) | ✅ |

---

## 🧵 Multithreading

| # | Experiment | Source Code | Status |
|---|------------|-------------|--------|
| 8 | Mean, Median & Standard Deviation using Threads | [📄 View Code](./exp8/) | ✅ |

---

## 🖥️ CPU Scheduling

| # | Experiment | Source Code | Status |
|---|------------|-------------|--------|
| 9 | FCFS, SRTF, Priority & Round Robin Scheduling | [📄 View Code](./exp9/) | ✅ |

---

## 🔒 Synchronization & Deadlock

| # | Experiment | Source Code | Status |
|---|------------|-------------|--------|
| 10 | Readers-Writers Problem using Semaphores | [📄 View Code](./exp10/) | ✅ |
| 11 | Banker's Algorithm — Safe Sequence | [📄 View Code](./exp11/) | ✅ |
| 12 | Deadlock Detection | [📄 View Code](./exp12/) | ✅ |
| 13 | Dining Philosophers Problem | [📄 View Code](./exp13/) | ✅ |

---

## 🧠 Memory Management

| # | Experiment | Source Code | Status |
|---|------------|-------------|--------|
| 14 | Address Translation — Paging Scheme | [📄 View Code](./exp14/) | ✅ |
| 15 | FIFO, LRU & Optimal Page Replacement | [📄 View Code](./exp15/) | ✅ |

---

## 💿 Disk Scheduling

| # | Experiment | Source Code | Status |
|---|------------|-------------|--------|
| 16 | SSTF, LOOK & CSCAN Disk Scheduling | [📄 View Code](./exp16/) | ✅ |

---

## 🚀 Getting Started

### Prerequisites

- GCC Compiler
- Linux environment (recommended for system calls)

```bash
sudo apt update
sudo apt install gcc
```

### Compilation & Execution

```bash
gcc filename.c -o output
./output
```

For programs using **POSIX threads**, link with `-lpthread`:

```bash
gcc filename.c -o output -lpthread
./output
```

### Example

```bash
gcc fork_process.c -o fork
./fork
```

---

## 🤝 Contributing

Contributions are welcome! Feel free to:

- 🐛 Report bugs via [Issues](../../issues)
- 💡 Suggest improvements
- 🔧 Submit pull requests

Please ensure your code compiles without warnings and is tested on a Linux environment before submitting a PR.

---

## 👨‍💻 Author

**Ayush R Kumar**
- GitHub: [@Ayush2006385](https://github.com/Ayush2006385)

---

> ⭐ Star this repository if you find it helpful!
