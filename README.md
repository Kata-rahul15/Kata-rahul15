<a href="https://rahul-kata-dev-portfolio.vercel.app">
  <img src="assets/hero-banner.svg" width="100%" alt="Rahul Kata — Java Backend Developer | Spring Boot, Microservices, Distributed Systems. Engineering resilient backends. Grounding intelligent systems." />
</a>

<p align="center">
  <a href="https://rahul-kata-dev-portfolio.vercel.app"><img src="https://img.shields.io/badge/Portfolio-Live_Site-2563EB?style=for-the-badge&labelColor=0B0F14&logoColor=F8FAFC&logo=vercel" alt="Deployed Portfolio Website" /></a>
  <a href="https://www.linkedin.com/in/kata-rahul"><img src="https://img.shields.io/badge/LinkedIn-kata--rahul-2563EB?style=for-the-badge&labelColor=0B0F14&logoColor=F8FAFC&logo=linkedin" alt="LinkedIn Profile" /></a>
  <a href="https://leetcode.com/u/kata-rahul/"><img src="https://img.shields.io/badge/LeetCode-kata--rahul-151C25?style=for-the-badge&labelColor=0B0F14&logoColor=36D399&logo=leetcode" alt="LeetCode Profile" /></a>
  <a href="mailto:katarahul8@gmail.com"><img src="https://img.shields.io/badge/Email-katarahul8@gmail.com-059669?style=for-the-badge&labelColor=0B0F14&logoColor=F8FAFC&logo=gmail" alt="Email katarahul8@gmail.com" /></a>
</p>

<img src="assets/title-about.svg" width="100%" alt="01 About — Hello, I'm Rahul." />
<img src="assets/about-intro.svg" width="100%" alt="About Rahul Kata: Java Backend Developer, B.Tech CSE at VBIT Ghatkesar (CGPA 7.88), JP Morgan Chase Virtual Experience on Forage. Focus on microservices, ACID concurrency, and Spring AI RAG." />

<img src="assets/title-work.svg" width="100%" alt="02 Selected Work — Systems built to scale." />

<a href="https://github.com/Kata-rahul15/TalentPrep-AI-Power-Career-Platform"><img src="assets/projects/project-talentprep.svg" width="100%" alt="TalentPrep Platform: Integrated AI career platform uniting Spring Cloud Gateway, Authentication, Resume-RAG, Interview, and Payment microservices with React 19." /></a>
<p align="center">
  <a href="https://talent-prep-frontend.vercel.app/"><img src="https://img.shields.io/badge/Live_Demo-talent--prep--frontend.vercel.app-059669?style=for-the-badge&labelColor=0B0F14&logoColor=36D399&logo=vercel" alt="TalentPrep Live Demo" /></a>
  <a href="https://github.com/Kata-rahul15/TalentPrep-AI-Power-Career-Platform"><img src="https://img.shields.io/badge/Repository-TalentPrep_Backend-2563EB?style=for-the-badge&labelColor=0B0F14&logoColor=38BDF8&logo=github" alt="TalentPrep Backend Repository" /></a>
  <a href="https://github.com/Kata-rahul15/TalentPrep-Frontend"><img src="https://img.shields.io/badge/Frontend-TalentPrep_UI-151C25?style=for-the-badge&labelColor=0B0F14&logoColor=38BDF8&logo=react" alt="TalentPrep Frontend Repository" /></a>
  <a href="https://rahul-kata-dev-portfolio.vercel.app"><img src="https://img.shields.io/badge/Portfolio-Case_Study-151C25?style=for-the-badge&labelColor=0B0F14&logoColor=36D399&logo=vercel" alt="Portfolio Case Study" /></a>
</p>

<details>
<summary><b>▸ Expand TalentPrep — Integrated Architecture, 5 Microservices &amp; UI Screenshots</b></summary>

<br/>

