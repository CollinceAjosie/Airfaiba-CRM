# Changelog

All notable changes to Airfaiba Sales CRM are documented here.
Format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

---

## [1.8.2] — 2026-03-23

### Changed

**Backup system — complete overhaul**

- **Single ZIP backup** — each backup now produces one `backup-YYYY-MM-DDTHH-MM-SS.zip` containing:
  - `db.sql.gz` — compressed PostgreSQL database dump
  - `app-src.tar.gz` — compressed snapshot of the entire application source code (node_modules, .git, and logs excluded)
- **Hourly backup schedule** — new "Hourly (every hour on the hour)" option added, now the recommended default. Schedule options: Hourly · Daily (2 AM) · Weekly (Sunday 2 AM) · Manual.
- **Google Drive via rclone** — `backup.js` and `gdrive.js` fully rewritten. Drive upload happens automatically after every backup (local + Drive in the same run). The scheduler re-initialises when frequency is changed from the UI without requiring a container restart.
- **Restore from ZIP** — `restoreBackup()` now detects `.zip` files, extracts `db.sql.gz` from the archive, and restores it. Legacy `.sql.gz` files still work.
- **Local retention** — keeps last 12 backups (covers 12 hours on hourly, 12 days on daily). Old `.sql.gz` legacy files are also purged by the same limit.
- **BackupPage.jsx** — setup modal replaced: shows clear SSH + rclone config instructions instead of the incorrect service-account JSON form. Upload now accepts `.zip` and `.sql.gz`. Drive status card shows remote name and folder. Header description is accurate.
- **`backup.routes.js`** — configure endpoint corrected to accept `rclone_remote`/`rclone_folder` (matching actual rclone setup). `/gdrive/push` now pushes the single newest backup. `/upload` now accepts `.zip` files.
- **`sw.js`** — bumped to `CACHE_VERSION = "v6"`.

### Fixed
- Drive setup UI was showing Google Cloud service-account JSON fields but the backend uses rclone — now aligned.
- Scheduler used to be daily-only and couldn't be changed at runtime; now reads frequency from DB and restarts correctly on save.
- `getNextBackupTime()` now exported and surfaced in the API response for the UI to display.

---

## [1.8.1] — 2026-03-23

### Added

**Modern UI — New V2 Pages**
- `DispatchesPageV2` — Full V2 Dispatches page. Priority glow dots, glassmorphic dispatch cards with colour-coded left border for unread items, acknowledgement progress bar (`ackedCount/totalCount` fill), bubble-style reply thread (my messages right-aligned, others left-aligned), inline Ack button on cards, unread badge in page header. Pagination (20/page), status/priority filter bar.
- `LeadDetailPageV2` — Full lead edit form with two-column grid layout, activity timeline with connecting vertical line, Communicate panel with channel tabs (WhatsApp/SMS/Email), native device quick-action links (wa.me, sms:, tel:, mailto:), commission banner for converted leads.
- `AllLeadsPageV2` — Summary stat strip (Total/Active/Converted/Lost as glass mini-cards), sortable glass table with click-to-sort headers, CSV export, read-only detail modal.
- `FilteredLeadsPageV2` — Mode-aware page (today/active/converted/pending/installations), large count badge coloured per mode, sortable table, CSV export, detail modal.

**Modern UI — Fixes to Existing V2 Pages**
- `DailyReportsPageV2` — `ReportDetailModal` rebuilt: admin remarks section (editable inline, readable by all), full comments thread with author name and timestamp, delete button (superadmin only), pagination (20 reports/page).
- `UsersPageV2` — `CreateUserModal` now shows a password reveal screen after user creation: auto-generated initial password displayed in mono font with a copy button and a pending-login explanation. Closes without navigating away.

**Routing**
- All new V2 pages wired into `App.jsx` routing, switching on `isV2` flag. `leads/:id`, `dispatches`, `all-leads`, and `filtered-leads` now render V2 variants when Modern UI is active.

