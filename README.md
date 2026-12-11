# QA Release Dashboard — Documentation & User Guide

> **A zero-server, single-file HTML5/JavaScript QA management and release readiness workbench** designed to eliminate fragmented Excel tracking for QA engineers while giving engineering leadership real-time, audit-ready release visibility.

---

## 1. Overview & Architecture

* **Zero-Server Deployment:** Built as a single self-contained HTML file (`qa_release_dashboard.html` / `index.html`) with no backend, build step, or external server dependencies. Runs directly in Chrome, Edge, or any modern Chromium browser.
* **Dual-Audience Design:**
  * **For QA Engineers:** Inline-editable 3-sheet workbench (Jira/Features, Test Cases, Bug Logs) with live 5-tab `.xlsx` sync, sequential ID numbering, and an AI QA Studio.
  * **For Management:** Automated `GO` / `AT RISK` / `NO-GO` readiness verdicts, 5 customizable Quality Gates, Date-Wise Back-Dated Progress Tracking with day-over-day deltas, and one-click PDF/Excel report exports.
* **Privacy & Secret Isolation:** AI API keys are stored strictly in browser `localStorage` (`qa_release_dashboard_ai_keys_v1`) and are automatically scrubbed before any HTML, JSON, or `.zip` export.

---

## 2. Tech Stack & Built-In Capabilities

| Layer | Technologies & Libraries |
| :--- | :--- |
| **UI & Styling** | HTML5, CSS3, Tailwind CSS (CDN), Inter Font, Font Awesome 6 |
| **Theme Engine** | Dual Theme (**Modern Light / SaaS Slate** & **Executive Dark / Linear Obsidian**) with WCAG AA translucent status pills |
| **Data Visualization** | Chart.js 4 (theme-aware stacked bar & doughnut charts, auto-adjusted to light contrast for PDF snapshots) |
| **Excel & PDF Engine** | SheetJS (`xlsx` 0.18.5) for 5-tab `.xlsx` read/write/conversion; `jsPDF` 2.5.1 + `AutoTable` 3.8.4 for multi-page A4 PDFs |
| **Offline Packaging** | Built-in Pure-JS ZIP Builder (STORE format + CRC32 checksum) for offline Git-ready `.zip` exports |
| **Persistence & Sync** | Browser File System Access API, IndexedDB, `localStorage`, and `BroadcastChannel` (2-second cross-tab & folder sync) |
| **AI Integrations** | Multi-Provider Direct Browser Fetch (**Google Gemini**, **Anthropic Claude**, **OpenAI**) with exponential backoff retries + offline **Demo Mode** |

---

## 3. Quick Start & Setup Procedure

1. **Launch the Dashboard:**
   * Open `qa_release_dashboard.html` (or `index.html`) directly in **Google Chrome** or **Microsoft Edge**.
   * The dashboard initializes with 4 pre-seeded releases—including **Release v3.2 (QA Dashboard E2E Project)**—and 3 days of historical daily snapshots so all charts, gates, and reports can be explored immediately.
2. **Optional — Link a Local Sync Folder (Recommended for Teams):**
   * Navigate to **File Sync & Log** in the left sidebar.
   * Click **Choose Sync Folder** and select a local or shared drive folder (e.g., OneDrive/Google Drive synced folder).
   * Enable **Auto-Update Linked HTML & Excel on Every Edit** so changes persist automatically to disk.
3. **Optional — Configure an AI Provider Key:**
   * In **File Sync & Log → AI Model & API Key Configuration**, choose your provider (**Google Gemini**, **Anthropic Claude**, or **OpenAI**), select a model, paste your API key, and click **Save Key**.
   * *No API key?* Every tool in **AI QA Studio** includes a **Try Demo** button that runs offline.

---

## 4. Step-by-Step How-To-Use Procedures

### A. Managing Releases (Top Header)
* **Switch Release:** Use the `RELEASE:` dropdown in the top header. Switching releases automatically resets active sheet filters, bulk selections, and back-dated report dates to today.
* **Create New Release:**
  1. Click **+ Create New Release**.
  2. Enter a release name (the live `.xlsx` filename preview updates automatically as you type).
  3. Keep *"Auto-create & link new Excel (.xlsx) in Sync Folder"* checked if a Sync Folder is linked, then click **Create Release**.
