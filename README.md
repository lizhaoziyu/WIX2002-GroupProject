# EcoSwap — Campus Reuse & Exchange Platform

> **WIX2002 Project Management** · Universiti Malaya (FCSIT) · OCC2 – Team 5  
> *Reuse. Exchange. Upcycle.*

EcoSwap is a free, campus-only web application that helps university students give unwanted items a second life through **Swap**, **Giveaway**, and **Upcycling** listings—with no selling, prices, or payments.

---

## Repository Structure

```text
.
├── src/                          # EcoSwap application source code & automated tests
│   ├── main/java/com/ecoswap/    # Spring Boot 3.5 backend (Java 21)
│   ├── main/resources/           # Flyway migrations, Thymeleaf templates, CSS/JS, Leaflet
│   └── test/                     # Unit & integration tests (38 tests)
├── scripts/                      # Local run & database setup scripts
├── documentation/                # Technical docs, API specs, ERD, screenshots & wireframes
├── docs/                         # WIX2002 project management & process documentation
│   ├── 01-proposal/              # Team roles, proposal, Week 4 deliverables checklist
│   ├── 02-backlog/               # Initial requirements list & product backlog
│   ├── 03-risk-management/       # Risk assessment form & risk response matrix
│   ├── 04-sprints/               # Sprint reviews & retrospectives (Sprint 1–3)
│   ├── 05-research-and-testing/  # Student survey CSV (50 responses)
│   ├── 06-meeting-notes/         # Weekly meeting minutes template
│   └── final-submission-package/ # Final submission package v3 (renamed DOCX/PDF/XLSX/PNG)
├── .mvn/wrapper/                 # Maven Wrapper configuration (Maven 3.9.11)
├── Dockerfile                    # Production container image
├── render.yaml                   # Render deployment blueprint
└── pom.xml                       # Maven build configuration
```

---

## Technology Stack

- **Backend**: Java 21, Spring Boot 3.5 (MVC, Security, Data JPA/Hibernate, Validation, Mail)
- **Database**: MySQL 8 with Flyway schema migrations
- **Frontend**: Thymeleaf, HTML5, CSS3, Vanilla JS (ES modules)
- **Maps**: OpenStreetMap + Leaflet
- **Testing & Deployment**: Maven, JUnit 5 & Mockito, Docker, Render

---

## Quick Start

1. Set up MySQL 8 and configure environment variables (`DB_URL`, `DB_USERNAME`, `DB_PASSWORD`, etc. — see `documentation/INSTALLATION_GUIDE.md`).
2. Run locally:
   - **macOS / Linux**: `./scripts/run-local.sh` (or `./mvnw spring-boot:run`)
   - **Windows**: `Start EcoSwap.bat` (or `.\mvnw.cmd spring-boot:run`)
3. Run tests: `./mvnw clean verify`

---

## Team Roles & Responsibilities (OCC2 – Team 5)

| Role | Member(s) | Responsibilities |
| :--- | :--- | :--- |
| **Group Leader / Project Manager** | LIZHAOZIYU | Kanban board, Gantt chart, weekly meetings, overall progress & deadlines |
| **Product Owner** | WANG ZIMING | Product backlog, feature priority, scope management |
| **External Liaison** | PENG YIHAO | Collaboration letter, external stakeholder communication, review meetings |
| **Requirements & Testing** | WANG CHENGHAO | Requirements gathering, user testing (10+ students), feedback evaluation |
| **Product Delivery Team** | ari Iqbal Ibn Abdul, Abdur Rahman Shezan, Chen ManXi | UI/UX design & application development |
| **Content & Visual** | PENG YI | Proposal infographic, report layout, Upcycling content |
| **Video Team** | Wasim, MUJAHID | Filming, editing, subtitling, final project video |
| **Documentation & Quality** | BIAN HONGZHAO | Final report compilation, walkthrough testing, retrospective records |