**Overview:** TalentPrep is an integrated full-stack career preparation platform combining identity management, resume intelligence, job discovery, real-time interview simulation, Razorpay subscription billing, and AI token-cost accounting behind a React 19 client and reactive Spring Cloud Gateway.

- **API Gateway (`:8080`, Spring Cloud Gateway WebFlux):** Single public HTTP/WebSocket perimeter with fail-closed Redis JWT revocation & user-block checks, double-submit CSRF (`X-XSRF-TOKEN`), trusted identity header injection, external `/internal/**` blocking, and async cold-start wake-up probes (`/api/system/wakeup`).
- **Authentication-Service (`:8081`, Spring Boot `4.0.3`):** Stateless HS256 JWT access tokens (`15m`) and rotating refresh tokens (`7d`) in `HttpOnly` cookies, 6-digit Redis OTP + Brevo email API, Google & GitHub OAuth2, `ROLE_USER`/`ROLE_ADMIN` RBAC, and internal sync endpoints (`/api/auth/internal/**`).
- **Resume-RAG-Service (`:8082`, Spring Boot `4.1.0` + Spring AI `2.0.0`):** Async PDF/DOC/DOCX parsing via Apache Tika (`2.9.2`) + Supabase Storage, Groq LLM profile & ATS diagnostics, `768-dim` Gemini embeddings in PostgreSQL `pgvector`, 5-tool Career Agent, 60/20/20 weighted JD matching, 6-template Resume Builder, and SerpApi Google Jobs with `30m` Redis cache-aside.
- **Interview-Service (`:8083`, Spring Boot `4.1.0` + STOMP WebSocket):** Adaptive multi-round interviews (Technical, Coding, Project, System Design, Behavioral) over `/ws/interviews`, OpenFeign resume context sync, durable async evaluation/follow-up workers with recovery sweeps, Monaco Editor + OnlineCompiler.io execution across 6 runtimes (Java, Python, C++, JS, TS, C), and Web Speech API voice support.
- **Payment-Service (`:8084`, Spring Boot `4.1.0` + Flyway `V1–V6`):** Extensible Strategy/Factory/Adapter billing (V1 implements Razorpay exclusively; Stripe explicitly disabled), idempotent `FOR UPDATE` order claiming & monthly quotas (`Free` 3/3, `Pro` 10/10 ₹499, `Pro Plus` 50/50 ₹999), raw-body `HMAC-SHA256` webhooks, `ai_cost_ledger` ingestion, outbox entitlement/usage sync to Auth-Service, and 9 `@Scheduled` jobs + `ApplicationReadyEvent` startup recovery under PostgreSQL lease locks.

<img src="assets/talentprep-architecture.svg" width="100%" alt="TalentPrep 6-Component Microservices Architecture" />

<table>
  <tr>
    <td width="50%" align="center">
      <a href="https://talent-prep-frontend.vercel.app/"><img src="assets/projects/talentprep-dashboard.png" alt="TalentPrep Candidate Dashboard" /></a>
      <br/><sub><b>Candidate Dashboard</b> — ATS status, interview tracks &amp; job matching</sub>
    </td>
    <td width="50%" align="center">
      <a href="https://talent-prep-frontend.vercel.app/"><img src="assets/projects/talentprep-resume.png" alt="TalentPrep Resume Intelligence Workspace" /></a>
      <br/><sub><b>Resume Intelligence &amp; Career Agent</b> — ATS analysis &amp; pgvector RAG</sub>
    </td>
  </tr>
  <tr>
    <td width="50%" align="center">
      <a href="https://talent-prep-frontend.vercel.app/"><img src="assets/projects/talentprep-interview.png" alt="TalentPrep AI Interview Studio" /></a>
      <br/><sub><b>AI Interview Studio</b> — Adaptive multi-round tracks, voice &amp; code execution</sub>
    </td>
    <td width="50%" align="center">
      <a href="https://talent-prep-frontend.vercel.app/"><img src="assets/projects/talentprep-billing.png" alt="TalentPrep Plans and Pricing" /></a>
      <br/><sub><b>Billing &amp; Razorpay Checkout</b> — 30-day plans with atomic monthly quotas</sub>
    </td>
  </tr>
