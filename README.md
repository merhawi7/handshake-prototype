# Handshake Prototype — Verified Eligibility & Role Activity Filters

A single-screen interactive prototype built for the **Build Your Take on a Handshake Feature** challenge. It addresses a common student pain point on Handshake: spending time tailoring a resume and filling out an application only to discover hidden visa-sponsorship or security-clearance blockers on the final screening step—or applying to stale listings that recruiters haven't reviewed in weeks.

> **Disclaimer:** This is a standalone UI/UX prototype populated entirely with made-up student personas, synthetic recruiter activity, and fictional job metadata. It does not connect to real Handshake accounts or APIs.

---

## 1. What It Does and How to Run It

### What the Prototype Solves
- **Upfront Eligibility Filter Pills:** Adds one-click toggles directly above the Jobs feed for **Visa Sponsorship Verified**, **No Security Clearance**, **OPT / CPT Friendly**, and **Active Hiring (Reviewed < 7d)**.
- **Pre-Apply Reality Check Card:** Surfaces verified authorization requirements and recruiter review freshness right inside the sticky job detail header before a student clicks *Quick Apply*.
- **Interactive Persona & State Testing:** Clicking the top-right synthetic student badge (**Jordan Vance — F-1 / OPT** vs. **US Citizen**) dynamically updates eligibility warnings inside the detail pane and pre-apply modal. Also includes **Simulate Loading** (skeleton shimmer) and **Empty** states.

### How to Run Locally
No build step or package installation is required:
1. Clone or download this repository.
2. Open `index.html` directly in any modern browser (Chrome, Edge, Firefox, Safari), or serve it locally:
   ```bash
   python -m http.server 8080
   ```
3. Visit `http://localhost:8080` in your browser.

---

## 2. How I Worked with AI

- **Tools Used:** Gemini was used to brainstorm student pain points, structure the single-file HTML/CSS/JS prototype, and draft documentation.
- **Rules I Followed When Working with an Agent:**
  1. **Zero Real PII:** Never use real student names, personal resumes, or scraped Handshake recruiter messages—only invented personas (*Jordan Vance* at *Buckeye State University*).
  2. **Scope Discipline:** Keep the prototype focused on one high-leverage screen (the student Jobs search and detail view) rather than building half-working multi-page flows.
  3. **Visual Fidelity First:** Match Handshake's light-mode header, electric-lime brand accent (`#D2F801`), clean card borders, and split-pane layout before adding custom badges.
- **One AI Output I Changed and Why:**
  - *What changed:* An initial draft placed a dark navigation bar at the top and buried the eligibility details inside a collapsible accordion below the job description.
  - *Why:* Current student Handshake screens use a crisp white top bar with the lime square `h` mark, and burying sponsorship details in an accordion defeats the goal of preventing wasted effort. I switched to the light top bar and pinned the **Pre-Apply Reality Check** card directly beneath the job header.

---

## 3. One Choice in My Code

- **Zero-Dependency Vanilla HTML/CSS/JS with a Single State Object:** Instead of introducing React, Vite, or a bundler that could complicate GitHub Pages deployment, the entire prototype lives in a single self-contained `index.html` driven by a central `state` object (`search`, `filters`, `selectedJobId`, `needsSponsorship`, `appliedIds`, `loading`). Every filter toggle, profile switch, or search input updates `state` and deterministically re-renders the list and detail pane, making the code easy to inspect and instant to host on GitHub Pages.

---

## 4. Assumptions I Made

- **Structured Employer Metadata:** Assumes employers or university career-center integrations can provide structured boolean flags for visa sponsorship, CPT/OPT support, and security clearance requirements at posting time.
- **Recruiter Activity Telemetry:** Assumes Handshake can expose coarse, privacy-safe freshness signals (such as `"Reviewed 2 days ago"`) derived from employer applicant-review timestamps without exposing individual recruiter identities.
- **Synthetic Data Scope:** Company names (Stripe, Palantir, Datadog, NVIDIA, Figma, Cloudflare) are used purely as recognizable examples alongside invented internship descriptions, pay rates, and response metrics.
