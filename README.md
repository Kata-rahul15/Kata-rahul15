<div align="center">

<a href="https://github.com/Kata-rahul15/Rahul-Portfolio">
  <img src="assets/hero-banner.svg" width="100%" alt="Rahul Kata — Java Backend Developer | Spring Boot, Microservices, Distributed Systems, Spring AI" />
</a>

<br/><br/>

<a href="https://github.com/Kata-rahul15/Rahul-Portfolio"><img src="https://img.shields.io/badge/Portfolio-Rahul--Portfolio-2563EB?style=for-the-badge&labelColor=0B0F19&logo=react&logoColor=38BDF8" alt="Portfolio Repository" /></a>
<a href="https://github.com/Kata-rahul15"><img src="https://img.shields.io/badge/GitHub-Kata--rahul15-1E293B?style=for-the-badge&labelColor=0B0F19&logo=github&logoColor=38BDF8" alt="GitHub" /></a>
<a href="https://www.linkedin.com/in/kata-rahul"><img src="https://img.shields.io/badge/LinkedIn-kata--rahul-0A66C2?style=for-the-badge&labelColor=0B0F19&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
<a href="https://leetcode.com/u/kata-rahul/"><img src="https://img.shields.io/badge/LeetCode-kata--rahul-1E293B?style=for-the-badge&labelColor=0B0F19&logo=leetcode&logoColor=36D399" alt="LeetCode" /></a>
<a href="mailto:katarahul8@gmail.com"><img src="https://img.shields.io/badge/Email-katarahul8@gmail.com-059669?style=for-the-badge&labelColor=0B0F19&logo=gmail&logoColor=white" alt="Email" /></a>

</div>

<br/>

<img src="assets/section-01-about.svg" width="100%" alt="01 // About" />

I am **Rahul Kata**, a 2026 Computer Science & Engineering graduate (`CGPA: 7.88`, Vignana Bharathi Institute of Technology, Ghatkesar) based in **Hyderabad, India**, focused on **Java Backend Development** and **Distributed Systems**.

