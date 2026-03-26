# Airfaiba CRM — Deploy Checklist

## Every Deployment

- [ ] **Bump the version** in all four places (see Version Bumping below)
- [ ] Copy patch files from `~/patchfiles/` to their correct locations
- [ ] **Bump `CACHE_VERSION` in `frontend/public/sw.js`** (v4 → v5 → v6 …)
      Mobile/PWA devices will keep serving old CSS/JS until the SW cache is busted.
- [ ] Build and restart:
      ```bash
      cd ~/airfaiba-crm-v1.8.0
      docker compose build --no-cache frontend
      docker compose up -d
      ```
- [ ] Verify containers are healthy:
      ```bash
      docker compose ps
      ```

---

## Version Bumping

Current version: **1.8.0** — bump the patch digit for every change (1.8.0 → 1.8.1 → 1.8.2 …)

Files to update on every version bump:

| File | What to change |
|------|----------------|
| `frontend/package.json` | `"version": "1.8.x"` |
| `backend/package.json` | `"version": "1.8.x"` |
| `README.md` | `**Version 1.8.x**` |
| `CHANGELOG.md` | Add new `## [1.8.x] — YYYY-MM-DD` entry at top |
| `frontend/public/sw.js` | `CACHE_VERSION = "vN"` (increment N) |

One-liner to update package.json files (replace X with new version):
```bash
sed -i 's/"version": "1.8.[0-9]*"/"version": "1.8.X"/' \
  ~/airfaiba-crm-v1.8.0/frontend/package.json \
  ~/airfaiba-crm-v1.8.0/backend/package.json
```

---

## Patch File Locations

| File | Destination |
|------|-------------|
| `v2appearance.js` | `frontend/src/lib/v2appearance.js` |
| `LayoutV2.jsx` | `frontend/src/components/LayoutV2.jsx` |
| `v2.css` | `frontend/src/styles/v2.css` |
| `App.jsx` | `frontend/src/App.jsx` |
| `sw.js` | `frontend/public/sw.js` |
| `LeadsPageV2.jsx` | `frontend/src/pages/LeadsPageV2.jsx` |
| `DailyReportsPageV2.jsx` | `frontend/src/pages/DailyReportsPageV2.jsx` |

Copy command pattern:
```bash
cp ~/patchfiles/<file> ~/airfaiba-crm-v1.8.0/<destination>
```

---

## Backend-only Changes

If only backend files changed, skip rebuilding the frontend:
```bash
cd ~/airfaiba-crm-v1.8.0
docker compose build --no-cache backend
docker compose up -d
```

---

## Why the Service Worker Cache Version Matters

The app is a PWA. Mobile browsers (especially iOS Safari) and installed home-screen
apps serve JS/CSS from the service worker cache. The SW only clears the old cache
when `CACHE_VERSION` changes — without bumping it, deployments are invisible to
mobile users until they manually clear storage.

Current SW version: **v4** (as of 2026-03-23 / v1.8.0)
