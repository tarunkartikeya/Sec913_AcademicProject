# Sec913_AcademicProject

![Java](https://img.shields.io/badge/Java-17-ED8B00?logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring%20Boot-3.3.2-6DB33F?logo=springboot&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-JPA-4169E1?logo=postgresql&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-Scaffold-009688?logo=fastapi&logoColor=white)
![React](https://img.shields.io/badge/React-18-61DAFB?logo=react&logoColor=black)

Sec913_AcademicProject is an earlier academic snapshot (v1) of [Interactive-Report-Generator](https://github.com/tarunkartikeya/Interactive-Report-Generator). It contains a PostgreSQL-only Spring Boot 3.3.2 report generator API, a React 18 + Vite 5 frontend, and an isolated FastAPI `/items` CRUD scaffold.

> **Relationship to other repos:** 48 files are byte-for-byte identical to `Interactive-Report-Generator`, which later added MongoDB, JWT filter classes, and the Node.js feedback service.

---

## Key Features

- **Spring Boot Report API (`report_backend`, port `8000`):** Report template listing, report creation/history/deletion, dashboard config, analytics summary, and in-memory bag-of-words cosine similarity search (`POST /api/search/semantic`) backed by PostgreSQL.
- **React 18 UI (`report_frontend`):** Dashboard, report generator, preview, history, analytics, semantic search, and login/signup pages with a `localStorage` fallback helper (`localAuth.js`).
- **Standalone FastAPI Scaffold (`fastapi_service`):** In-memory `fake_db` CRUD endpoints (`/`, `/items`, `/items/{id}`) with 7 matching `pytest` tests. Not connected to the React frontend or Spring Boot API.

---

## Technology Stack

- **`report_backend`:** Java 17, Spring Boot 3.3.2 (`web`, `data-jpa`, `test`), PostgreSQL driver, Lombok, `springdoc-openapi` 2.6.0 *(no MongoDB, no Spring Security, no JJWT)*
- **`fastapi_service`:** Python 3, FastAPI 0.109+, Pydantic 2.8+, Uvicorn, `httpx`, `pytest`
- **`report_frontend`:** React 18.3, Vite 5.2, Tailwind CSS 3.4, Axios, React Router 6.23, Recharts 2.12

---

## System Architecture

```mermaid
flowchart LR
    UI["React 18 Frontend (:5174)"] --> SB["Spring Boot API (:8000)"]
    SB --> PG[("PostgreSQL (ReportGenerator)")]
    FA["Standalone FastAPI Scaffold (/items)"] --- Mem[("In-memory fake_db")]
```

---

## Project Structure

```text
Sec913_AcademicProject/
├── fastapi_service/           # Standalone FastAPI /items scaffold + 7 pytest tests
├── report_backend/            # Spring Boot 3.3.2 + PostgreSQL API
├── report_frontend/           # React 18 + Vite 5 frontend
└── README.md
```

---

## Prerequisites

- **Java 17** and **Maven**, **PostgreSQL** (`ReportGenerator`), **Node.js 18+** / `npm`, **Python 3** / `pip`

---

## Installation and Setup

```bash
git clone https://github.com/tarunkartikeya/Sec913_AcademicProject.git
cd Sec913_AcademicProject
```

- **Backend:** Update DB credentials locally in `report_backend/src/main/resources/application.properties`, then run `mvn spring-boot:run` inside `report_backend/`.
- **Frontend:** Run `npm install && npm run dev` inside `report_frontend/`.
- **FastAPI scaffold:** Run `pip install -r requirements.txt && uvicorn app:app --reload` inside `fastapi_service/`.

*(Not executed during this audit; requires local PostgreSQL.)*

---

## Environment Variables

- `report_frontend`: `VITE_API_GATEWAY_URL` (replace committed `.env` with local-only configuration).

---

## Testing and Validation

- `fastapi_service/tests/test_app.py` defines **7 `pytest` tests** matching the `/items` scaffold *(not executed during this audit because `pytest` and `httpx` were not installed locally)*.
- No Java or React automated tests exist.

---

## Known Security Issues and Limitations

1. **Duplicate snapshot:** Superseded by `Interactive-Report-Generator` (consider archiving this repository).
2. **Exposed credentials:** Hardcoded PostgreSQL and demo admin credentials appear in `report_backend/src/main/resources/application.properties`, `report_backend/target/classes/application.properties`, and `report_backend/README.md`. Rotate exposed passwords.
3. **No backend authentication/authorization:** Random UUID login tokens are never validated server-side; passwords are stored and compared in plaintext (`AuthController.java` and `report_frontend/src/services/localAuth.js`).
4. **Placeholder metric:** `CoreReportController.java` returns `totalMongoDocuments = contentRepository.count()` despite having no MongoDB dependency.
5. **Tracked build/env artifacts (no `.gitignore`):** `report_backend/target/` (~47.5 MB), `dist/`, `__pycache__/`, and `report_frontend/.env` are committed in git.

---

## Future Improvements

- Archive this snapshot in favor of a cleaned-up `Interactive-Report-Generator` repository.
- Remove committed `target/`, `dist/`, `__pycache__/`, and `.env` files, and rotate any reused passwords.

---

## Contributors

- **Bhavana Tarun Bala Anjani Kartikeya** (`tarunkartikeya` / `klu-2500030890`) — sole contributor in git history (1 commit).

---

## License

No `LICENSE` file is currently present in this repository. All rights reserved by the author until a license is added.