</table>

**Tech Stack:** `Java 17` `Spring Boot 4.x` `Spring Cloud Gateway` `Spring AI 2.0` `Spring Security` `STOMP WebSocket` `OpenFeign` `PostgreSQL` `pgvector` `Flyway` `Redis` `Apache Tika` `Razorpay` `Docker` `React 19` `TypeScript`

</details>

<br/>

<a href="https://github.com/Kata-rahul15/banking-transaction-system"><img src="assets/projects/project-banking.svg" width="100%" alt="Banking Transaction System: ACID financial backend with PESSIMISTIC_WRITE locks, deterministic lock ordering, and post-commit Kafka audit events." /></a>
<p align="center">
  <a href="https://github.com/Kata-rahul15/banking-transaction-system"><img src="https://img.shields.io/badge/Repository-banking--transaction--system-2563EB?style=for-the-badge&labelColor=0B0F14&logoColor=38BDF8&logo=github" alt="Banking Transaction System Repository" /></a>
  <a href="https://rahul-kata-dev-portfolio.vercel.app"><img src="https://img.shields.io/badge/Portfolio-Case_Study-151C25?style=for-the-badge&labelColor=0B0F14&logoColor=36D399&logo=vercel" alt="Portfolio Case Study" /></a>
</p>

<details>
<summary><b>▸ Expand Banking Transaction System — Concurrency Control, Architecture &amp; Stack</b></summary>

<br/>

**Overview:** High-integrity financial backend engineered in Java 17 and Spring Boot `3.1.5` to guarantee balance consistency under concurrent deposits, withdrawals, and inter-account transfers.

- **Key Features:** Account creation/lookup, `DEPOSIT` / `WITHDRAW` / `TRANSFER` endpoints, transaction audit history (`TransactionRecord`), and Swagger/OpenAPI documentation.
- **ACID & Pessimistic Locking:** Wraps balance updates in declarative `@Transactional` boundaries using `@Lock(LockModeType.PESSIMISTIC_WRITE)` (`findByIdForUpdate`) to eliminate lost updates and negative balances.
- **Deterministic Deadlock Prevention:** Sorts account IDs (`Math.min(fromId, toId)` → `Math.max(fromId, toId)`) prior to locking during transfers, breaking circular-wait conditions across concurrent bidirectional transfers.
- **Precision & Post-Commit Events:** Uses `BigDecimal` arithmetic throughout entities/services and defers Apache Kafka audit publishing via `TransactionSynchronizationManager.registerSynchronization` until `afterCommit` to prevent ghost events on rollback.

**Tech Stack:** `Java 17` `Spring Boot 3.1.5` `Spring Data JPA` `Hibernate` `MySQL` `Apache Kafka` `Springdoc OpenAPI` `Lombok`

</details>

<br/>

<a href="https://github.com/Kata-rahul15/Event-Driven-Authentication_System"><img src="assets/projects/project-auth.svg" width="100%" alt="Event-Driven Authentication System: Multi-module Spring Security backend with stateless JWT cookies, Google/GitHub OAuth2, and Redis OTP/revocation." /></a>
<p align="center">
  <a href="https://github.com/Kata-rahul15/Event-Driven-Authentication_System"><img src="https://img.shields.io/badge/Repository-Event--Driven--Authentication__System-2563EB?style=for-the-badge&labelColor=0B0F14&logoColor=38BDF8&logo=github" alt="Event-Driven Authentication System Repository" /></a>
  <a href="https://rahul-kata-dev-portfolio.vercel.app"><img src="https://img.shields.io/badge/Portfolio-Case_Study-151C25?style=for-the-badge&labelColor=0B0F14&logoColor=36D399&logo=vercel" alt="Portfolio Case Study" /></a>
</p>