### Changed
- `sw.js` — bumped to `CACHE_VERSION = "v5"`.

---

## [1.8.0] — 2026-03-23

### Added

**Modern UI — Background Style System**
- New background type selector in the 🎨 appearance picker: **Gradient**, **Solid Colour**, or **Image** — brightness slider applies to all three modes.
- Gradient mode: fully user-configurable via colour pickers for Colour A (top-left), Colour B (bottom-right), and Base fill. Purple/Pink remains the default fallback.
- Solid colour mode: single colour picker fills the entire background.
- Image mode: user uploads a custom background image (auto-compressed to ≤1280px JPEG before storage). Image is stored in the database so it syncs to all devices.
- Background brightness slider now controls all three background types, not just images.

**Modern UI — Appearance Sync Across All Devices**
- All appearance settings (gradient, solid colour, background image, brightness, card transparency/blur/tint, accent colour) now sync across every device within ~10 seconds via the existing settings poller.
- New shared module `src/lib/v2appearance.js` — single source of truth for applying DB settings to the DOM. Both the theme poller (`App.jsx`) and the picker (`LayoutV2.jsx`) call the same function, eliminating drift between implementations.
- `applyAppearanceFromDB(s)` — converts raw DB string values to CSS vars + DOM layer.
- `draftToDBSettings(draft)` — converts picker draft to DB-ready flat object for `api.put()`.
- `dbSettingsToDraft(s)` — converts DB strings to typed draft object for picker state.

**Modern UI — Appearance Picker Improvements**
- Background type now shown as a styled dropdown (`<select>`) instead of three buttons.
- Picker panel hidden on desktop (dropdown only); shown as bottom-sheet on mobile — no more double rendering.
- All controls update a **draft** state; changes preview live behind the picker. Closing without Apply reverts to last saved state.
- **Apply** button writes to DB and closes the picker on both desktop and mobile.
- Card Transparency and Blur sliders now use 0–100 scale (0 = opaque/no blur, 100 = transparent/maximum blur).
- Card Blur maximum raised to 60px (slider 100 = 60px `backdrop-filter: blur`).

**Modern UI — Leads Page V2 Feature Parity**
- Added **Stage filter** dropdown (Active tab only).
- Added **Status filter** — Pending Conversion and Pending Transfer options.
- Added **Date range filters** (From / To) filtering by `created_at`.
- Added **Excel (.xlsx) export** button — same implementation as Classic UI.
- Added **Accept Transfer** button (Active tab) with v2-styled modal and 6-character code input.
- Clear button now shows active filter count, e.g. `✕ Clear (3)`.

**Modern UI — Daily Reports V2 Fix**
- Date filter now correctly sends `?from=&to=` parameters to the backend (was incorrectly sending `?date=`).
- Added "To date" input for filtering across a date range instead of a single day only.

**Modern UI — Mobile Improvements**
- 🎨 Appearance button added to the mobile topbar — opens a bottom-sheet picker (55vh, no dimming backdrop so live preview is visible).
- All appearance changes now apply correctly on mobile via CSS custom properties set on `:root`.
- Background layer uses `position: fixed` div appended to `<body>` with `z-index: -1` — works correctly on iOS Safari and Android WebView.
- Modal bottom-sheet docking: on mobile, modals slide up from the bottom with rounded top corners, matching Classic UI behaviour. Spinning border animation suppressed on mobile.
- Service worker updated to network-first strategy for JS/CSS assets — deployment changes now take effect on mobile immediately without manual cache clearing.

### Changed

