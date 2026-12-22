# Test Scenarios — Room Booking Platform

## 1. User App — Search & Availability
- **TS-U01: Search rooms by date range**
  - Select check-in and check-out dates on the home page and verify that available rooms are displayed.
- **TS-U02: Hide booked rooms from date search**
  - After a room is booked for a date range, search the same dates again and verify the booked room is excluded from available results.
- **TS-U03: Calendar unavailable-date indicators**
  - Open a room booking calendar and verify previously booked dates are marked as unavailable.

## 2. User App — Room Booking & Validation
- **TS-U04: Book an available room with valid data**
  - Select valid dates and complete the booking form with valid guest details; confirm the booking succeeds and updates availability.
- **TS-U05: Booking form validation (empty & invalid inputs)**
  - Submit the booking form with empty required fields, invalid email/phone formats, or invalid date ranges (e.g., check-out before check-in) and verify validation errors block submission.
- **TS-U06: Prevent booking on already occupied dates**
  - Attempt to book a room for dates overlapping an existing reservation (via UI or API) and verify the system rejects or blocks the conflict.

## 3. User App — Contact Form (Send Us a Message)
- **TS-U07: Send inquiry via contact form with valid data**
  - Fill name, email, phone, subject, and message with valid values, submit, and confirm success feedback.
- **TS-U08: Contact form validation**
  - Test empty required fields, invalid email/phone formats, and boundary lengths; verify clear error messages and no false submission.

## 4. Admin Panel — Rooms Management
- **TS-A01: Admin authentication**
  - Log in to `/#/admin` with valid credentials (`admin` / `password`) and verify access to rooms, branding, messages, and report views.
- **TS-A02: Create a new room (controls & validation)**
  - Create a room using dropdowns, radio buttons, and output/summary fields; verify it appears in the admin list and on the User App (with cleanup afterwards).
  - *Sandbox note:* avoid deleting pre-existing rooms on the shared public environment; clean up only rooms created by your own tests/API runs.

## 5. Admin Panel — Property Settings, Messages & Report
- **TS-A03: Update property & contact settings**
  - Edit property details, contact info, address, or map settings, save, and verify updates persist after reload and reflect on the User App.
- **TS-A04: Review and delete user messages**
  - Verify a message submitted via the User App contact form appears in Admin messages, then delete it and confirm it is removed.
- **TS-A05: Bookings Report visibility & persistence check**
  - Open the **Report** tab to verify existing bookings are listed; note that there is no delete action in the UI and record any unexpected disappearance/reset behavior in `docs/bugs.md`.
- **TS-A06: Edit an existing room**
  - Open an existing room in Admin Panel (`/#/admin`), update its attributes (e.g., room number, type, price, or facilities), save, and verify the updated values persist after reload and reflect on the User App / API.

## 6. Cross-View API Synchronization
- **TS-API-01: Room lifecycle sync (Admin ↔ User)**
  - Create a room via API and verify it appears in User results; book it via User flow and verify it appears in Admin/bookings; update room attributes and verify changes propagate; delete the test room and confirm removal.