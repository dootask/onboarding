# Onboarding & Offboarding Center (DooTask Plugin)

End-to-end employee onboarding, probation evaluation, and secure offboarding handover center built for DooTask v2.

## Core Capabilities

1. **Role & Timeline Template Library**: Configure onboarding templates (e.g. Engineering Onboarding, General Functions Onboarding) and offboarding handover templates with stages (`Pre-Day 3` to `Day 90` / `Work Handover`, `Asset Recovery`, `Account & Secret Revoke`, `Payroll Settlement`), owner roles (`HR`, `IT`, `Manager`, `Mentor`, `Employee`), mandatory flags, resource links (Wiki / Academy), and relative due-date offsets.
2. **Process Instantiation, DooTask Task Dispatch & New-Hire Pass**: Instantiate full timeline checklists with exact calculated due dates, one-click dispatch checklist items as real DooTask tasks (with safe HTML `<p>` descriptions), send DooTask nudges, and provide a dedicated **My Onboarding Pass** view with progress bar, mentor/manager cards, and direct resource links.
3. **Probation Regularization Loop**: Automatic 90-day probation end date (adjustable), 14-day due-soon highlights & scheduled manager/HR reminders, and structured 3-part review (Employee Self-Evaluation + Mentor Feedback + Manager 3-dimension Scorecard & Decision: Regular / Early / Extended / Terminated).
4. **Secure Offboarding & Mandatory Sign-Off Gate**: Automatically queries uncompleted DooTask tasks for the departing employee, organizes 4 mandatory recovery zones (including Vault secret rotation reminder), and enforces an HTTP 409 (`MANDATORY_ITEMS_PENDING`) backend completion gate until all mandatory items are signed off.
5. **Overview Dashboard, Dual-Sheet Excel Export & Live Badges**: Track active onboarding, probation due soon, active offboarding, overdue checklists, and department on-time completion rates; export dual-sheet `.xlsx` reports via 60s single-use short links; sync real-time menu badges.

## Architecture

- **Backend**: 100% MoonBit 1.0 Native single binary + SQLite WAL (`${DATA_DIR}/onboarding.db`) + `@plugin_kit` precompressed `.br`/`.gz` static SPA server.
- **Frontend**: React 19 + Vite 7 + Tailwind v4 + Radix UI SPA (full zh/en bilingual UI).
