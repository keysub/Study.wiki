## 📊 System Architecture Diagram

> 💡 **Note:** The diagram below shows how a user's request passes through the system and interacts with each frontend, backend, and external API.

```mermaid
graph TD
    %% External user and entry point
    User(("👤 User's Browser")) -->|"HTTP/HTTPS Access"| PyDash["🐍 Python Dashboard<br/>Home / Entry Point"]
    PyDash -->|"Service Routing"| Nginx["🌐 Nginx<br/>Web Server & Reverse Proxy"]

    %% Frontend
    subgraph Frontend ["🎨 Frontend (Built with Node.js)"]
        Nginx -->|"/app"| FE_App["⚛️ React / 🖖 Vue App<br/>TypeScript, Vite, AG Grid"]
        FE_App -.->|"Client-side API Call"| GoogleMap("🗺️ Google Maps API")
    end

    %% Backend
    subgraph Backend ["⚙️ Backend (API Servers)"]
        Nginx -->|"/api/sb"| SB_BE["🍃 Spring Boot<br/>Java, Maven, MyBatis"]
        Nginx -->|"/api/fa"| FA_BE["⚡ FastAPI<br/>Python"]

        SB_BE -.->|"Server-side API Call"| LottoAPI("🎫 Donghaeng Lottery API")
        FA_BE -.->|"Server-side API Call"| WeatherAPI("☀️ Korea Meteorological Administration API")
    end

    %% Database
    subgraph Cloud ["☁️ OCI Cloud Instance (Linux 9)"]
        SB_BE -->|"SQL/MyBatis"| Oracle[("💾 Oracle Database")]
        FA_BE -->|"Database Driver"| Oracle
    end

    %% Style definitions
    classDef default fill:#f9f9f9,stroke:#333,stroke-width:2px;
    classDef proxy fill:#e1f5fe,stroke:#0288d1,stroke-width:2px;
    classDef frontend fill:#fff3e0,stroke:#f57c00,stroke-width:2px;
    classDef backend fill:#e8f5e9,stroke:#388e3c,stroke-width:2px;
    classDef database fill:#fce4ec,stroke:#c2185b,stroke-width:2px;
    classDef api fill:#fff9c4,stroke:#fbc02d,stroke-width:2px,stroke-dasharray: 5 5;

    class Nginx proxy;
    class PyDash,FE_App frontend;
    class SB_BE,FA_BE backend;
    class Oracle database;
    class GoogleMap,LottoAPI,WeatherAPI api;
```
