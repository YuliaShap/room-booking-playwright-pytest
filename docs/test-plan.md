# Test Plan — Room Booking Platform

## 1. Objective
Verify core UI booking flows, admin authentication, room/booking CRUD synchronization via API, and network response behavior on the public demo environment (`https://automationintesting.online/`).

## 2. Scope
- **In Scope:**
  - User App UI: viewing rooms, checking unavailable dates, submitting valid and invalid booking requests.
  - Admin Panel UI (`/#/admin`): login flow (`admin` / `password`) and basic room/booking visibility.
  - REST API & Postman: creating, reading, updating, and deleting rooms; creating bookings; verifying cross-view state sync.
  - Network checks: waiting for/validating key API responses during UI actions (`wait_for_response` / `route`).
- **Out of Scope:**
  - Performance/load testing, payment gateway integration, infrastructure security/penetration testing.

## 3. Test Approach & Tools
- **Manual / Exploratory:** initial sanity check of UI forms, error messages, and calendar states.
- **API Collections:** Postman collections/environments executed locally and in CI via Newman.
- **Automated E2E (UI + API):** Python, `pytest`, and Playwright (`tests/ui/`, `tests/api/`).
- **CI/CD:** GitHub Actions (`.github/workflows/tests.yml`) triggered on `push`, `pull_request`, and manual dispatch.

## 4. Environment & Test Data Risks
- **Target URL:** `https://automationintesting.online/` (shared public sandbox).
- **Risks:** concurrent edits by other users, stale/dirty test records, occasional rate limits or transient 5xx responses.
- **Mitigation:** use unique test data where possible, clean up API-created rooms/bookings in fixtures/teardown, and log environment quirks in `docs/bugs.md`.

## 5. Entry & Exit Criteria
- **Entry:** target URL and admin login are reachable; local `.venv` and Playwright browser dependencies are installed.
- **Exit:** all planned UI/API smoke and core regression tests are executed, results are summarized in `docs/test-summary-report.md`, and defects/flakiness are documented in `docs/bugs.md`.