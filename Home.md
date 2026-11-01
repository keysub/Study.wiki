## 📄 License & Copyright

[![License: CC BY 4.0](https://img.shields.io/badge/License-CC%20BY%204.0-lightgrey.svg)](https://creativecommons.org/licenses/by/4.0/)

본 프로젝트의 소스 코드와 Wiki에 포함된 모든 저작물은 **저작자 표시(CC BY 4.0)** 라이선스 하에 제공됩니다. 본 내용을 인용하거나 재배포할 경우, 아래와 같이 출처를 반드시 명시해야 합니다.

- **작성자**: keysub
- **원본 주소**: [https://github.com/keysub/Study](https://github.com/keysub/Study)
- **참조 방법**: "출처: keysub ([https://github.com/keysub/Study](https://github.com/keysub/Study))"

> **참고:** 위 라이선스에 따라 자유롭게 공유 및 수정할 수 있으나, 원저작자를 밝히는 것은 필수 의무 사항입니다.

[🇰🇷 한국어](Home) | [🇯🇵 日本語](Home-ja) | [🇺🇸 English](Home-en)

---

# 🚀 Study 프로젝트: 개인 스터디용 파일럿 시스템 아키텍처

## 🎯 목적
본 문서는 개인 스터디 및 파일럿 프로젝트를 위한 시스템 아키텍처 및 환경 구성도를 정의합니다.
* **학습 목표:** Spring Boot + MyBatis + Oracle DB 환경 숙달 및 React, Vue, Python 연동 학습
* **환경 구성:** 개발 환경 및 실제 배포 환경(무료 OCI) 구성 경험 확보

---

## 🛠️ 기술 스택 (Tech Stack)

### ☁️ Infrastructure
* **Cloud:** OCI (Oracle Cloud Infrastructure) - Linux 9
* **VCS:** GitHub
* **Web Server:** Nginx (Reverse Proxy & Routing, 정적 파일 서빙)
* **Runtime:** Node.js (Frontend Build)

### 🎨 Frontend
* **Entry Point:** Python Dashboard (메인 진입점)
* **Framework:** React.js / Vue.js (선택적 사용)
* **Build Tool:** Vite
* **Language:** TypeScript
* **UI Library:** AG Grid (데이터 그리드)

### ⚙️ Backend
* **Core 1:** Spring Boot (Java) - Maven 빌드
* **Core 2:** FastAPI (Python)
* **Persistence:** MyBatis (Spring Boot 연동)

### 💾 Database
* **RDBMS:** Oracle Database (OCI 인스턴스에 구성)

### 🌐 연동 외부 API
* **기상청 API:** 실시간 날씨 데이터 수집
* **동행복권 API:** 로또 당첨 번호 데이터 수집
* **구글 지도 API:** 공간 및 지도 데이터 시각화

---