- **`src/lib/v2appearance.js`** (new) — canonical appearance rendering module replacing duplicated logic in `LayoutV2.jsx` and `App.jsx`.
- **`App.jsx`** — theme poller now calls `applyAppearanceFromDB()` on every settings change; sentinel hash `"__unset__"` ensures first poll always applies regardless of timing.
- **`LayoutV2.jsx`** — picker state management simplified: `previewDraft()`, `persistDraft()` replace the old fragmented effect chain. `loadSaved()` now uses `dbSettingsToDraft()`.
- **`v2.css`** — gradient moved from `html` background property to `body::before` fixed pseudo-element so `filter: brightness()` only affects the background, not page content. All card appearance vars moved to `:root` so JS `setProperty()` on `:root` wins without specificity conflicts.
- **`sw.js`** — bumped to `CACHE_VERSION = "v4"`.

### Fixed

- Custom background image disappearing on page reload — caused by empty-string `v2_custom_bg` overwriting localStorage when switching background types.
- Appearance changes from one device not applying to others — caused by `data-ui-v2` guard preventing first-poll application before `LayoutV2` mounted.
- Card transparency/blur not applying on mobile — CSS vars were defined on `[data-ui="v2"]` (the app div), blocking JS `setProperty` on `:root` due to CSS inheritance rules.
- Brightness filter dimming entire page content — `filter: brightness()` was on the `html` element; moved to `body::before` pseudo-element.
- Toast notifications re-firing after mark-as-read — toast initialisation was running on empty array, then treating all existing notifications as new on first data arrival.

---

## [1.6.0] — 2026-03-12

### Added

**Modern UI — parallel Fluent Design interface**
- New `ui_theme` setting (`classic` | `modern`) toggled in **Settings → Appearance** by the superadmin. The switch propagates to all open sessions within ~10 seconds via the existing theme poller.
- When `modern` is active the app switches to a Windows 11 Fluent Design system: acrylic sidebar, Mica-style card backgrounds, rounded corners, `Segoe UI Variable` / `Nunito Sans` typography, and a bottom mobile nav bar.
- Seven pages have full V2 counterparts: Dashboard, Leads, Users, Analytics, Daily Reports, About, and the Layout shell (`LayoutV2`). All other pages (Settings, Logs, Backup, Stages, Packages, Recycle Bin) are theme-agnostic and used by both variants.
- `v2.css` — 1 100-line design-token stylesheet covering the complete Fluent token set (dark + light), all component styles, and responsive breakpoints.
- `DashboardPageV2` — stat cards with glowing accent borders, pending-approval badge, agent-leads modal.
- `LeadsPageV2` — compact card-row layout, amber ⏳ Pending Approval badge, inline action buttons.
- `UsersPageV2` — approval workflow banner, document-photo preview, copy-initial-password button.
- `AnalyticsPageV2` — area + bar charts via Recharts, period selector including custom date range.
- `DailyReportsPageV2` — report form modal, status badges, admin comment panel.
- `AboutPageV2` — profile card with stats grid and app info panel.

### Changed

- **Settings → Appearance** — UI Theme toggle added alongside the existing dark/light and accent-colour controls.

---

## [1.5.0] — 2026-03-08

### Added

**Unified communications — WhatsApp, SMS, Email**
- `lib/whatsapp.js` — multi-provider WhatsApp dispatcher. Supported providers: **Twilio**, **Africa's Talking**, **360dialog**, **MessageBird**, **Meta Cloud API**. All config stored in the `settings` table under `wa_*` keys.
- `lib/sms.js` — multi-provider SMS dispatcher. Supported providers: **Twilio**, **Africa's Talking**, **Vonage**, **MessageBird**, **Termii**, **TextMagic**, **BulkSMS**. Config under `sms_*` keys.
- `lib/email.js` — multi-provider email dispatcher with a styled HTML template (dark card design). Supported providers: **SMTP** (nodemailer), **SendGrid**, **Mailgun**, **Postmark**, **Resend**, **Brevo**. Config under `email_*` keys.
- `lib/notify.js` — unified event dispatcher. A single `notify(event, data)` call loads per-event channel toggles and recipient overrides from the `settings` table and fans out to all enabled channels.
  - 15 named events: `report.submitted`, `lead.created`, `lead.assigned`, `lead.status_changed`, `lead.conversion_requested`, `lead.converted`, `transfer.initiated`, `transfer.accepted`, `transfer.cancelled`, `user.approved`, `user.rejected`, `user.promoted`, `user.demoted`, `user.deactivated`, `user.password_expired`.
  - All events wired into the relevant controllers (leads, transfers, users, inactivity checker, report reminder).
  - All channels disabled by default; enabled per-event in Settings.
