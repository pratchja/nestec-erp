# NESTEC ERP Platform

Solar installation project management platform for NESTEC Corporation Ltd.

## Features

- **Dashboard** — Project cards, KPI stats, greeting
- **Employees** — Invite/Accept workflow, RBAC (only HR/Managing Director can edit others)
- **Task Management** — 9 core columns (Check, Task ID, Description, Owner, Status, Due Date, Assignee, Timeline, Dependent On, Note) with sub-tasks (`↳` indent), owner-only status lock, auto-locking when prerequisites not Done
- **Profile Editor** — Microsoft Teams-style profile with 6 tabs:
  - Personal info (avatar, name, job title, role, email, phone, mobile, location, birthday, anniversary)
  - Working status (Available / Busy / Away / Do not disturb / Appear offline)
  - Notifications (4 toggles)
  - Language & region (7 languages × 7 regions)
  - Password (change with validation)
  - Session history (audit trail)
- **Gantt Chart** — Stacked bar chart, project filter
- **Activity Log** — Auto-generated timestamped status changes + profile edits
- **Settings** — Current user selector, status definitions, column toggles

## RBAC (Role-Based Access Control)

| Role | Can edit |
|------|----------|
| **HR** or **Managing Director** | Any employee's full profile (all 6 tabs) |
| **Self** (any role) | Own profile — personal info, working status, notifications, language, password (NOT session) |
| **Other employee** | View only |

## Architecture

- **Single HTML file** — No build step, no server required
- **Alpine.js 3.14** — Reactive UI (CDN)
- **Tailwind CSS 3** — Utility-first styling (CDN, JIT)
- **localStorage** — Per-browser data persistence (`nestec_erp_data` key, version 1)
- **JSON Export/Import** — Backup and restore

## Tech

- HTML5
- Alpine.js 3.14.1
- Tailwind CSS 3.x (CDN)
- No backend required (single-tenant v1)

## Data Model

### Employees
```json
{
  "id": "EMP-001",
  "name": "Pratch Kottanu",
  "email": "...",
  "role": "Managing Director | HR | Manager | Engineer | Foreman | Technician | Electrician | QA/QC | BD Lead | CEO",
  "jobTitle": "CEO",
  "phone": "...",
  "mobile": "...",
  "location": "Bangkok, Thailand",
  "birthday": "1985-04-12",
  "anniversary": "2026-06-01",
  "workSchedule": "Full-time",
  "avatarColor": "#E11D48",
  "workingStatus": "Available | Busy | Away | Do not disturb | Appear offline",
  "project": "PRJ-001",
  "status": "Invited | Accepted",
  "inviteDate": "2026-06-01",
  "acceptDate": "2026-06-01",
  "notifications": {
    "taskAssigned": true,
    "statusChanged": true,
    "weeklyDigest": false,
    "mentions": true
  },
  "language": "th-TH",
  "region": "TH"
}
```

### Tasks
9 core columns (Check, Task ID, Description, Owner, Status, Due Date, Assignee, Timeline Start, Timeline End, Dependent On, Note) + helper columns (Project, Parent ID, Status Update Log, Requested Status, Created, Updated, Budget, Indent).

### Status Values
`Preparing`, `Work-in-Process`, `Stuck`, `Done`, `Locked` (auto-set when Dependent On not Done).

## Deploy

### Option 1: Railway (recommended)
1. Fork this repo to your GitHub account
2. Go to https://railway.app/new → Deploy from GitHub repo
3. Select `nestec-erp` repo
4. Railway auto-detects static site → click Deploy
5. Get URL: `https://nestec-erp.up.railway.app`

### Option 2: Any static host
- Netlify Drop (drag folder)
- Vercel (CLI or web)
- Cloudflare Pages
- GitHub Pages (enable in repo Settings → Pages)
- Local: `python -m http.server 8000`

## Development

Open `index.html` in any browser. No build step. Save data persists to localStorage.

To reset: clear browser localStorage (F12 → Application → Storage → Clear).

## Version

v1.2 — 2026-07-23
- Profile Editor (Teams-style, 6 tabs)
- RBAC (HR/MD edit-all, self-edit limited)
- Working status wired + audit log
- Audit log on profile save

## Author

**Michael NESTEC** — AI assistant, NESTEC Corporation Ltd.