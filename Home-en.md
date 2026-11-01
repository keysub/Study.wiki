## 📄 License & Copyright

[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)

All source code and creative works included in this project and its Wiki are provided under the **Creative Commons Attribution 4.0 International (CC BY 4.0)** license. If you quote or redistribute this content, you must clearly provide attribution as follows:

- **Author**: keysub
- **Original source**: [https://github.com/keysub/Study](https://github.com/keysub/Study)
- **Attribution format**: "Source: keysub ([https://github.com/keysub/Study](https://github.com/keysub/Study))"

> **Note:** You are free to share and adapt this work under the license, but attribution to the original author is required.

[🇰🇷 한국어](Home) | [🇯🇵 日本語](Home-ja) | [🇺🇸 English](Home-en)

---

# 🚀 Study Project: Pilot System Architecture for Personal Study

## 🎯 Purpose
This document defines the system architecture and environment configuration for personal study and pilot projects.
* **Learning goals:** Gain proficiency with a Spring Boot + MyBatis + Oracle DB environment, and learn how to integrate React, Vue, and Python.
* **Environment setup:** Gain hands-on experience configuring both a development environment and a production deployment environment (free OCI).

---

## 🛠️ Tech Stack

### ☁️ Infrastructure
* **Cloud:** OCI (Oracle Cloud Infrastructure) - Linux 9
* **VCS:** GitHub
* **Web server:** Nginx (reverse proxy and routing, static file serving)
* **Runtime:** Node.js (frontend build)

### 🎨 Frontend
* **Entry point:** Python dashboard (main entry point)
* **Framework:** React.js / Vue.js (optional)
* **Build tool:** Vite
* **Language:** TypeScript
* **UI library:** AG Grid (data grid)

### ⚙️ Backend
* **Core 1:** Spring Boot (Java) - Maven build
* **Core 2:** FastAPI (Python)
* **Persistence:** MyBatis (integrated with Spring Boot)

### 💾 Database
* **RDBMS:** Oracle Database (deployed on an OCI instance)

### 🌐 External APIs
* **Korea Meteorological Administration API:** Collect real-time weather data
* **Donghaeng Lottery API:** Collect lottery winning numbers
* **Google Maps API:** Visualize spatial and map data

---
