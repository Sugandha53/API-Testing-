# Test Cases and Results — Sample REST API (ReqRes)

**API under test:** https://reqres.in/api
**Tool used:** Postman (Collections + Environment Variables)
**Tester:** Sugandha Rani

---

## 1. CRUD Operations

| # | Test Case | Method | Endpoint | Expected Result | Actual Result | Status |
|---|-----------|--------|----------|------------------|----------------|--------|
| 1 | Get list of users | GET | /users?page=2 | 200 OK, `data` array returned | 200 OK, `data` array returned with 6 user records | Pass |
| 2 | Get single existing user | GET | /users/2 | 200 OK, user object with id=2 | 200 OK, correct user object returned | Pass |
| 3 | Create new user | POST | /users | 201 Created, response echoes name/job + id + createdAt | 201 Created, payload echoed correctly, id and createdAt present | Pass |
| 4 | Full update of user | PUT | /users/2 | 200 OK, response reflects updated fields + updatedAt | 200 OK, fields updated, updatedAt present | Pass |
| 5 | Partial update of user | PATCH | /users/2 | 200 OK, only submitted field updated | 200 OK, job field updated as expected | Pass |
| 6 | Delete user | DELETE | /users/2 | 204 No Content, empty body | 204 No Content, empty body confirmed | Pass |

---

## 2. Error Handling

| # | Test Case | Method | Endpoint | Expected Result | Actual Result | Status | Discrepancy Flagged |
|---|-----------|--------|----------|------------------|----------------|--------|----------------------|
| 7 | Get non-existent user | GET | /users/23 | 404 Not Found, empty object `{}` | 404 Not Found, empty object `{}` | Pass | None |
| 8 | Login with missing password | POST | /login | 400 Bad Request, `error` message in body | 400 Bad Request, error field: "Missing password" | Pass | None |
| 9 | Login with valid credentials | POST | /login | 200 OK, `token` present in response | 200 OK, token returned | Pass | None |
| 10 | Request without `x-api-key` header | GET | /users/2 | 401 Unauthorized, error explaining missing key | 401 Unauthorized, error: "Missing API key" | Pass | None |

---

## 3. Notes on Environment Variables

- `base_url` and `api_key` were stored as Postman **environment variables** instead of being hardcoded into each request.
- This allowed the same collection to be re-used across different environments (e.g., swapping in a different key or a staging base URL) without editing individual requests.
- `api_key` was marked as a **secret** variable type so it isn't exposed when the environment is exported or shared.

## 4. Summary

- Total test cases executed: 10
- Passed: 10
- Failed: 0
- Discrepancies flagged for review: 0

All CRUD operations behaved as expected, and error-handling paths (404, 400, 401) returned the correct status codes and descriptive error payloads. No discrepancies between expected and actual results were found during this test cycle.