<details>
<summary><b>▸ Expand Event-Driven Auth System — Multi-Module Security &amp; Engineering Decisions</b></summary>

<br/>

**Overview:** Multi-module Maven authentication architecture (`auth-service`, `email-service`, `common-events`) built on Java 17 and Spring Boot `4.0.3`, serving as the standalone identity foundation later evolved into TalentPrep's `Authentication-Service`.

- **Stateless JWT & Rotating Refresh Cookies:** Issues HS256 JWT access tokens (`15m`) and persistent rotating refresh tokens (`7d`) via `HttpOnly` `SameSite` cookies with BCrypt password hashing and role-based access control.
- **OAuth2 Social Login:** Configures Google and GitHub OAuth2 authentication with custom success/failure handlers and verified primary-email lookup (`GithubEmail`) for private GitHub profiles.
- **Redis Security & Email Templating:** Manages 6-digit verification/password-reset OTP TTLs and immediate token revocation (`BlacklistService`) in Redis; `auth-service` renders Thymeleaf HTML emails (`verify-otp`, `welcome`, `reset-password`) via `JavaMailSender`, paired with `email-service` (`spring-kafka`) and `common-events` module scaffolding.

**Tech Stack:** `Java 17` `Spring Boot 4.0.3` `Spring Security` `JWT (JJWT)` `OAuth2 (Google & GitHub)` `Redis` `MySQL` `Thymeleaf` `Maven Multi-Module`

</details>

<br/>

<a href="https://github.com/Kata-rahul15/fake-news-backend"><img src="assets/projects/project-fakenews.svg" width="100%" alt="Fake News Detection: Polyglot 3-repo verification platform combining a Spring Boot JWT/RBAC backend with a Dockerized FastAPI multilingual NLP service and React client." /></a>
<p align="center">
  <a href="https://fake-news-frontend-ebon.vercel.app/"><img src="https://img.shields.io/badge/Live_Demo-fake--news--frontend.vercel.app-059669?style=for-the-badge&labelColor=0B0F14&logoColor=36D399&logo=vercel" alt="Fake News Detection Live Demo" /></a>
  <a href="https://github.com/Kata-rahul15/fake-news-backend"><img src="https://img.shields.io/badge/Backend-Spring_Boot-2563EB?style=for-the-badge&labelColor=0B0F14&logoColor=38BDF8&logo=github" alt="Fake News Backend Repository" /></a>
  <a href="https://github.com/Kata-rahul15/fake-news-fastapi-ml"><img src="https://img.shields.io/badge/ML_Service-FastAPI-151C25?style=for-the-badge&labelColor=0B0F14&logoColor=36D399&logo=fastapi" alt="Fake News FastAPI ML Repository" /></a>
  <a href="https://github.com/Kata-rahul15/fake-news-frontend"><img src="https://img.shields.io/badge/Frontend-React-151C25?style=for-the-badge&labelColor=0B0F14&logoColor=38BDF8&logo=react" alt="Fake News Frontend Repository" /></a>
</p>

<details>
<summary><b>▸ Expand Fake News Detection — Polyglot Pipeline, Multilingual NLP &amp; Repositories</b></summary>

<br/>

**Overview:** Three-repository verification platform pairing a stateless JWT-secured Spring Boot API with a Dockerized Python FastAPI NLP service and a deployed React frontend.

- **Spring Boot Security & Persistence (`fake-news-backend`):** Enforces JWT authentication and RBAC over claim verification history, community posts/comments/voting, and admin oversight backed by **Supabase PostgreSQL**.
- **Multilingual NLP & Evidence Pipeline (`fake-news-fastapi-ml`):** Processes raw text, scraped article URLs (`BeautifulSoup` + `readability-lxml`), and image screenshots (`PaddleOCR` + `Tesseract`) across **English, Hindi, and Telugu** using `DistilBERT`, `IndicBERT`, `MarianMT`, `SentenceTransformers`, `VADER`, and Google Fact Check API.
- **Deployed React Client (`fake-news-frontend`):** Live on Vercel (`fake-news-frontend-ebon.vercel.app`) with Tailwind CSS, Radix UI, and interactive analytics.