- **Settings → Communications** — new three-section panel replacing the former push-only notification section:
  - *Channels & Credentials* — provider selector and credential fields for WhatsApp, SMS, and Email; masked password inputs; per-channel Save buttons.
  - *Lead Outreach* — per-channel toggle + message template allowing agents to send a templated message directly to a lead's contact details from the lead list.
  - *Events* — per-event toggle matrix (WhatsApp / SMS / Email) with optional recipient-override inputs for all 15 events.
- `POST /settings/test-message` — fires a real test message on any channel to a given recipient address. Surfaced as a **Send Test Message** card in the Communications settings.

### Changed

- `lib/reportReminder.js` — EOD reminder now calls `notify("report.submitted", …)` in addition to the existing push notification, so the reminder can reach WhatsApp/SMS/Email if those channels are configured.
- `lib/inactivityChecker.js` — deactivation event now calls `notify("user.deactivated", …)` so superadmins can receive a WhatsApp/SMS/Email alert in addition to the push notification.

---

## [1.4.1] — 2026-03-06

### Added

- **Daily Reports module** — agents submit an end-of-day report with buildings visited (manual tag input) and a general summary. New leads created and leads contacted are calculated automatically from live DB counts for the day (Africa/Nairobi timezone).
- **End-of-day reminder** — scheduler fires at 17:00 EAT daily; agents who haven't submitted a report receive a push notification.
- **Admin report view** — admins can view all agents' reports, filter by date range and agent, leave comments, and export to CSV.

### Changed

- **Lost leads** now have their own dedicated **Lost** tab on the Leads page (alongside Active and Converted). Active leads count no longer includes lost leads anywhere — dashboard stat cards, filters, and the leads list are all consistent.
- **Dashboard active leads** counter now correctly excludes both converted *and* lost leads across all three role dashboards (admin, agent, technician).
- **Lead status display** — lost leads show `Lost: <reason>` in the view modal status pill, consistent with the list badge.
- **Lead history modal** — activity notes and transfer rows now render the logged-in user's name as "you" for clarity.
- **Phone validation error** simplified to "Invalid phone number".
- **Auth rate limiting** narrowed to `/auth/login` and `/auth/signup` only; `/auth/me`, `/auth/logout`, and `/auth/heartbeat` moved to the general limiter, preventing post-logout rate-limit lockouts.

### Fixed

- `fmtDate()` no longer produces "Invalid Date" when passed a full ISO timestamp (e.g. `submitted_at`).

---

## [1.3.1] — 2026-03-05

### Security fixes (patch on top of v1.3.0)

- **Cookie `Secure` flag restored** — hardcoded `secure: false` in `auth.controller.js` (regression in 1.3.0) reverted to `secure: process.env.NODE_ENV !== "development"`, enforcing HTTPS-only cookies in production.
- **Date-range SQL injection eliminated** — `from`/`to` query params in `analytics.controller.js` now validated against `/^\d{4}-\d{2}-\d{2}$/` and passed as bound parameters instead of being interpolated into SQL strings.
- **Rate limiting added** — `express-rate-limit` applied: 15 requests/15 min on auth endpoints, 300 requests/min on all other API routes. Bypassed in `development` mode.
- **Helmet security headers** — `helmet` middleware added; sets `X-Frame-Options`, `X-Content-Type-Options`, `Strict-Transport-Security`, `Referrer-Policy`, and other headers on every response.
- **JWT_EXPIRES_IN env var restored** — `expiresIn` in `auth.controller.js` now reads `process.env.JWT_EXPIRES_IN || "7d"` instead of ignoring the env var.
- **Port 443 commented out in docker-compose.yml** — was incorrectly uncommented by default without SSL; now commented with instructions to enable after cert setup.