- **Core Focus:** Building Spring Boot microservices, concurrency-safe transactional backends, gateway-secured REST/WebSocket APIs, and Spring AI + `pgvector` RAG pipelines.
- **Primary Stack:** Java (`17 / 21`), Spring Boot (`3.x / 4.x`), Spring Security (`JWT / OAuth2`), Spring Cloud Gateway, PostgreSQL (`pgvector`), Redis, Apache Kafka, and Docker.
- **Industry Practice:** Completed the **JP Morgan Chase & Co. Software Engineering Virtual Experience** on Forage ([`forage-midas`](https://github.com/Kata-rahul15/forage-midas)) and currently open to **Java Backend / Spring Boot / Software Engineer** roles.

<br/>

<img src="assets/section-02-talentprep.svg" width="100%" alt="02 // Flagship Platform — TalentPrep" />

### TalentPrep — Integrated AI Career Preparation Platform

**TalentPrep** is a full-stack microservices platform uniting identity management, AI resume intelligence, job discovery, real-time interview simulation, Razorpay subscription billing, and AI token-cost accounting behind a single **React 19 + TypeScript** client and a reactive **Spring Cloud Gateway**.

<p>
  <a href="https://talent-prep-frontend.vercel.app/"><img src="https://img.shields.io/badge/Live_Demo-talent--prep--frontend.vercel.app-059669?style=for-the-badge&labelColor=0B0F19&logo=vercel&logoColor=36D399" alt="TalentPrep Live Demo" /></a>
  <a href="https://github.com/Kata-rahul15/TalentPrep-AI-Power-Career-Platform"><img src="https://img.shields.io/badge/Backend_Monorepo-5_Spring_Boot_Services-2563EB?style=for-the-badge&labelColor=0B0F19&logo=github&logoColor=38BDF8" alt="TalentPrep Backend Monorepo" /></a>
  <a href="https://github.com/Kata-rahul15/TalentPrep-Frontend"><img src="https://img.shields.io/badge/Frontend-React_19_+_TS-1E293B?style=for-the-badge&labelColor=0B0F19&logo=react&logoColor=38BDF8" alt="TalentPrep Frontend Repository" /></a>
</p>

<img src="assets/talentprep-architecture.svg" width="100%" alt="TalentPrep 6-Component Microservices Architecture: React 19 Client, API Gateway (:8080), Authentication-Service (:8081), Resume-RAG-Service (:8082), Interview-Service (:8083), and Payment-Service (:8084)" />

<br/>

#### Microservices & Engineering Breakdown

| Service | Port & Stack | Key Engineering Responsibilities |
| :--- | :--- | :--- |
| **API Gateway** | `:8080` · Spring Cloud Gateway WebFlux | Single public HTTP/WebSocket perimeter; fail-closed Redis JWT blacklist & user-block checks; double-submit CSRF (`X-XSRF-TOKEN`); trusted identity header injection; blocks external `/internal/**` calls; async cold-start wake-up probes (`/api/system/wakeup`). |
| **Authentication-Service** | `:8081` · Spring Boot 4.0.3 · PostgreSQL · Redis | Stateless HS256 JWT (`15m`) & rotating refresh tokens (`7d`) in `HttpOnly` cookies; 6-digit Redis OTP + Brevo email API; Google & GitHub OAuth2; `ROLE_USER`/`ROLE_ADMIN` RBAC; internal sync endpoints (`/api/auth/internal/**`) for entitlements & usage. |
| **Resume-RAG-Service** | `:8082` · Spring Boot 4.1 · Spring AI 2.0 · `pgvector` | Async PDF/DOC/DOCX parsing via Apache Tika (`2.9.2`) + Supabase Storage; Groq LLM profile & ATS analysis; `768-dim` Gemini embeddings in PostgreSQL `pgvector`; 5-tool Career Agent (`getResumeProfile`, `searchResumeEvidence`, `searchJobs`, `findJobsForMe`, `getJobDetails`); 60/20/20 JD matching; 6-template Resume Builder; SerpApi Google Jobs with `30m` Redis cache-aside; post-commit AI cost outbox. |
| **Interview-Service** | `:8083` · Spring Boot 4.1 · STOMP WebSocket · OpenFeign | Adaptive multi-round interviews (Technical, Coding, Project, System Design, Behavioral) over `/ws/interviews`; OpenFeign resume context sync; durable async evaluation/follow-up/next-question workers with recovery sweeps; Monaco coding workspace via OnlineCompiler.io across 6 runtimes (Java, Python, C++, JS, TS, C); Web Speech API voice support; post-commit AI cost outbox. |
| **Payment-Service** | `:8084` · Spring Boot 4.1 · Flyway `V1–V6` · Razorpay | Extensible Strategy/Factory/Adapter billing (V1 implements Razorpay exclusively; Stripe explicitly disabled); idempotent `FOR UPDATE` order claiming & monthly quotas (`Free` 3/3, `Pro` 10/10 ₹499, `Pro Plus` 50/50 ₹999); raw-body `HMAC-SHA256` webhooks; `ai_cost_ledger` ingestion; outbox entitlement/usage sync to Auth-Service; 9 `@Scheduled` jobs + `ApplicationReadyEvent` startup recovery under PostgreSQL lease locks. |

#### Platform Screenshots

<table>
  <tr>
    <td width="50%" align="center">
      <a href="https://talent-prep-frontend.vercel.app/"><img src="assets/projects/talentprep-dashboard.png" alt="TalentPrep Candidate Dashboard" /></a>
      <br/><sub><b>Candidate Dashboard</b> — Resume ATS readiness, interview tracks & job matching entry points</sub>
    </td>
    <td width="50%" align="center">
      <a href="https://talent-prep-frontend.vercel.app/"><img src="assets/projects/talentprep-resume.png" alt="TalentPrep Resume Intelligence and Career Agent" /></a>
      <br/><sub><b>Resume Intelligence & Career Agent</b> — ATS diagnostics, target roles & pgvector RAG chat</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <a href="https://talent-prep-frontend.vercel.app/"><img src="assets/projects/talentprep-interview.png" alt="TalentPrep AI Interview Studio" /></a>
      <br/><sub><b>AI Interview Studio</b> — Adaptive multi-round practice tracks, voice/code modes & reports</sub>
    </td>
    <td width="50%" align="center">
      <a href="https://talent-prep-frontend.vercel.app/"><img src="assets/projects/talentprep-billing.png" alt="TalentPrep Subscription Plans and Razorpay Checkout" /></a>
      <br/><sub><b>Billing & Razorpay Checkout</b> — 30-day Free, Pro & Pro Plus plans with atomic quota tracking</sub>
    </td>
  </tr>
</table>

`Java 17` `Spring Boot 4.x` `Spring Cloud Gateway` `Spring AI 2.0` `Spring Security` `STOMP WebSocket` `OpenFeign` `PostgreSQL` `pgvector` `Flyway` `Redis` `Apache Tika` `Razorpay` `Docker` `React 19` `TypeScript`

<br/>

<img src="assets/section-03-systems.svg" width="100%" alt="03 // Core Backend Systems" />

### 1. Banking Management System

<a href="https://github.com/Kata-rahul15/banking-transaction-system">
  <img src="assets/projects/card-banking.svg" width="100%" alt="Banking Management System — ACID Transaction Engine with PESSIMISTIC_WRITE and Post-Commit Kafka" />
</a>

> High-integrity financial transaction backend engineered in **Java 17** and **Spring Boot 3.1.5** to guarantee balance consistency under concurrent deposits, withdrawals, and inter-account transfers.

- **ACID & Pessimistic Locking:** Wraps balance updates in declarative `@Transactional` boundaries using `@Lock(LockModeType.PESSIMISTIC_WRITE)` (`findByIdForUpdate`) to eliminate lost updates and negative balances.
- **Deterministic Deadlock Prevention:** Orders account locks ascendingly (`Math.min(fromId, toId)` → `Math.max(fromId, toId)`) before acquiring database locks during transfers, breaking circular-wait conditions.
- **Precision & Post-Commit Events:** Enforces `BigDecimal` arithmetic throughout entities/services and defers Apache Kafka audit publishing via `TransactionSynchronizationManager.registerSynchronization` until `afterCommit`.

`Java 17` `Spring Boot 3.1.5` `Spring Data JPA` `Hibernate` `MySQL` `Apache Kafka` `Springdoc OpenAPI` `Lombok`

<p>
  <a href="https://github.com/Kata-rahul15/banking-transaction-system"><img src="https://img.shields.io/badge/Repository-banking--transaction--system-2563EB?style=for-the-badge&labelColor=0B0F19&logo=github&logoColor=38BDF8" alt="Banking Transaction System Repository" /></a>
  <a href="https://github.com/Kata-rahul15/Rahul-Portfolio"><img src="https://img.shields.io/badge/Portfolio-Case_Study-1E293B?style=for-the-badge&labelColor=0B0F19&logo=react&logoColor=36D399" alt="Portfolio Case Study" /></a>
</p>

---

### 2. Event-Driven Authentication System

<a href="https://github.com/Kata-rahul15/Event-Driven-Authentication_System">
  <img src="assets/projects/card-auth.svg" width="100%" alt="Event-Driven Authentication System — Multi-Module Spring Security, JWT, OAuth2, and Redis" />
</a>

> Multi-module Maven authentication architecture (`auth-service`, `email-service`, `common-events`) built on **Java 17** and **Spring Boot 4.0.3**, serving as the standalone foundation later evolved into TalentPrep's `Authentication-Service`.

- **Stateless JWT & Cookie Security:** Issues HS256 JWT access tokens (`15m`) and rotating refresh tokens (`7d`) via `HttpOnly` `SameSite` cookies with BCrypt password hashing and role-based access control.
- **OAuth2 & Verified Email Resolution:** Integrates Google and GitHub OAuth2 login with custom success/failure handlers and primary verified-email lookup (`GithubEmail`) for private GitHub profiles.
- **Redis OTP & Instant Revocation:** Stores 6-digit verification/password-reset OTPs with TTL expiration in Redis alongside `BlacklistService` token revocation; renders HTML emails (`verify-otp`, `welcome`, `reset-password`) via Thymeleaf (`auth-service`) alongside `email-service` (`spring-kafka`) and `common-events` module scaffolding.

`Java 17` `Spring Boot 4.0.3` `Spring Security` `JWT (JJWT)` `OAuth2 (Google & GitHub)` `Redis` `MySQL` `Thymeleaf` `Maven Multi-Module`

<p>
  <a href="https://github.com/Kata-rahul15/Event-Driven-Authentication_System"><img src="https://img.shields.io/badge/Repository-Event--Driven--Authentication__System-2563EB?style=for-the-badge&labelColor=0B0F19&logo=github&logoColor=38BDF8" alt="Event-Driven Authentication Repository" /></a>
  <a href="https://github.com/Kata-rahul15/Rahul-Portfolio"><img src="https://img.shields.io/badge/Portfolio-Case_Study-1E293B?style=for-the-badge&labelColor=0B0F19&logo=react&logoColor=36D399" alt="Portfolio Case Study" /></a>
</p>

---

### 3. Fake News Detection System

<a href="https://github.com/Kata-rahul15/fake-news-backend">
  <img src="assets/projects/card-fakenews.svg" width="100%" alt="Fake News Detection System — Spring Boot JWT/RBAC Backend, FastAPI ML Service, and React Client" />
</a>

> Three-repository polyglot verification platform uniting a **Spring Boot 3.2.3** security & persistence API, a **Dockerized Python FastAPI** multilingual NLP service, and a live **React** frontend.

- **Spring Boot Security & Persistence:** `fake-news-backend` enforces stateless JWT authentication and RBAC over prediction history, community posts/votes/comments, and admin moderation backed by **Supabase PostgreSQL**.
- **Multilingual NLP & Evidence Pipeline:** `fake-news-fastapi-ml` supports raw text, article URL scraping (`BeautifulSoup` + `readability-lxml`), and image OCR (`PaddleOCR` + `Tesseract`) across **English, Hindi, and Telugu** using `DistilBERT`, `IndicBERT`, `MarianMT`, `SentenceTransformers`, `VADER`, and Google Fact Check API.

`Java 17` `Spring Boot 3.2.3` `Spring Security` `JWT` `PostgreSQL (Supabase)` `Python` `FastAPI` `DistilBERT` `IndicBERT` `Docker` `React`

<p>
  <a href="https://fake-news-frontend-ebon.vercel.app/"><img src="https://img.shields.io/badge/Live_Demo-fake--news--frontend.vercel.app-059669?style=for-the-badge&labelColor=0B0F19&logo=vercel&logoColor=36D399" alt="Fake News Detection Live Demo" /></a>
  <a href="https://github.com/Kata-rahul15/fake-news-backend"><img src="https://img.shields.io/badge/Backend-Spring_Boot-2563EB?style=for-the-badge&labelColor=0B0F19&logo=github&logoColor=38BDF8" alt="Fake News Backend" /></a>
  <a href="https://github.com/Kata-rahul15/fake-news-fastapi-ml"><img src="https://img.shields.io/badge/ML_Service-FastAPI-1E293B?style=for-the-badge&labelColor=0B0F19&logo=fastapi&logoColor=36D399" alt="Fake News FastAPI ML" /></a>
  <a href="https://github.com/Kata-rahul15/fake-news-frontend"><img src="https://img.shields.io/badge/Frontend-React-1E293B?style=for-the-badge&labelColor=0B0F19&logo=react&logoColor=38BDF8" alt="Fake News Frontend" /></a>
</p>

<br/>

<img src="assets/section-04-toolkit.svg" width="100%" alt="04 // Technical Toolkit" />

| Domain | Technologies |
| :--- | :--- |
| **Languages** | `Java (Core Java, 8+, 17, 21)` *(Primary)* · `SQL` · `JavaScript` · `HTML` · `CSS` |
| **Frameworks & Libraries** | `Spring Boot` · `Spring MVC` · `Spring Security` · `Spring Data JPA` · `Hibernate ORM` · `Spring AI` |
| **Architecture & Security** | `Microservices Architecture` · `RESTful APIs` · `API Gateway` · `OpenFeign` · `JWT Authentication` · `OAuth2` · `JSON` · `HTTP / HTTPS` |
| **Databases & AI** | `PostgreSQL` · `MySQL` · `Redis` · `pgvector` · `Retrieval-Augmented Generation (RAG)` · `LLM Integration` |
| **Tools & DevOps** | `Git` · `GitHub` · `Docker` · `Maven` · `Postman` |
| **Core Concepts** | `OOP` · `Data Structures & Algorithms` · `Java Collections` · `Exception Handling` · `Multithreading` · `Java Streams` · `Design Patterns (Singleton, Factory, Builder)` · `DBMS` · `Operating Systems` · `SDLC (Agile/Scrum)` |

<br/>

<img src="assets/section-05-credentials.svg" width="100%" alt="05 // Credentials and Education" />

### Credentials & Virtual Experience

| Credential | Issuer | Scope |
| :--- | :--- | :--- |
| **Software Engineering Virtual Experience** | JP Morgan Chase & Co. (Forage) | Practical backend engineering & financial data debugging ([`forage-midas`](https://github.com/Kata-rahul15/forage-midas)) — *virtual experience on Forage, not employment* |
| **Java Full Stack Certification** | Wipro | Core Java, backend services, relational persistence & web development |
| **Foundations of Prompt Engineering** | AWS Educate | Structured LLM prompting foundations applied in Spring AI workflows |
| **Career Edge – Young Professional** | TCS iON | Software engineering readiness & professional fundamentals |

### Education

| Degree | Institution | Period | Score |
| :--- | :--- | :--- | :--- |
| **B.Tech — Computer Science & Engineering** | Vignana Bharathi Institute of Technology, Ghatkesar | 2022 – 2026 | CGPA: 7.88 |
| **XII (Intermediate)** | Sri Chaitanya Junior College, ECIL | 2020 – 2022 | 83% |
| **SSC (Secondary Schooling)** | Balaji High School, Malkajgiri | 2019 – 2020 | GPA: 9.5 |

<br/>

<img src="assets/section-06-activity.svg" width="100%" alt="06 // GitHub Activity and Connect" />

<div align="center">

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Kata-rahul15/Kata-rahul15/output/github-snake-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Kata-rahul15/Kata-rahul15/output/github-snake.svg" />
  <img alt="GitHub contribution snake animation" src="https://raw.githubusercontent.com/Kata-rahul15/Kata-rahul15/output/github-snake-dark.svg" />
</picture>

<br/><br/>

**Open to Java Backend Developer, Spring Boot, and Distributed Systems Software Engineering roles.**

<br/>

<a href="https://github.com/Kata-rahul15/Rahul-Portfolio"><img src="https://img.shields.io/badge/Portfolio-Rahul--Portfolio-2563EB?style=for-the-badge&labelColor=0B0F19&logo=react&logoColor=38BDF8" alt="Portfolio Repository" /></a>
<a href="https://www.linkedin.com/in/kata-rahul"><img src="https://img.shields.io/badge/LinkedIn-Connect-0A66C2?style=for-the-badge&labelColor=0B0F19&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
<a href="https://github.com/Kata-rahul15"><img src="https://img.shields.io/badge/GitHub-Kata--rahul15-1E293B?style=for-the-badge&labelColor=0B0F19&logo=github&logoColor=38BDF8" alt="GitHub" /></a>
<a href="https://leetcode.com/u/kata-rahul/"><img src="https://img.shields.io/badge/LeetCode-kata--rahul-1E293B?style=for-the-badge&labelColor=0B0F19&logo=leetcode&logoColor=36D399" alt="LeetCode" /></a>
<a href="mailto:katarahul8@gmail.com"><img src="https://img.shields.io/badge/Email-katarahul8@gmail.com-059669?style=for-the-badge&labelColor=0B0F19&logo=gmail&logoColor=white" alt="Email" /></a>

</div>
