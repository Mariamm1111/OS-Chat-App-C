# OS Chat Application (C & GTK+ 3)

A cross-platform (Linux & macOS) desktop chat application built in **C** with a **GTK+ 3** graphical user interface. Developed as an Operating Systems course project, it demonstrates two core Inter-Process Communication (IPC) mechanisms: **Local Shared Memory** and **Network TCP Sockets with Multithreading**.

---

## Features
* **Local Mode (IPC):** Real-time messaging between two local processes using POSIX Shared Memory.
* **Network Mode (Client-Server):** Multi-client messaging over a local network using TCP Sockets (Port `8080`) and POSIX Threads (`pthreads`).
* **Graphical User Interface:** Built with GTK+ 3 for a clean desktop chat experience.
* **Cross-Platform:** Tested and running on both Ubuntu Linux and macOS.

---

## Prerequisites
Make sure you have `gcc`/`clang`, `make`, and `GTK+ 3` installed:

* **Ubuntu / Debian:**
  ```bash
  sudo apt update
  sudo apt install build-essential libgtk-3-dev
