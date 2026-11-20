<div align="center">

  <h1>Masoud Maghsoudi</h1>
  <p><strong>Mobile & Systems Software Engineer | B.Sc. Computer Engineering</strong></p>
  <p>Specializing in <strong>Offline-First Architectures</strong>, <strong>Real-Time Voice AI Streaming</strong>, and Production-Grade Cross-Platform Engineering with Flutter & Cloud-Native Backends.</p>

  <p>
    <a href="https://www.linkedin.com/in/masoud-maghsodi-81a1b9207"><img src="https://img.shields.io/badge/LinkedIn-0077B5?style=flat-square&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
    <a href="mailto:magsodi333@gmail.com"><img src="https://img.shields.io/badge/Email-D14836?style=flat-square&logo=gmail&logoColor=white" alt="Email" /></a>
    <img src="https://img.shields.io/badge/Location-Tehran%20%7C%20Miandoab%2C%20Iran-blue?style=flat-square" alt="Location" />
    <img src="https://img.shields.io/badge/Status-Open%20to%20EU%20Opportunities-success?style=flat-square" alt="Status" />
  </p>

</div>

---

### ⚡ Technical Summary

I am a Software Engineer with over 60,000+ lines of production-grade code authored across mobile clients, serverless edge functions, and backend services. My engineering philosophy centers on **architectural resilience** — crafting applications that continue to operate seamlessly across intermittent or offline network conditions, streaming low-latency real-time telemetry, and maintaining strict Zero-Trust database isolation.

* 📦 **Offline-First Synchronization:** Engineered production data pipelines using **Drift (Type-safe SQLite)**, **Isar**, and **Hive**, powered by a custom **Outbox Pattern** with persistent mutation queues, UUID idempotency, and automated exponential-backoff retries.
* 🎙️ **Real-Time Voice & AI Integration:** Built low-latency full-duplex **WebSocket** streaming channels connecting Flutter clients directly to the **Gemini Live API** with heartbeat keepalive resilience and serverless cascade quota routing.
* 🛡️ **Cloud & Zero-Trust Security:** Authored 16+ production **PostgreSQL migrations** on Supabase enforcing granular Row-Level Security (RLS) policies, database triggers, and serverless **TypeScript Edge Functions** with prompt-injection defense guardrails.
* 🚀 **DevOps & Testing Rigor:** Automated CI/CD pipelines in **GitHub Actions** executing native SQLite unit/widget/integration test suites (30+ test files), automated Codecov reporting, remote Linux/SSH Docker deployments, and keystore-signed release builds with code obfuscation.

---

### 🛠️ Core Technical Competencies

```text
┌───────────────────────────────┬─────────────────────────────────────────────────────────────┐
│ Category                      │ Technologies & Frameworks                                   │
├───────────────────────────────┼─────────────────────────────────────────────────────────────┤
│ Languages & Core              │ Dart (v3.x), JavaScript (ES6+), TypeScript, SQL, C/C++, HTML5│
│ Mobile & Frontend             │ Flutter (Android, iOS, Web PWA), Vite, Responsive Design   │
│ State Management              │ Riverpod (v2/v3 with Code-Gen & Notifiers), BLoC, GetX     │
│ Local Storage & Databases     │ Drift (Type-Safe SQLite), Isar (NoSQL), Hive, GetStorage    │
│ Cloud, BaaS & Microservices   │ Supabase (PostgreSQL, RLS, Edge Functions), Node.js, Express│
│ Real-Time, Audio & AI         │ WebSockets (ws), Gemini Live API, Generative AI SDK, Audio │
│ Graphics & Document Engines   │ PDF Generation Engine (pdf), fl_chart, shamsi_date, Matrix4 │
│ DevOps, Testing & Systems     │ GitHub Actions, Docker & Compose, flutter_test, mocktail,   │
│                               │ Linux (Ubuntu/Debian, Bash), WireGuard & Gateway IP Routing │
└───────────────────────────────┴─────────────────────────────────────────────────────────────┘
```

---

### 🌟 Featured Flagship Projects

