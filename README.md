# API Testing — Sample REST API (Practice Project)

A hands-on API testing project built with **Postman**, demonstrating REST API test design, CRUD validation, error handling, and environment-based configuration.

## Overview

This project tests the public [ReqRes](https://reqres.in) REST API using a Postman collection. It covers:

- Testing REST API endpoints using Postman, verifying response codes, payloads, and error handling
- Documenting expected vs. actual results and flagging discrepancies for review
- Validating CRUD (Create, Read, Update, Delete) operations and verifying API responses against expected outputs
- Using Postman Collections and Environment Variables to organize and execute API test requests efficiently

## Tools & Tech

- **Postman** — request execution, test scripting (`pm.test`), collections & environments
- **ReqRes API** — public REST API used as the system under test
- **JavaScript (Postman test scripts)** — assertions on status codes, response schema, and field values

## Project Structure

```
api-testing-sample-rest-api/
├── README.md
├── postman/
│   ├── Sample-REST-API.postman_collection.json    # All requests + test scripts
│   └── Sample-REST-API.postman_environment.json   # base_url and api_key variables
└── test-documentation/
    └── Test-Cases-and-Results.md                  # Expected vs. actual results log
```

## Test Coverage

**CRUD Operations**
- `GET /users` — list users (pagination)
- `GET /users/:id` — retrieve a single user
- `POST /users` — create a user
- `PUT /users/:id` — full update
- `PATCH /users/:id` — partial update
- `DELETE /users/:id` — delete a user

**Error Handling**
- `GET /users/:id` with an invalid id → 404 Not Found
- `POST /login` missing a required field → 400 Bad Request
- `POST /login` with valid credentials → 200 OK with token
- Request missing the `x-api-key` header → 401 Unauthorized

Each request includes automated assertions (status code, response schema, and field-level checks), so results can be verified with a single collection run rather than manual inspection.

## How to Run This Project

1. Get a free API key at [reqres.in/signup](https://reqres.in/signup) (ReqRes requires an `x-api-key` header on all requests).
2. Open Postman and import:
   - `postman/Sample-REST-API.postman_collection.json`
   - `postman/Sample-REST-API.postman_environment.json`
3. Select the **Sample REST API - Environment** environment and set the `api_key` variable to your key.
4. Run the collection using the **Collection Runner**, or execute requests individually.
5. Review pass/fail results in the Postman test results panel, or cross-check against `test-documentation/Test-Cases-and-Results.md`.

## Results

- Executed 10 API requests covering CRUD operations and error handling scenarios.
- Total automated tests executed: **24**
- **22 tests passed** and **2 tests failed** during the collection run.
- Test execution results and screenshots are included in this repository.
