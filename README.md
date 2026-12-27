<!--
  GitHub profile README for RathoreSuhan
  Visual direction: graphite + amber / engineering notebook.
  Replace or remove any section as your projects and goals evolve.
-->

<div align="center">
  <img
    src="https://capsule-render.vercel.app/api?type=waving&color=0:0B1118,100:263445&height=190&section=header&text=SUHAN%20KUMAR%20SINGH&fontSize=40&fontColor=F2C36B&fontAlignY=38&desc=SOFTWARE%20ENGINEERING%20%2F%20FULL-STACK%20%2F%20APPLIED%20AI&descSize=14&descColor=D8E0E8&descAlignY=60&animation=fadeIn"
    width="100%"
    alt="Suhan Kumar Singh — Software Engineering, Full Stack and Applied AI"
  />
</div>

<p align="center">
  <sub>
    <b>DOSSIER INDEX</b> &nbsp;·&nbsp;
    <a href="#sec-01">01 Profile</a> ·
    <a href="#sec-02">02 Featured Work</a> ·
    <a href="#sec-02-5">02.5 Under the Hood</a> ·
    <a href="#sec-03">03 Toolkit</a> ·
    <a href="#sec-04">04 Problem Solving</a> ·
    <a href="#sec-05">05 Milestones</a> ·
    <a href="#sec-06">06 GitHub Activity</a> ·
    <a href="#sec-07">07 Connect</a> ·
    <a href="#sec-08">08 Now &amp; Next</a> ·
    <a href="#sec-09">09 Colophon</a>
  </sub>
</p>

---

<a id="sec-01"></a>

## `01 / PROFILE` — Engineer's mindset

I'm a Computer Science undergraduate, focused on **Java backend engineering, full-stack application development, and practical AI integrations**.

I enjoy engineering the complete path from an idea to a working product: understanding the problem, designing REST APIs and data models, implementing secure workflows, integrating external services, testing edge cases, and deploying the application.

- **Currently building with:** Java, Spring Boot, React, PostgreSQL, Redis and REST APIs.
- **Engineering interests:** Backend architecture, authentication and authorization, database design, caching, API reliability, and AI-enabled products.
- **Problem solving:** Practising DSA across LeetCode, Codeforces and GeeksforGeeks.
- **AI-assisted development:** Used Claude Code, OpenAI Codex, ZCode and Google Antigravity during project development for codebase exploration, implementation support, debugging, refactoring and development workflows, while reviewing and validating the resulting code.

### How I engineer

| Principle | In practice |
|:--|:--|
| **Design for clarity** | SOLID principles, Clean Code, layered architecture and reusable services. |
| **Make workflows reliable** | Transactional workflows, structured error handling, and JUnit 5 + Mockito tests. |
| **Secure by default** | JWT authentication, email OTP verification, Google OAuth 2.0 and role-based access control. |
| **Optimize where it matters** | Database optimization, Redis Cloud caching for read-heavy data, and API rate limiting for abuse protection. |

**Working style:** self-driven team player familiar with Agile/SDLC, focused on building scalable and reliable software.

---

<a id="sec-02"></a>

## `02 / FEATURED WORK` — From idea to deployment