### Added

- `DEPLOY.md` — step-by-step deployment guide covering HTTP quick-start, HTTPS/Let's Encrypt, update workflow, Docker commands, security checklist, firewall rules, and troubleshooting.
- Updated `.env.example` — documents `NODE_ENV`, warns against committing the file.

---

## [1.3.0] — 2026-03-04

### Added

**User presence — "Active Users" panel (superadmin dashboard)**
- New `POST /auth/heartbeat` API endpoint updates `last_seen_at` on the
  authenticated user every 60 seconds while their tab is visible.
- New `GET /dashboard/active-users` endpoint (superadmin only) returns
  users seen within the current session-timeout window.
- `useHeartbeat` React hook fires the heartbeat on a 60-second interval,
  pausing automatically when the tab is hidden.
- Superadmin dashboard now shows a live "Active Users" card with online
  status indicators, role badges, and last-seen timestamps.
- `last_seen_at` column added to the `users` table (idempotent migration).

**Lead history & audit trail**
- New `GET /leads/:id/history` endpoint returns full stage-change activity,
  assignment history, and transfer history for any lead.
- `LeadHistoryModal` component in `LeadsPage` presents the timeline with
  tab navigation between Activity and Transfers views.
- `status_changed_at` column added to `leads` so the table can be sorted
  by last stage change independently of the creation date.
- `created_by` column added to `leads` to track which user originally
  created a lead, enabling assignment-history attribution.
- Leads table default sort column changed from `created_at` to
  `status_changed_at` to surface recently-moved leads first.
- "◈ Assigned" and "↔ Transferred" badge buttons on lead rows open the
  history modal directly for quick access.

**Lead view modal**
- Clicking a lead name in the table now opens a `LeadViewModal` (read-only
  detail view) instead of navigating to a separate page.
- The view modal shows all lead fields, current status badge, and a full
  set of contextual action buttons (Edit, History, Convert, Mark Lost,
  Transfer, Delete) so agents and admins can act without leaving the list.

**Date range picker for leads filtering**
- Custom `DateRangePicker` calendar component replaces the previous
  "Today" toggle. Supports single-day selection and click-drag ranges.
- The filter button label updates to show the active range, and a clear
  (✕) control removes it without reopening the picker.

**Agent today's leads modal (admin dashboard)**
- Clicking an agent row in the "Today's Leads Per Agent" table opens an
  `AgentLeadsModal` showing that agent's leads created today, with status
  badges and package details.

**Client-side lead validation**
- `NAME_RE` and `PHONE_RE` patterns validate lead fields both on the
  Create/Edit form (inline field errors, red border) and on existing leads
  in the table (strikethrough style + ⚠ warning badge).
- Server-side `validateLeadFields()` helper enforces the same rules so
  invalid data is rejected at the API level too.

**Password visibility toggle on login page**
- Eye (👁 / 🙈) button on the password field lets users reveal or hide
  their typed password.

**Notification targeting improvements**
- Added `notifySuperAdmins()`, `notifyAdminsAndSuperAdmins()`, and
  `notifyTechnicians()` helpers in `notifications.js`.
- Leads in the "Pending Installation" stage now trigger a push notification
  to all active technicians automatically on status change.
- Conversion and loss notifications are no longer sent to the agent who
  performed the action (avoids self-notification noise).
- Inactivity auto-deactivation now also notifies all superadmins.

**Real-time theme propagation**
- `useThemePoller` hook in `App.jsx` polls `/settings` every 10 seconds
  and calls `applySettings` when the theme changes.
- Theme changes made by the superadmin propagate to all open browser tabs
  within ~10 seconds without a page reload.
- `Layout.jsx` uses a `MutationObserver` on `data-theme` to keep the logo
  variant in sync whenever the theme attribute changes.
