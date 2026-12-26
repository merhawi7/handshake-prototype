# Handshake Prototype — Verified Eligibility & Role Activity Filters

Live Demo: https://merhawi7.github.io/handshake-prototype/

A single-screen interactive prototype built for the Build Your Take on a Handshake Feature challenge. It addresses a common student pain point on Handshake: spending time tailoring a resume and filling out an application only to discover hidden visa-sponsorship or security-clearance blockers on the final screening step—or applying to stale listings that recruiters haven't reviewed in weeks.

> **Disclaimer:** This is a standalone UI/UX prototype populated entirely with made-up student personas, synthetic recruiter activity, and fictional job metadata. It does not connect to real Handshake accounts or APIs.

## 1. What It Does and How to Run It

### What the Prototype Solves
- **Upfront Eligibility Filter Pills:** One-click toggles above the Jobs feed for **Visa Sponsorship Verified**, **No Security Clearance**, **OPT / CPT Friendly**, and **Active Hiring (Reviewed < 7d)**.
- **Pre-Apply Reality Check Card:** Surfaces verified authorization requirements and recruiter review freshness inside the sticky job detail header before clicking **Quick Apply**.
- **Interactive Persona & State Testing:** Clicking the top-right synthetic student badge (**Jordan Vance — F-1 / OPT** vs. **US Citizen**) dynamically updates eligibility warnings inside the detail pane and pre-apply modal. Includes **Simulate Loading** (skeleton shimmer) and **Empty** states.

### How to Run Locally
No build step or package installation is required:
1. Clone or download this repository.
2. Open `index.html` directly in any modern browser (Chrome, Edge, Firefox, Safari), or serve it locally:
   ```bash
   python -m http.server 8080