<table>
  <tr>
    <td width="50%" valign="top">
      <h3>🇮🇳 Clean Bharat</h3>
      <p><b>AI-powered civic waste management platform</b></p>
      <p>A civic-tech platform connecting citizens, cleaners and municipal corporations through a transparent reporting-to-cleanup workflow. AI validates garbage reports and checks cleanup evidence; municipal authorities retain the final completion approval.</p>
      <p><b>What I engineered</b></p>
      <ul>
        <li>JWT security, email OTP verification, Google OAuth 2.0 and role-based access for citizen, cleaner, municipal and admin workflows.</li>
        <li>Gemini Vision integration for garbage-image validation and before/after cleanup verification.</li>
        <li>Location-aware duplicate detection using geospatial distance and time-window checks.</li>
        <li>Municipal assignment, cleaner proposals and execution, GPS proof, approval lifecycle and reward generation.</li>
        <li>Community voting, threaded discussions, public cleanup feed, dashboards, badges and leaderboards.</li>
        <li>Redis caching and distributed API rate limiting; JUnit 5 and Mockito tests.</li>
      </ul>
      <p><b>Stack</b><br/>Java 21 · Spring Boot · Spring Security · PostgreSQL · Spring Data JPA · Redis Cloud · React · JWT · Gemini Vision · Cloudinary · OpenFeign · JUnit 5 · Mockito</p>
      <p>
        <a href="https://www.cleanbharat.tech/"><b>↗ Live application</b></a> &nbsp;·&nbsp;
        <a href="https://github.com/RathoreSuhan/waste-management-backend">Backend source</a> &nbsp;·&nbsp;
        <a href="https://github.com/RathoreSuhan/waste-management-frontend">Frontend source</a>
      </p>
    </td>
    <td width="50%" valign="top">
      <h3>🎨 GhibliAI</h3>
      <p><b>AI-powered image generation platform</b></p>
      <p>A full-stack creative application that transforms text prompts and uploaded images into Ghibli-inspired artwork using Stability AI image-generation models.</p>
      <p><b>What I engineered</b></p>
      <ul>
        <li>Text-to-image and image-to-image generation workflows integrated with Stability AI.</li>
        <li>Spring Boot REST API with JWT-based stateless authentication.</li>
        <li>MongoDB persistence for user accounts, generated-image metadata and generation history.</li>
        <li>Owner-scoped history and image retrieval to keep each user's generated content isolated.</li>
        <li>React interface with reusable components and persistent generation history.</li>
        <li>Structured API error responses and explicit handling of upstream generation failures.</li>
      </ul>
      <p><b>Stack</b><br/>Java 21 · Spring Boot · Spring Security · JWT · MongoDB Atlas · React · Tailwind CSS · Stability AI · OpenFeign · REST APIs</p>
      <p>
        <a href="https://www.freeghibhiai.tech/"><b>↗ Live application</b></a> &nbsp;·&nbsp;
        <a href="https://github.com/RathoreSuhan/Ghibli-AI-Art-Generator-Backend">Backend source</a> &nbsp;·&nbsp;
        <a href="https://github.com/RathoreSuhan/Ghibli-AI-Art-Generator-Frontend">Frontend source</a>
      </p>
    </td>
  </tr>
</table>

---

<a id="sec-02-5"></a>

## `02.5 / UNDER THE HOOD` — Architecture & design notes

### Clean Bharat — report → validate → cleanup → approve

```mermaid
flowchart TB
    UI["React client<br/>Citizen · Cleaner · Municipal · Admin"] --> SEC["JWT auth + RBAC<br/>email OTP · Google OAuth 2.0"]
    SEC --> FLOW["Report → municipal assignment → cleaner execution → cleanup proof → approval"]
    FLOW --> PG[("PostgreSQL<br/>transactional workflows")]
    FLOW --> REDIS[("Redis Cloud<br/>cache + API rate limiting")]
    FLOW --> AI["Gemini Vision via OpenFeign<br/>garbage-image + cleanup validation"]
    AI --> CLOUD["Cloudinary<br/>image storage"]
    FLOW --> UI
```

> **Design note:** Gemini Vision validates report images and cleanup evidence; municipal authorities retain the final completion approval.

- **Layered backend:** SOLID principles, Clean Code, layered architecture, reusable services and transactional workflows.
- **Read path & abuse protection:** Redis Cloud caching for read-heavy data and distributed API rate limiting.
- **Coverage:** JUnit 5 + Mockito tests over PostgreSQL-backed workflows.
- **Surface area:** citizen reports, municipal assignment, cleaner lifecycle, admin portal, analytics dashboard, public feed, voting, comments, leaderboards, rewards and badges.

### GhibliAI — prompt → generate → persist

