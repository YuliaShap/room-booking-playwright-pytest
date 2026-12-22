## Postman API Test Run — Admin Auth

**Environment:** `https://automationintesting.online`  
**Date:** 2026-12-22  
**Tool:** Postman (Environment variables: `base_url`, `token`)

| ID | Scenario | Endpoint / Action | Actual Result | Status | Notes |
| :--- | :--- | :--- | :--- | :--- | :--- |
| `TC-A01` | Login & generate auth token | `POST {{base_url}}/ui-api/auth/login` (valid `username` / `password`) | `200 OK`, token returned and saved to `{{token}}` | Passed | Token extracted dynamically into Environment `Current value` (kept empty in `Initial value` for Git safety). |
| `TC-A01` | Validate session with valid token | `POST {{base_url}}/ui-api/auth/validate` with valid `{{token}}` | `200 OK`, `{"valid": true}` | Passed | Token passed cleanly without extra spaces/prefixes. |
| `TC-A02` | Validate session without token | `POST {{base_url}}/ui-api/auth/validate` (empty body / no `Cookie`) | `401 Unauthorized`, `{"error": "No token provided"}` | Passed | Negative check confirmed; credentials sent directly to `/validate` without token are also rejected with the same error. |
| `TC-A02` | Validate session with invalid token | `POST {{base_url}}/ui-api/auth/validate` with invalid/malformed token | `401 Unauthorized`, `{"error": "Invalid token"}` | Passed | Observed when token value was incorrect or improperly formatted. |