* **Save & Sync Files:** Click **Save & Sync Files** in the top header at any time to write a self-contained HTML snapshot (with embedded workspace state) and update the active release's linked `.xlsx` workbook.
* **Delete Release:** Click the red trash icon next to the release selector (disabled when only 1 release remains).

---

### B. Monitoring Release Readiness (Main Dashboard & RTM)
1. Open **Main Dashboard** from the left sidebar.
2. **Release Readiness Pill:** Automatically displays `GO`, `AT RISK`, or `NO-GO` based on the **5 Release Quality Gates** (Critical Bugs, High Bugs, Execution %, Blocked TCs, and Features QA Passed). Click **Configure** on the Quality Gates bar to adjust thresholds.
3. **Drill-Downs:** Click any **Linked TCs** (`done / total`) or **Open Bugs** badge in the **Release Health Breakdown** table to jump directly to the corresponding sheet pre-filtered to that Jira ID.
4. **Requirements Traceability Matrix (RTM):**
   * Click **RTM Report** to view end-to-end coverage (`Requirements`, `Coverage %`, `Full Pass %`, `Uncovered Gaps`, `Mapped TCs`, and `Linked Defects`).
   * Click any TC or Bug chip inside the RTM table to drill down, or export via **Export RTM (.xlsx)** / **Export RTM (.pdf)**.
5. **Executive Sign-Off & PDF:** Click **Copy Sign-Off** for a clipboard-ready status summary, or **Export PDF** for a Portrait A4 executive report.

---

### C. Managing Jira Features, Test Cases & Bugs

#### 1. Jira / Features Sheet
* **Quick-Add:** Fill in the auto-incremented **Jira / Feature #**, **Title**, **Module**, **Owner**, **Priority**, and multi-line **Acceptance Criteria (AC)**, then click **Add Ticket**. Duplicate or empty IDs are automatically prevented.
* **Inline Editing:** Click any cell to edit inline. Renaming a Jira ID automatically updates all linked Test Cases and Bugs.

#### 2. Test Cases Sheet
* **Add Test Case:** Click **+ Add Test Case**, select the linked Jira ticket and Platform, and use the **Paired Test Steps & Expected Results** builder (`+ Add Row`). Blank rows are ignored so step numbering remains contiguous.
* **Execution Status:** Click the centered status pill (`Open` / `Done` / `Blocked`) to toggle `Done` / `Open` quickly, or use the adjacent dropdown to set `Blocked`.
* **Row & Bulk Actions:** Use row icons to **Log Bug** (pre-fills Jira, TC ID, Platform, and Steps), **Clone** (assigns next sequential `TC-XXX` ID), or **Delete**. Check multiple rows to reveal the **Bulk Action Bar** for mass status updates or deletion.

#### 3. Bug Logging Sheet
* **Log Defect:** Click **Log Defect**, select Jira ID, Linked TC, Platform, Severity, and Priority (`P0 - Blocker` to `P3 - Low`), enter **Defect Details** (environment, logs, payloads) and **Steps to Reproduce**, and click **Log Defect** or **Save & Log Another**.
* **Multi-Criteria Filtering:** Filter simultaneously by Search text, Jira ID, Platform, Severity, Priority, and Status.

---

### D. Generating Reports & Back-Dated Progress Tracking (QA Reports Center)
1. Open **QA Reports Center** to access **10 categorized reports**:
   * **Daily & Execution:** `DSR` (Daily Status Report), `EXEC` (Execution Report), `TSR` (Test Summary Report)
   * **Traceability & Defects:** `RTM` (RTM Report), `BUG` (Bug Report)
   * **Governance & Planning:** `PLAN` (Test Plan), `STRAT` (Test Strategy)
   * **Sign-Off & Closure:** `CLOSE` (Test Closure), `UAT` (UAT Report), `SIGN-OFF` (6-Section Release Sign-Off Report)