```mermaid
flowchart TB
    UI["React + Tailwind CSS UI<br/>text-to-image · image-to-image"] --> API["Spring Boot REST API<br/>stateless JWT auth"]
    API --> FEIGN["OpenFeign<br/>Stability AI client"]
    FEIGN --> STABILITY["Stability AI APIs"]
    STABILITY --> API
    API --> MONGO[("MongoDB Atlas<br/>accounts · image metadata · history")]
    MONGO --> API
    API --> UI
```

> **Design note:** owner-scoped history isolates each user's generated content and persists across page navigation and revisit sessions.

- **Secure access:** login/signup with stateless JWT authentication.
- **Integration discipline:** OpenFeign service communication with structured API error responses and explicit handling of upstream generation failures.
- **Frontend craft:** responsive UI, reusable React components and optimized API communication.

### Engineering decisions at a glance

| Decision | Why it matters |
|:--|:--|
| **AI validation + human approval** | Automated image checks catch invalid submissions while municipal authorities keep the final call. |
| **Redis cache + rate limiting** | Keeps read-heavy endpoints fast and protects the API from abuse. |
| **Layered, transactional backend** | Keeps business rules testable, services reusable and multi-step workflows consistent. |
| **Owner-scoped MongoDB history** | Keeps generated content isolated per user and persistent across visits. |

---

<a id="sec-03"></a>

## `03 / ENGINEERING TOOLKIT` — Technologies behind the builds

<p align="center"><b>LANGUAGES</b></p>
<p align="center">
  <img src="https://skillicons.dev/icons?i=cpp,java,js&theme=dark&perline=8" alt="C++, Java and JavaScript logos" />
</p>

<p align="center"><b>BACKEND & API DEVELOPMENT</b></p>
<p align="center">
  <img src="https://skillicons.dev/icons?i=spring,hibernate,maven,postman&theme=dark&perline=8" alt="Spring, Hibernate, Maven and Postman logos" />
</p>

<p align="center"><b>FRONTEND DEVELOPMENT</b></p>
<p align="center">
  <img src="https://skillicons.dev/icons?i=react,html,css,tailwind,bootstrap&theme=dark&perline=8" alt="React, HTML, CSS, Tailwind CSS and Bootstrap logos" />
</p>

<p align="center"><b>DATABASES & CACHING</b></p>
<p align="center">
  <img src="https://skillicons.dev/icons?i=postgres,mongodb,mysql,redis&theme=dark&perline=8" alt="PostgreSQL, MongoDB, MySQL and Redis logos" />
</p>

<p align="center"><b>DEVELOPER TOOLS</b></p>
<p align="center">
  <img src="https://skillicons.dev/icons?i=git,github,idea,vscode&theme=dark&perline=8" alt="Git, GitHub, IntelliJ IDEA and Visual Studio Code logos" />
</p>

<p align="center"><b>AI-ASSISTED DEVELOPMENT TOOLS</b></p>
<p align="center">
  <img src="https://img.shields.io/badge/Claude_Code-1B1B1B?style=for-the-badge&logo=anthropic&logoColor=D97757" alt="Claude Code logo" />
  <img src="https://img.shields.io/badge/OpenAI_Codex-1B1B1B?style=for-the-badge&logo=openai&logoColor=FFFFFF" alt="OpenAI Codex logo" />
  <img src="https://img.shields.io/badge/ZCode-1B1B1B?style=for-the-badge&logo=visualstudiocode&logoColor=9EDBD2" alt="ZCode development tool" />
  <img src="https://img.shields.io/badge/Google_Antigravity-1B1B1B?style=for-the-badge&logo=google&logoColor=4285F4" alt="Google Antigravity logo" />
</p>

