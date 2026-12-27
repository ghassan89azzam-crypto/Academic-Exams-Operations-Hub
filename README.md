# Academic & Exams Operations Hub — Interactive Prototype

![Academic & Exams Operations Hub Cover](./cover.jpg)

A **bilingual (English / Arabic)** interactive portfolio case study demonstrating how K–12 academic and examination operations (Grades 7–12) can streamline missed-exam tracking, conflict-free make-up scheduling, international exam readiness, student conduct synchronization, self-service requests, and **Data Wise** operational analytics.

> **Disclaimer:** This is a standalone concept prototype built with **100% synthetic demo data**. It is not affiliated with, endorsed by, or connected to any live school management system or real student records.

---

## Key Features

- **Student Self-Service Portal (`07:00 – 14:20` + After School)**
  - Fast lookup by Student ID with optional **4-digit PIN lock** and **45-second Kiosk auto-logout** for shared school devices.
  - Grades overview, completed vs. missed exams, priority flags (`Normal` / `Urgent` / `Critical`), incomplete subjects matrix, and supervisor escalation alerts (`3+ missed exams` / `No-Shows`).
- **5-Rule Smart Make-up Exam Scheduler**
  - Reads the student timetable (free periods, morning/lunch break, advisory/flex, after school) and automatically blocks conflicts with:
    1. Regular classes
    2. `Lunch Time Detention` and `After School Detention`
    3. Daily make-up exam limits
    4. International exam preparation buffers
    5. Live exam room capacity
- **Digital QR-Style Exam Passes & Printable Status Slips**
  - Instant pass issuance upon booking plus one-click `@media print` Student Status Slips for parent/advisor meetings.
- **International & Standardized Exam Tracker**
  - Dedicated status cards for **O Level, AS, A Level, AP, SAT, and TOEFL** (registration, center, fee/document readiness, deadlines, scores).
- **Discipline, Complaints, Suggestions & Course Drop Workflow**
  - Conduct and detention history synced to the scheduler.
  - Ticketed complaints (with confidential kiosk-hidden mode) and suggestions with target 48h SLA.
  - **Course Drop Requests** with a live **College Requirements Impact Check** for Grades 10–12 core subjects and parent consent confirmation.
- **Officer & Data Wise Analytics Dashboard**
  - Interactive SVG charts (missed exams by subject, by grade, slot adherence, request categories) and live No-Show rate tracking.
  - Attendance grading & No-Show escalation queue, room capacity & invigilator controls, and **zero-IT-wait CSV import/export** with ready templates.

---

## Demo Student IDs

| Student ID | Demo Profile | Scenario |
| :--- | :--- | :--- |
| `2026071` | Tariq Al-Mansoor (`10-A`) | High Risk — 4 missed exams, Lunch & After School Detention conflicts, O Level / AS / SAT / TOEFL |
| `2026082` | Sara Al-Kuwari (`12-B`) | University Track — A Level / AP / SAT / TOEFL, pending Course Drop request |
| `2026093` | Omar Al-Dosari (`8-C`) | Watchlist — 2 missed exams, Lunch Time Detention |
| `2026104` | Lina Haddad (`11-A`) | On Track — 0 missed exams, approved suggestion ticket |
| `2026115` | Yousef Al-Khalidi (`9-B`) | High Risk — 3 missed exams, 2 No-Shows escalated to Conduct Office |

*(Demo PINs match the 4-digit code displayed in the PIN modal when PIN Lock is enabled under Privacy settings.)*

---

## Zero-Dependency Hosting

This prototype is a single self-contained `index.html` file with **zero external CDN dependencies**, built-in **Light & Dark themes**, **EN/AR RTL switching**, and `localStorage` persistence:
- Host instantly on **GitHub Pages** (`Settings → Pages → Deploy from main branch`)
- Or drag-and-drop the folder onto **Netlify Drop** (`app.netlify.com/drop`)

---

## About the Creator

**Ghassan Azzam**  
Academic Administration & Institutional Operations Professional · Doha, Qatar  
13+ years of K–12 operations experience · 1,000+ examination sessions coordinated annually · HarvardX Data Wise (2026) · B.Sc. Business Administration (Summa Cum Laude, 1st in class)

- LinkedIn: [linkedin.com/in/ghassan-azzam-366b38b7](https://linkedin.com/in/ghassan-azzam-366b38b7)
