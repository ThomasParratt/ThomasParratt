# Hei, I'm Tom 👋

I am a **Software Engineer** and graduate of **Hive Helsinki**. I build full-stack web applications with a focus on clear structure, automated testing, and reliable setups.

Having gone through the peer-to-peer curriculum at Hive, I bring a solid understanding of programming fundamentals and love applying them to build real-world software solutions.

---

### <img src="https://raw.githubusercontent.com/ThomasParratt/school-system/main/frontend/public/favicon.svg" alt="" width="28" align="center"> Featured Project: Classdesk
Classdesk is a full-stack school management app designed to handle users, courses, class sessions, and enrollments. I built this project to solve real-world administrative headaches based on direct feedback from students and staff at a local language school.

* **Status:** Core features complete and covered by integration tests; not yet deployed to production. Currently hardening it for real-world use.
* **Repository:** [ThomasParratt/school-system](https://github.com/ThomasParratt/school-system)
* **The Architecture:** Single Page Application built with **Vite + React** paired with a **Node.js** REST API backend.
* **Data Layer:** Database schema designed in **PostgreSQL** (using Prisma) with separate dashboards and permissions for Administrators, Instructors, and Students.
* **Account Security:** New accounts must replace the password an administrator set for them on first login. Until then, the API refuses every other request.
* **Scheduling Rules:** Every new or moved lesson is checked against the instructor's day: no double booking, none in time off an admin approved, and enough time to travel between locations by public transport or on foot, using Finland's **Digitransit** journey planner (GraphQL) plus a 10-minute buffer. Classrooms can't be double-booked either, and a printable daily room schedule shows every room at a glance.
* **Availability:** Instructors block out time they can't work, once or repeating daily or weekly (kept to the same local time across daylight saving changes), and admins approve it or reject it with a reason the instructor is shown. A badge in the header counts requests awaiting a decision.
* **Day-to-Day Teaching:** Instructors and admins take attendance in each lesson's pop-up, and clicking instructors, students or courses beside the calendar narrows it to their lessons.
* **Contract-First API:** The **OpenAPI** spec is the single source of truth. Every request is validated against it at runtime (auth, roles, params and bodies), the frontend's TypeScript types are generated from it, and the tests check every response against it.
* **DevOps & Testing:** Fully containerized using **Docker Compose** (with health checks in production), so the app runs the same way on my machine as it does anywhere else. **GitHub Actions** runs a **Vitest** integration test suite against a real PostgreSQL database plus frontend lint, build and type checks. Previously deployed to **AWS EC2**.
* **Code Quality:** Git hooks (Husky) run secret scanning, ESLint, type checks and tests before code is pushed, and commits follow Conventional Commits.

#### 🗺️ Next Up on the Roadmap:
* [ ] Secure token storage: move JWTs from localStorage to HttpOnly, SameSite cookies.
* [ ] HTTPS in production.
* [ ] Soft-delete users so deleting one no longer cascades to their courses and sessions.
* [ ] End-to-end tests in a real browser.

---

### <img src="https://raw.githubusercontent.com/ThomasParratt/lease-loop/main/docs/logo.svg" alt="" width="28" align="center"> Hackathon: Lease Loop (Northfina × Hive Helsinki, Nov 2026)
🥇 **Joint winners** of a 24-hour hackathon to build a circular-economy leasing app: one e-bike, laptop or tractor, leased across three lives.

* **Repository:** [ThomasParratt/lease-loop](https://github.com/ThomasParratt/lease-loop) (tag `hackathon-submission` marks the submitted state)
* **What we built:** The full lease lifecycle, from quote, application and signing through monthly invoicing to buyout, return or early exit. Returned items are assessed, refurbished and matched to the next customer on a waiting list, and an asset "passport" tracks each item's lives and the CO₂ and money saved.
* **The Stack:** **Next.js** (App Router) + **TypeScript**, **Prisma** with **SQLite**, **Tailwind CSS** and **Zod**, in four languages (English, Finnish, Swedish and Estonian).
* **Correctness First:** Pricing rules are pure, tested functions: price locked at quote time, VAT taken from each invoice's date, and month-end and leap-year due dates. All ten judging scenarios pass both as table-driven tests and end to end against a real database, and property tests prove the invoices always add up to the quote.
* **Trust:** A tamper-evident audit chain records every state change, and role-based authorization is checked before every action.

---

### <img src="https://raw.githubusercontent.com/ThomasParratt/WordGuesser/main/public/favicon.svg" alt="" width="28" align="center"> Side Project: Hunch (Multiplayer Word Game)
A five-letter word-guessing game where friends race each other online: everyone gets the same hidden word at the same moment, and the fastest solver wins.

* **Play it:** [word-guesser-iota.vercel.app](https://word-guesser-iota.vercel.app) · **Repository:** [ThomasParratt/WordGuesser](https://github.com/ThomasParratt/WordGuesser)
* **Online Races:** Create a room, share its four-letter code, and 2–6 players start together after a 3-2-1 countdown. Small boards show each opponent's progress in colours only, so their letters stay hidden.
* **The Server Is the Authority:** A **Go** server talking over **WebSockets** picks the word, checks every guess and times every player, so the answer never reaches the browser and finishing times can't be faked.
* **Concurrency:** Each room runs in its own goroutine that owns its state. Connections and timers send it events over channels, so rooms need no locks.
* **Testing:** Go integration tests play full games against a real server (lobby rules, scoring, rankings, giving up and rematches) and run under the race detector.
* **The Stack:** **React**, **Vite** and **Tailwind CSS** on **Vercel**, with the Go server on **Render**. I built the server with an AI coding assistant as a way to learn Go: I made the key design decisions and worked through each part of the code.

---

### 🛠️ Technical Toolbox

#### **Languages & Foundations**
* **Languages:** JavaScript (ES6+), TypeScript, Go, C++, C
* **Core Skills:** Memory management, Object-Oriented Programming (OOP), Data Structures & Algorithms

#### **Frontend & Web UI**
* **Frameworks & Tools:** React.js, Next.js, React Native, Vite, HTML5 / CSS3 / TailwindCSS
* **API Integration:** OpenAPI, RESTful APIs, GraphQL, WebSockets

#### **Backend & Databases**
* **Runtimes & Frameworks:** Node.js, Express, Prisma ORM, Zod
* **Testing & Security:** Vitest (Unit, Integration & Property-based testing), Go testing with the race detector, Role-Based Access Control (RBAC)
* **Databases:** PostgreSQL, SQLite

#### **DevOps & Cloud**
* **Containerization:** Docker, Docker Compose
* **CI/CD & Workflows:** GitHub Actions, Git / GitHub, Husky, GitHub Copilot
* **Cloud Infrastructure:** AWS (EC2, S3 basics), Vercel, Render

---

### 🏫 The Hive Helsinki Foundation
My education at Hive Helsinki (modeled after École 42) taught me how to learn independently and focus heavily on code quality. Before moving to modern web frameworks, I spent nearly two years building complex systems from scratch without standard libraries:
* **Object-Oriented Programming:** Developed a strong grasp of OOP principles and code organization using **C++**.
* **Systems Programming:** Built a custom Unix shell ([ThomasParratt/minishell](https://github.com/ThomasParratt/minishell)) in C, handling process forks, command piping, and environment variables.
* **Mindset:** Deep autonomy, daily peer code reviews, and strong debugging habits.

---

### 🤝 Let's Connect
I am actively seeking Junior Software Engineer, Trainee, or Full-Stack Developer roles within the Finnish tech ecosystem (Helsinki / Hybrid / Remote).

* 💼 **LinkedIn:** [linkedin.com/in/thomas-parratt-hive](https://www.linkedin.com/in/thomas-parratt-hive/)
* 📧 **Email:** [thomasparratt@gmail.com](mailto:thomasparratt@gmail.com)