| Domain | Tools & technologies |
|:--|:--|
| **Languages** | C++, Java, JavaScript, SQL |
| **Backend engineering** | Spring Boot, Spring Security, Spring Data JPA, Hibernate, REST APIs, JWT, OpenFeign, Maven |
| **Frontend** | React.js, JavaScript, HTML5, CSS3, Tailwind CSS, Bootstrap |
| **Databases & caching** | PostgreSQL, MongoDB, MySQL, Redis Cloud |
| **AI & integrations** | Google Gemini Vision, Stability AI, Cloudinary, Google OAuth 2.0 |
| **Testing & tools** | JUnit 5, Mockito, Postman, Git, GitHub, IntelliJ IDEA, VS Code |
| **AI-assisted development** | Claude Code, OpenAI Codex, ZCode, Google Antigravity |
| **Computer science** | Data Structures & Algorithms, OOP, DBMS, Operating Systems, Computer Networks |
| **Engineering practices** | SOLID principles · Clean Code · layered architecture · reusable services · transactional workflows · database optimization · Agile/SDLC |

---

<a id="sec-04"></a>

## `04 / PROBLEM SOLVING` — Consistency over shortcuts

<div align="center">
  <a href="https://leetcode.com/u/SuhanKumarSingh/">
    <img width="49%" src="https://leetcard.jacoblin.cool/SuhanKumarSingh?theme=dark&font=Baloo%202&ext=heatmap" alt="Live LeetCode statistics and activity heatmap" />
  </a>
  <a href="https://codeforces.com/profile/suhanrobust733">
    <img width="49%" src="https://codeforces-readme-stats.vercel.app/api/card?username=suhanrobust733" alt="Codeforces profile statistics" />
  </a>
</div>

<div align="center">
  <a href="https://leetcode.com/u/SuhanKumarSingh/">LeetCode profile</a> &nbsp;·&nbsp;
  <a href="https://codeforces.com/profile/suhanrobust733">Codeforces profile</a> &nbsp;·&nbsp;
  <a href="https://codolio.com/profile/RathoreSuhan">Codolio — combined coding portfolio</a>
</div>

**Problem-solving snapshot**

- **800+** problems solved across LeetCode, Codeforces and GeeksforGeeks (resume figure).
- **LeetCode:** 1700+ contest rating (resume figure); live profile card above shows current platform data.
- **Codeforces:** 1200+ rating · Pupil (resume figure); live profile card above shows current platform data.

---

<a id="sec-05"></a>

## `05 / MILESTONES` — Learning backed by outcomes

| Achievement | Result |
|:--|:--|
| **NPTEL · IIT Kharagpur — Cloud Computing** | Silver Elite · 77% · Top 5% nationwide |
| **AMCAT Assessment** | 90th among 5,000+ students |
| **Microsoft Bhashini Hackathon 2024** | Led the team through the Ideation Round |
| **Competitive programming** | 800+ problems solved across platforms |

---

<a id="sec-06"></a>

## `06 / GITHUB ACTIVITY`

<div align="center">
  <img width="49%" src="https://github-readme-stats.vercel.app/api?username=RathoreSuhan&show_icons=true&hide_border=true&bg_color=101827&title_color=9EDBD2&icon_color=F2C36B&text_color=E5EDF5&rank_icon=github" alt="GitHub contribution and repository statistics" />
  <img width="49%" src="https://github-readme-stats.vercel.app/api/top-langs/?username=RathoreSuhan&layout=compact&hide_border=true&bg_color=101827&title_color=9EDBD2&text_color=E5EDF5&langs_count=8" alt="Most used programming languages on GitHub" />
  <br/>
  <img width="96%" src="https://github-readme-streak-stats.herokuapp.com/?user=RathoreSuhan&hide_border=true&background=101827&ring=9EDBD2&fire=F2C36B&currStreakLabel=9EDBD2&sideLabels=E5EDF5&dates=9AA8B8" alt="GitHub contribution streak" />
</div>

### Contribution graph

<div align="center">
  <img width="96%" src="https://github-readme-activity-graph.vercel.app/graph?username=RathoreSuhan&bg_color=101827&color=E5EDF5&line=9EDBD2&point=F2C36B&area=true&hide_border=true" alt="GitHub contribution activity graph" />
</div>

### Repository map

