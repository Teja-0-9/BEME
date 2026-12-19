# BEME.PRO — Technical Audit & Stability Report

**Date:** 2026-12-19  
**Workspace:** `c:\Users\mohith sachith\Desktop\BEME - Copy`

---

## 1. Root Causes Identified & Fixed

### CRITICAL
1. **`RangeError: Invalid array length` in `App.js`**
   - **Root Cause**: `daysInMonth` used `new Date(y, m, 0).getDate()` directly on `month.split("-")`. When `<input type="month">` was cleared/invalid, `daysInMonth` evaluated to `NaN`, causing `[...Array(daysInMonth)]` to crash.
   - **Fix**: Created `client/src/utils/safeDate.js` (`getCurrentMonthString`, `isValidMonthString`, `safeDaysInMonth`, `safeArrayLength`). Guarded `App.js`, `HeatmapCalendar.jsx`, `SecondaryGraphs.jsx`, and `Analytics.jsx` against invalid lengths and non-array `entries`.

2. **`AxiosError: 401 Unauthorized` in `saveHabit()` & `fetchData()`**
   - **Root Causes**:
     - `LandingPage` received `onEnter={setView}` and called it directly from `onClick={onEnter}`, passing a React `MouseEvent` object as `view` — bypassing login and rendering the dashboard unauthenticated.
     - `client/src/utils/axios.js` and `client/src/api/journalApi.js` created separate Axios instances with **no JWT interceptor**, so protected calls did not inherit `Authorization: Bearer <token>`.
     - `AuthContext.jsx` only attached the default header inside `useEffect`, causing a race condition after login/register.
   - **Fix**:
     - Fixed `LandingPage` CTA to `onEnter={() => setView(user ? "dashboard" : "auth")}` and added a protected-view guard in `App.js`.
     - Upgraded `client/src/utils/axios.js` into the single central Axios instance with a request interceptor (always reads `beme_token` from `localStorage`) and a `401` response interceptor that clears stale tokens and invokes `AuthContext`'s session-expired handler.
     - Migrated `App.js`, `AuthContext.jsx`, `Notebook.js`, `Analytics.jsx`, `journalApi.js`, `BemePro.jsx`, and `BemeCreate.jsx` to use the central `api` instance.

3. **API Contract Mismatch in `saveHabit()` Edit Mode (`App.js`)**
   - **Root Cause**: Edit mode called `PATCH /api/habits/update` with `{ habitId, updates: data }`, but the backend expects `PATCH /api/habits/edit` with `{ id, name, phase, icon, goal, description }`.
   - **Fix**: Updated `saveHabit()` to call `api.patch("/api/habits/edit", { id: editingHabit._id, ...data })`.

4. **Missing Ownership Verification on Backend Routes (Security)**
   - **Root Cause**: `PATCH /api/habits/edit`, `DELETE /api/habits/delete/:id`, and `saveJournal` in `beme.controller.js` queried by `_id` without checking `userId: req.user.id`.
   - **Fix**: Scoped all habit queries to `{ _id, userId: req.user.id }`, added `403` ownership check in `saveJournal`, validated `month` (`YYYY-MM`), `dayIndex` (`0–30`), `status` (`0|1|2`), and called `habit.markModified("entries")`.

5. **Router Crash in `BemePro.jsx` & `BemeCreate.jsx`**
   - **Root Cause**: Both imported and called `useNavigate()` from `react-router-dom` with no `<BrowserRouter>` wrapping `App.js`.
   - **Fix**: Replaced `useNavigate()` calls with the callback props (`onExit`, `onCreate`, `onBack`) already passed from `App.js`.

### STABILITY & UX
6. **Global Error Handling**
   - Added `client/src/components/common/ErrorBoundary.jsx` wrapping `<AuthProvider><App /></AuthProvider>` in `client/src/index.js`.
   - Added user-facing dismissible error banner in `App.js` for failed API requests.
   - Added 404 handler and centralized Express error middleware (including malformed JSON `400` handling) in `server/server.js`.

7. **Unified Luxury Maroon & Cream AppShell**
   - Added `client/src/components/layout/AppShell.jsx` (deep maroon sidebar, responsive mobile drawer, user chip, sign-in/sign-out) and Google Fonts (`Playfair Display` + `DM Sans`) in `client/public/index.html`.
   - Updated `client/src/styles/design-system.css` with unified tokens and motion utilities.

---

## 2. Automated Test Results (`server/tests/api.test.js`)

**Executed:** `cd server; node tests/api.test.js`  
**Result:** **20 passed, 0 failed** (exit code 0)

- Password hashing & verification (`User.setPassword` / `verifyPassword`)
- `401` without token on all 8 protected endpoints (`/api/auth/me`, `/api/habits/*`, `/api/journal`, `/api/bemepro/active`)
- `401` on invalid JWT and expired JWT
- `400` validation on `/api/auth/register` (missing fields, short password) and `/api/auth/login` (missing fields)
- `400` validation on invalid month (`GET /api/habits/not-a-month`), out-of-range `dayIndex` (`99`), and missing habit name
- `400` on malformed JSON payload
- `404` on unknown routes
- Valid JWT decoding in `auth` middleware

---

## 3. Remaining / Blocked Items

- **Live MongoDB CRUD persistence**: Local MongoDB (`localhost:27017`) is not running in this environment (`ECONNREFUSED`) and outbound network access is disabled, so live end-to-end DB CRUD (`register → login → saveHabit → toggleCell → deleteHabit → journal`) must be verified once connected to local MongoDB or MongoDB Atlas (`server/.env`).
- **Google Fonts (`DM Sans` / `Playfair Display`)**: Linked in `client/public/index.html`; falls back cleanly to system `Georgia` / `Inter` / `Segoe UI` when offline.
