<div align="center">

<img src="./assets/avatar.png" width="128" height="128" alt="Ahmed Noor" />

# Ahmed Noor

Chemistry Student · Egypt  
Building interactive chemistry lab simulations & educational web apps with **AI coding agents** (**Google Antigravity**, **Gemini**, **OpenAI Codex**) and **Google Cloud**.

[![Live App](https://img.shields.io/badge/Live_App-Chemistry_Labs-4285F4?style=for-the-badge&logo=googlecloud&logoColor=white)](https://chemistry-labs-319593953315.europe-west1.run.app)
[![Short Link](https://img.shields.io/badge/Short_Link-GitHub_Pages-181717?style=for-the-badge&logo=github&logoColor=white)](https://ahmednoormk.github.io/chemlab/)

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Ahmed_Nour-0A66C2?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/ahmed-nour-39a005410)
[![Telegram](https://img.shields.io/badge/Telegram-@S7lpmoz-26A5E4?style=for-the-badge&logo=telegram&logoColor=white)](https://t.me/S7lpmoz)
[![Facebook](https://img.shields.io/badge/Facebook-Ahmed_Nour-1877F2?style=for-the-badge&logo=facebook&logoColor=white)](https://www.facebook.com/ahmed.nour.230063)
[![Gmail](https://img.shields.io/badge/Gmail-s7lpmooz@gmail.com-EA4335?style=for-the-badge&logo=gmail&logoColor=white)](mailto:s7lpmooz@gmail.com)

</div>

---

## Selected Project — Chemistry Practical Labs (`معامل الكيمياء العملية`)

An Arabic RTL virtual chemistry laboratory built for undergraduate chemistry students across **4 academic years (8 terms · 12 practical labs)** to practice real practical exam procedures from mobile or desktop.

- **Live Platform:** https://chemistry-labs-319593953315.europe-west1.run.app
- **Short Portal:** https://ahmednoormk.github.io/chemlab/
- **Source Code:** Private repository (`Ahmednoormk/chemistry`); the full live app is open to test.

<p align="center">
  <img src="./assets/preview_dashboard.png" width="230" alt="Year Dashboard (Dark Mode)" />
  &nbsp;&nbsp;
  <img src="./assets/preview_titration.png" width="230" alt="Titration Burette & Meniscus Lens" />
  &nbsp;&nbsp;
  <img src="./assets/preview_organic.png" width="230" alt="Organic Chemistry Lab (Dark Mode)" />
</p>

### How to Try It
1. Open the [live app](https://chemistry-labs-319593953315.europe-west1.run.app) (or via [ahmednoormk.github.io/chemlab](https://ahmednoormk.github.io/chemlab/)).
2. Tap **`الدخول كزائر`** (Guest Mode) for instant access — or create a student account with name, phone number, and academic year.
3. Pick any lab to run qualitative tests (`T1–T5`), pour reagents from 3D glass bottles, heat samples on the Bunsen burner, titrate drop-by-drop to the endpoint, or start a 20-minute timed practical exam.

### Key Capabilities
- **Curriculum Coverage:** 12 practical labs across 4 years covering organic qualitative analysis, inorganic cation/anion schemes, volumetric titration (acid-base, redox, complexometric), organic synthesis, and physical/kinetics labs.
- **60fps Canvas Glassware Simulation:** Borosilicate burette with 3D concave meniscus and `0.01 mL` magnifier lens, conical flask with indicator-accurate color transitions (`Ph.Ph`, `M.O`, `E.B.T`, `KMnO₄`), 3D glass reagent bottles, Bunsen burner heating with steam & inner-wall condensation (`52–100°C`), ice bath (`0–5°C`), and side-by-side tube comparison (`T1–T5`).
- **Procedural Web Audio:** Real-time synthesized lab sound effects (drops, pouring, effervescence fizz, flame roar, glass swirl, and endpoint chime) using the Web Audio API with zero external audio files.
- **Cloud Backend, Exams & Privacy:** Node.js 22 + Express on **Google Cloud Run (`europe-west1`)** with **Cloud Firestore Enterprise** for student accounts, automatic lab-state saving, 20-minute timed exams, spoiler-free result sharing, and per-year leaderboards with a 1-click privacy opt-out.
- **Security:** Salted `scrypt` password hashing, signed `HttpOnly` session cookies, server-signed single-use anti-bot verification challenges + honeypot, IP rate limiting, CSP/HSTS headers, zero-PII public leaderboards, and a protected instructor analytics dashboard.
- **Mobile-First UX:** Direct-to-Year dashboard, Explore Other Labs mode, Dark Mode studio theme, 3-level font scaling, endpoint haptic feedback toggle, and native mobile Back (`popstate`) support.

### System Architecture

```mermaid
flowchart LR
    U["Student Browser (Mobile / Desktop)<br/>60fps HTML5 Canvas + Web Audio"] -->|HTTPS + Signed HttpOnly Cookie| CR["Google Cloud Run (europe-west1)<br/>Node.js 22 + Express Security Layer"]
    CR --> FS[("Cloud Firestore Enterprise<br/>students · lab_states · exam_attempts · leaderboards")]
    GH["GitHub Pages Portal<br/>ahmednoormk.github.io/chemlab"] -.->|Instant Redirect| CR
```

### Real Issues Caught & Fixed While Directing AI
- **Chemistry Accuracy:** Caught and corrected unrealistic titration overshoot colors (`E.B.T` turning hot pink instead of deep blue, `KMnO₄` burette liquid color, and premature indicator tinting before indicator addition).
- **Student Privacy:** Added an opt-out toggle in student profiles so students who prefer not to display their names on public per-year leaderboards stay hidden while keeping their private exam history.
- **Mobile Contrast & Security:** Audited Dark Mode canvas readability across all 12 labs on mobile viewports, hardened password storage with salted `scrypt`, and bound student API requests to signed `HttpOnly` cookies.

---

## How I Build

- **Domain, Product & QA (My Role):** As an undergraduate chemistry student, I own the 4-year curriculum structure, reaction logic, indicator color accuracy, UI/UX direction, and end-to-end mobile testing across every experiment.
- **AI-Assisted Engineering:** I direct modern AI coding agents (**Google Antigravity**, **Gemini**, **OpenAI Codex**) through iterative architecture, HTML5 Canvas simulation, Web Audio synthesis, security hardening, and **Google Cloud** deployment.

---

## Tools & Stack

| Area | Tools |
|---|---|
| **AI Coding Agents** | Google Antigravity, Gemini, OpenAI Codex |
| **Frontend & Simulation** | HTML5 Canvas, JavaScript, Tailwind CSS, Web Audio API |
| **Backend & Cloud** | Node.js 22, Express, Google Cloud Run (`europe-west1`), Cloud Firestore |
| **Security** | `scrypt` hashing, HMAC-signed `HttpOnly` cookies & anti-bot challenges, CSP/HSTS, rate limiting |
| **Hosting & Source** | Google Cloud Run, GitHub, GitHub Pages |

---

## Repositories

| Repository | Visibility | Description |
|---|---|---|
| `chemistry` | Private | Chemistry Practical Labs full-stack web application |
| [`chemlab`](https://github.com/Ahmednoormk/chemlab) | Public | GitHub Pages redirect portal ([ahmednoormk.github.io/chemlab](https://ahmednoormk.github.io/chemlab/)) |
| [`arabic-chemistry-lab-glossary`](https://github.com/Ahmednoormk/arabic-chemistry-lab-glossary) | Public | Open-source Arabic–English undergraduate chemistry lab glossary (glassware, indicators & reagents) |
