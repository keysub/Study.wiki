## 📄 저작권 및 출처 안내

공부방 자료는 keysub가 AI를 활용해 작성·편집했습니다.

- **작성·편집**: keysub
- **원본 주소**: [https://keysub.duckdns.org/](https://keysub.duckdns.org/)
- **인용 시 출처**: "출처: keysub (https://keysub.duckdns.org/)"

인용할 때는 출처를 표시해 주세요. 출처 표시는 재배포 허락을 의미하지 않습니다. 외부 자료는 각 권리자의 이용 조건을 따르며, 재배포에 필요한 허락은 해당 권리자에게 별도로 확인해 주세요.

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