2. **Back-Dated Progress Tracking (`DSR` & `EXEC`):**
   * Today's progress is auto-recorded on every edit, and the past 3 days are pre-seeded per release.
   * Use the **Previous (`<`) / Next (`>`)** day buttons, the **Date Picker**, or the **Saved Snapshots** dropdown to inspect historical KPIs, charts, quality gates, and tables for any past date.
   * Review the **Day-over-Day Delta Pills** (`+TCs Done`, `% Exec`, `Open Bugs`) comparing the selected date against the prior recorded snapshot.
   * Click **Save Snapshot** to manually capture or overwrite a snapshot for the selected date.
3. **Formal 6-Section Release Sign-Off (`SIGN-OFF`):**
   * Edit **Release & Build Details**, **Tested Scope** (*In Scope*, *Platforms*, *Features Verified*, *Regression Areas*, *Out of Scope*), and **QA Verdict & Official Sign-Off** directly in the form.
4. **Exporting:** Use **Copy Report**, **Export .xlsx**, **Export .pdf**, **Print**, or **Export All 10 Reports (.xlsx)** (exports reflect the exact back-dated date currently selected).

---

### E. Using AI QA Studio
1. **1. Requirement Analyzer:** Select a release Jira ticket (auto-loads its Acceptance Criteria) or paste custom specs, choose focus areas, and click **Analyze Requirement** (or **Try Demo**) to get a Clarity Score, Risk Level, Ambiguities, Edge Cases, and Refined AC. Click **Send to Test Case Creator** or **Add as Jira Ticket** to apply results immediately.
2. **2. Test Case Creator:** Select a Jira ticket, leave Count on **Auto (Review AC)** (or pick `3`, `5`, `8`, `12`), toggle target **Platforms** and **Coverage Types**, and click **Generate Test Cases**. Select desired cases and click **Import Selected** to add them to the Test Cases Sheet.
3. **3. Test Data Creator:** Optionally link a Test Case, choose a **Data Category** and **Row Count**, enter schema rules, and generate synthetic non-PII datasets viewable in **Table**, **JSON**, or **CSV** formats with **Export .xlsx** and **Save to Test Case**.

---

### F. Excel Round-Trip, Backups & Git Packaging (File Sync & Log)
* **Excel Operations:** Use **Import .xlsx** to load a Dashboard workbook, or **Convert External** to transform any external multi-sheet Excel test file into a Dashboard-ready 5-tab `.xlsx`.
* **Backups:** Click **Set Folder** under *Backup Folder & Snapshots*, then use **Backup Selected Release** or **Backup All Releases** to write timestamped `.xlsx` snapshots.
* **Git-Ready Package (`.zip`):** Click **Download .zip** to generate an offline archive containing `index.html`, `qa_dashboard_data.json`, `.gitignore`, `README.md`, `backups/`, and Git initialization scripts (`init-git.bat` / `init-git.sh`).

---

### G. Customizing the Workspace (Sheet Customization)
Click **Sheet Customization** at the bottom of the left sidebar:
1. **Columns & Custom Fields:** Show/hide standard columns or add custom Text/Dropdown columns per sheet.
2. **Section Dropdown Values:** Add, inline-rename (propagates across all releases), or remove options for Platforms, Priorities, Severities, and Statuses.
3. **Quality Gates, Reports & AI:** Configure Readiness thresholds, default landing report, default QA Owner/Environment, visible reports, and AI generation defaults.
4. **Sheet Names & Appearance:** Rename sidebar labels and Excel tab names, switch between **Modern Light** and **Executive Dark** themes, and adjust row density, zebra stripes, borders, and auto-sizing behavior.

---

## 5. Security & Git Best Practices

* **API Key Management:** To remove a saved key, open **File Sync & Log → AI Model & API Key Configuration**, select the provider, and click **Delete Key**.
* **Before Pushing to Git:** Always keep `#syncAiApiKeyInput` empty (`value=""`) in HTML files, avoid committing personal `localStorage` exports containing secrets, and revoke any exposed key immediately in your AI provider's developer console.
# QA Release Dashboard

Self-contained QA Release Management Dashboard.

## Quick Start
Open `index.html` directly in Chrome or Edge.
Generated: 11/12/2026, 9:41:07 am
