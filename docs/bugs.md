## BUG-01: Intermittent 500 Internal Server Error on Room Creation (`POST /ui-api/room`)

- **Severity:** High
- **Priority:** Medium (shared demo sandbox)
- **Environment:** `https://automationintesting.online/admin/rooms` (Chrome 150.0.7871.125 (Official Build) (x86_64), macOS Monterey 12.7.6 (21H1320), Desktop/Mobile emulation; Cloudflare + Railway)
- **Date Observed:** 2026-12-22
- **Endpoint:** `POST https://automationintesting.online/ui-api/room`

### Preconditions
- User is authenticated in the Admin Panel (`admin` / `password`) and navigated to `/admin/rooms`.

### Steps to Reproduce
1. Fill in the room creation form with valid required fields (including room price) and submit.
2. Observe the network response for `POST /ui-api/room` (initially returns `200 OK` and room appears in Admin Panel).
3. Repeat room creation on subsequent attempts with valid fields (no missing price).

### Expected Result
- `POST /ui-api/room` consistently returns `200 OK` / `201 Created`, and the newly created room is persisted and visible in both Admin Panel and User App.

### Actual Result
- On the initial valid attempt, room creation returned `200 OK` (though the room did not appear on the User App).
- On subsequent valid attempts, `POST /ui-api/room` returned **`500 Internal Server Error`**, preventing further room creation.

### Notes / Related Behavior
- Separately, submitting the form with an **empty `Price` field** correctly returned **`400 Bad Request`** (expected validation behavior, not a server crash).
- Because this is a shared public sandbox, concurrent activity or periodic backend resets may also contribute to state instability.

### Screenshort: 
https://vscode.dev/github/YuliaShap/room-booking-playwright-pytest/blob/main/docs/screenshots/bug-01-room-500.png