**Tech Stack:** `Java 17` `Spring Boot 3.2.3` `Spring Security` `JWT` `PostgreSQL (Supabase)` `Python` `FastAPI` `DistilBERT` `IndicBERT` `Docker` `React`

</details>

<img src="assets/title-toolkit.svg" width="100%" alt="03 Toolkit — The tools I reach for." />
<img src="assets/tech-constellation.svg" width="100%" alt="Technical Toolkit across Languages, Frameworks and Libraries, Architecture and Security, Databases and AI, Tools and DevOps, and Core Concepts." />

<img src="assets/title-commits.svg" width="100%" alt="04 Commit Log — A year of building." />

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Kata-rahul15/Kata-rahul15/output/github-snake-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Kata-rahul15/Kata-rahul15/output/github-snake.svg" />
    <img alt="GitHub contribution snake animation" src="https://raw.githubusercontent.com/Kata-rahul15/Kata-rahul15/output/github-snake-dark.svg" />
  </picture>
</p>

<img src="assets/title-credentials.svg" width="100%" alt="05 Credentials and Education — Verified foundations." />

| Credential / Degree | Institution / Issuer | Scope / Details |
| :--- | :--- | :--- |
| **B.Tech — Computer Science & Engineering** | Vignana Bharathi Institute of Technology, Ghatkesar | `2022 – 2026` · CGPA `7.88` *(Class XII: 83%, SSC: GPA 9.5)* |
| **Software Engineering Virtual Experience** | JP Morgan Chase & Co. (Forage) | Backend development & financial data tasks ([`forage-midas`](https://github.com/Kata-rahul15/forage-midas)) — *virtual experience, not employment* |
| **Java Full Stack Certification** | Wipro | Core Java, backend services, relational persistence & web development |
| **Foundations of Prompt Engineering** | AWS Educate | Structured LLM prompting foundations applied in Spring AI workflows |
| **Career Edge – Young Professional** | TCS iON | Software engineering readiness & professional fundamentals |

<img src="assets/title-connect.svg" width="100%" alt="06 Connect — Let's build something reliable." />

<p align="center">
  <a href="https://rahul-kata-dev-portfolio.vercel.app"><img src="https://img.shields.io/badge/Portfolio-Live_Site-2563EB?style=for-the-badge&labelColor=0B0F14&logoColor=F8FAFC&logo=vercel" alt="Deployed Portfolio Website" /></a>
  <a href="https://www.linkedin.com/in/kata-rahul"><img src="https://img.shields.io/badge/LinkedIn-kata--rahul-2563EB?style=for-the-badge&labelColor=0B0F14&logoColor=F8FAFC&logo=linkedin" alt="LinkedIn Profile" /></a>
  <a href="https://github.com/Kata-rahul15"><img src="https://img.shields.io/badge/GitHub-Kata--rahul15-151C25?style=for-the-badge&labelColor=0B0F14&logoColor=38BDF8&logo=github" alt="GitHub Profile" /></a>
  <a href="https://leetcode.com/u/kata-rahul/"><img src="https://img.shields.io/badge/LeetCode-kata--rahul-151C25?style=for-the-badge&labelColor=0B0F14&logoColor=36D399&logo=leetcode" alt="LeetCode Profile" /></a>
  <a href="mailto:katarahul8@gmail.com"><img src="https://img.shields.io/badge/Email-katarahul8@gmail.com-059669?style=for-the-badge&labelColor=0B0F14&logoColor=F8FAFC&logo=gmail" alt="Email katarahul8@gmail.com" /></a>
</p>

<a href="https://rahul-kata-dev-portfolio.vercel.app">
  <img src="assets/footer-signature.svg" width="100%" alt="Rahul Kata — Engineering resilient backends. Grounding intelligent systems." />
</a>