- `applySettings` now writes `color-scheme` as a CSS property and sets
  `data-theme` on `<html>` so native browser controls (scrollbars,
  date pickers) also respect the active colour scheme.
- Theme toggle in `Layout` saves the new theme to the server instead of
  only `localStorage`, so the change is visible to all users.
- `localStorage`-based theme persistence removed; server is now the
  single source of truth for the active theme.

**Dashboard: today's conversions via activity log**
- Admin and technician dashboards now count "today's conversions" from
  `activity_logs` (when the stage-change event occurred) rather than from
  `leads.updated_at`, eliminating false positives from unrelated edits.
- Agent dashboard respects `on_commission` flag: commission figures are
  hidden (returned as 0) for agents not on commission.
- New `on_commission` field returned by the agent dashboard API so the
  frontend can conditionally display commission UI.
- `activeLeads` counter now excludes only converted leads (not lost ones),
  so lost leads no longer inflate the active count.

**Agent reassignment activity log**
- Reassigning a lead to a different agent now creates an activity-log
  entry noting who was reassigned and by whom.

**User creation: commission flag auto-set**
- `createUser` sets `on_commission = false` automatically for superadmin,
  admin, and technician roles, matching the existing `NON_COMMISSION_ROLES`
  constant; agents default to `on_commission = true`.

### Changed

- **Leads list**: agent view now shows all leads (not filtered to
  active-only), giving agents full visibility into their pipeline including
  converted and lost leads.
- **Delete confirmation dialog** now names the specific lead being deleted
  and clarifies that all activity history will also be removed.
- **`index.css`**: added `color-scheme: dark` default so the browser
  renders native controls in dark mode before JavaScript applies the theme.
- **`client.js`**: `/signup` added to the list of public paths that bypass
  the 401 → login redirect.
- **`inactivityChecker.js`**: extracted `CHECK_INTERVAL_MS` constant;
  notification body text revised for clarity.
- **`migrate.js`**: SQL formatted with aligned column definitions for
  readability; backfill queries for `created_by` and `status_changed_at`
  run on first migration against existing data.
- **Database indexes renamed** from `system_logs_*_idx` to `idx_system_logs_*`
  and a new `idx_activity_logs_lead_id` index added for query performance.

### Fixed

- **Weekly backup scheduler** previously calculated the next Sunday
  incorrectly when the scheduler ran on a Sunday, causing it to skip a
  week. The calculation is now `daysUntilSunday = day === 0 ? 7 : 7 - day`.
- **`editUser`** guard for superadmin-only editing moved inside the
  database transaction so it reliably reads the current role from the DB
  rather than relying on a pre-read that could be stale.
- **Logout** now uses the already-imported `jwt` constant instead of
  re-requiring `jsonwebtoken`, avoiding a redundant module lookup.

---

## [1.2.1] — 2025-XX-XX

> Reference baseline for the 1.3.0 diff. See git history for details.

---

## [1.1.0] — 2025-XX-XX

Initial public release.

- Full-stack self-hosted CRM with React 18 + Vite frontend and
  Node.js + Express backend on PostgreSQL 15, deployed via Docker Compose.
- Four roles: agent, admin, superadmin, technician.
- Lead pipeline management, commission tracking, transfer system, PWA
  support, push notifications, Google Drive backups, and activity logging.
- Agent self-signup with admin approval workflow.
- Agent document uploads (passport photo, ID front, ID back).
- Conversion approval workflow — agents apply, admins approve.
- Promote / demote agents (superadmin only).
- Password expiry — superadmin can force a user to reset on next login.
- Agent name snapshot — lead attribution preserved after user deletion.
- `useAutoRefresh` hook — background data refresh that pauses while the user is typing.
- `copyToClipboard` utility — HTTPS + HTTP-fallback clipboard helper.
- Auto superadmin promotion on startup if no superadmin exists.