| Repository | What lives there |
|:--|:--|
| [`waste-management-backend`](https://github.com/RathoreSuhan/waste-management-backend) | Clean Bharat Spring Boot API — auth, RBAC, AI validation, Redis caching and rate limiting. |
| [`waste-management-frontend`](https://github.com/RathoreSuhan/waste-management-frontend) | Clean Bharat React client for citizen, cleaner, municipal and admin workflows. |
| [`Ghibli-AI-Art-Generator-Backend`](https://github.com/RathoreSuhan/Ghibli-AI-Art-Generator-Backend) | GhibliAI Spring Boot API — JWT auth, Stability AI integration and MongoDB history. |
| [`Ghibli-AI-Art-Generator-Frontend`](https://github.com/RathoreSuhan/Ghibli-AI-Art-Generator-Frontend) | GhibliAI React + Tailwind CSS interface for text-to-image and image-to-image generation. |

---

<a id="sec-07"></a>

## `07 / CONNECT`

I'm always interested in thoughtful engineering discussions, collaborative projects, and opportunities to build useful software.

<div align="center">
  <a href="https://www.linkedin.com/in/suhansingh/"><img src="https://img.shields.io/badge/LINKEDIN-Connect-18212F?style=for-the-badge&logo=linkedin&logoColor=0A66C2" alt="LinkedIn profile" /></a>
  <a href="mailto:suhanrobust733@gmail.com"><img src="https://img.shields.io/badge/EMAIL-suhanrobust733%40gmail.com-18212F?style=for-the-badge&logo=gmail&logoColor=EA4335" alt="Email Suhan" /></a>
  <a href="https://github.com/RathoreSuhan"><img src="https://img.shields.io/badge/GITHUB-RathoreSuhan-18212F?style=for-the-badge&logo=github&logoColor=white" alt="GitHub profile" /></a>
  <a href="https://leetcode.com/u/SuhanKumarSingh/"><img src="https://img.shields.io/badge/LEETCODE-Profile-18212F?style=for-the-badge&logo=leetcode&logoColor=FFA116" alt="LeetCode profile" /></a>
  <a href="https://codeforces.com/profile/suhanrobust733"><img src="https://img.shields.io/badge/CODEFORCES-Profile-18212F?style=for-the-badge&logo=codeforces&logoColor=1F8ACB" alt="Codeforces profile" /></a>
  <a href="https://codolio.com/profile/RathoreSuhan"><img src="https://img.shields.io/badge/CODOLIO-Portfolio-18212F?style=for-the-badge&logo=code&logoColor=9EDBD2" alt="Codolio portfolio" /></a>
</div>

### Ask me about

Spring Boot & REST APIs · JWT / OAuth 2.0 / RBAC · Redis caching & rate limiting · Gemini Vision & Stability AI · React & Tailwind CSS · backend architecture.

---

<a id="sec-08"></a>

## `08 / NOW & NEXT` — Current operating state

```bash
$ whoami
Suhan Kumar Singh · backend & full-stack engineer

$ cat now.txt
building Clean Bharat + GhibliAI
working with Java · Spring Boot · React · PostgreSQL · Redis
focusing on scalable, reliable software and practical AI integrations

$ cat next.txt
seeking a Junior Software Engineer (Trainee) role
open to collaborative projects and engineering conversations
```

---

<a id="sec-09"></a>

## `09 / COLOPHON` — How this dossier is built

- **Design direction:** graphite + amber + mint · engineering dossier.
- **Palette:** `#0B1118` graphite · `#263445` slate · `#F2C36B` amber · `#9EDBD2` mint.
- **Built with:** Markdown · HTML tables · Shields.io · Skill Icons · GitHub Readme Stats · LeetCard · Codeforces Readme Stats · Mermaid.
- **Last updated:** December 2026 · living document.

---

<div align="center">
  <br/>
  <sub><b>THINK CLEARLY · ENGINEER CAREFULLY · BUILD FOR IMPACT</b></sub>
</div>
