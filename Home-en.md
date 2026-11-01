## 📄 Copyright and Attribution

The Study Room materials were written and edited by keysub with AI assistance.

- **Author/editor**: keysub
- **Study Room**: [https://keysub.duckdns.org/](https://keysub.duckdns.org/)
- **Attribution when quoting**: "Source: keysub (https://keysub.duckdns.org/)"

Please provide attribution when quoting. Attribution does not grant permission to redistribute. Third-party materials remain subject to their rights holders' terms; obtain any required redistribution permission from the relevant rights holders.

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