#### 1. [MaxGym — Athlete Management & Coaching Platform (v2.0.0 Ultra Edition)](https://github.com/MasoudMaghsodi/MaxGym)
> **Production Cross-Platform Platform (Mobile & Web PWA) | 38,000+ LOC | Solo Architect & Developer**
* **Architectural Migration:** Spearheaded complete database transition from an initial Isar NoSQL architecture (v1) to a type-safe **Drift (SQLite)** relational database with dual native and web storage adapters.
* **Cloud & Edge Infrastructure:** Authored 16 PostgreSQL migrations enforcing Zero-Trust Row-Level Security (RLS) on Supabase. Deployed **TypeScript Edge Functions** featuring cascade quota routing across Google Gemini models and prompt-injection defense guardrails.
* **Rich Modules & PDF Engine:** Built a publication-grade PDF generation engine (`pdf`) with parallel asset caching, an in-app Telegram-style messaging system with delivery receipts (`✓✓`), Jalali calendar analytics (`shamsi_date` + `fl_chart`), and 3D spatial widgets (`Matrix4`).
* **Automated CI/CD:** Orchestrated GitHub Actions pipelines running native SQLite automated test suites (11 test files), keystore-signed obfuscated Android APK production builds (`--obfuscate`), and zero-cache PWA deployments.

#### 2. [LingoSync — Enterprise Offline-First Language Learning Platform](https://github.com/MasoudMaghsodi/lingo_sync)
> **B.Sc. Undergraduate Thesis (Grade: 20.00 / 20.00) | 24,900+ LOC | Solo Full-Stack Engineer**
* **Offline-First Resilience:** Engineered an asynchronous **Outbox Pattern** (`outbox_sync_service.dart`) utilizing Hive to persist client mutations locally, providing transactional reliability and automatic cloud synchronization to Supabase upon reconnection.
* **Real-Time AI Voice Streaming:** Built a low-latency, full-duplex WebSocket audio streaming pipeline connecting Flutter directly to the **Gemini Live API** via a Dockerized Node.js service (`mentor-server.js`).
* **Clean Architecture & DevOps:** Structured across feature-first domain-driven design (DDD) layers using Riverpod code-generation. Verified by 18 test suites (1,400+ lines of test code) and automated GitHub Actions CI/CD with remote server SSH deployment.

#### 3. [Dibadnd — Deals & E-Commerce Discovery Platform](https://github.com/MasoudMaghsodi/Dibadnd)
> **Commercial Client MVP | Fast-Paced 10-Day Sprint Delivery | Team Collaboration**
* Engineered core navigation workflows across 5 distinct application tabs utilizing **GetX** (`BottomNavigationController`) and persistent local storage with `GetStorage`.
* Built responsive deal listings and interactive product details featuring custom `SliverAppBar` scrolling effects, star rating components, and asynchronous user onboarding forms via Dio connecting to a RESTful backend (`dibadnd.uz`).

#### 4. [EsignCo — E-Commerce Mobile Client](https://github.com/MasoudMaghsodi/esignco)
> **Commercial Mobile MVP Client | Team Collaboration**
* Developed the complete responsive Home experience utilizing the **BLoC pattern** (`flutter_bloc`), integrating promotional carousels (`carousel_slider`), categorical product grids, video playback (`video_player`), and localized Persian typography.
* Integrated secure SMS two-factor authentication consuming REST endpoints via Dio, with dependency injection through `GetIt` and functional error handling using `Dartz` (`Either`).

---

### 🎓 Education, Leadership & Certifications

* **Bachelor of Science (B.Sc.) in Computer Engineering** — Payame Noor University *(2021 – 2026)*
  * **Final Thesis (Grade: 20.00 / 20.00):** *LingoSync — Offline-First AI Language Learning Platform*
  * **Academic Internship (Grade: 20.00 / 20.00):** *Campus Fiber-Optic Link Commissioning & Gateway Routing*
  * **Final-Semester GPA:** 17.07 / 20.00
* **Harvard University / CS50x Certificate (2022):** Verified credential in Computer Science fundamentals, data structures, algorithms, C, Python, SQL, and web architecture. [Verification Link](https://cs50.harvard.edu/certificates/4cca402f-d5d5-4b0e-8f93-bfdbddd01042)
* **Technical & Instructional Team Member — CS50x Iran (2022):** Assisted participants in debugging programming assignments and mentored students in algorithmic problem-solving.
* **Former Studio Developer & IT Assistant — Plannet Innovation Center (2022 – 2024):** Developed public-fitness step-tracking MVPs (Flutter) and BRTFood web ordering pilots at Azadi Innovation Factory, while maintaining studio Linux server infrastructure.

---

<div align="center">
  <sub>Designed with precision & engineered with integrity. © Masoud Maghsoudi</sub>
</div>
