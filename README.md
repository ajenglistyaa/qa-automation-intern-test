# JSONPlaceholder API – QA Automation Test

Technical Test – QA Automation Intern

---

## Tool Used
- Postman – for API testing and automation
- Newman (optional) – for running collection via CLI

---

## Project Structure
- TEST_SCENARIOS.md – Test scenarios
- BUG_REPORT.md – Bug documentation
- JSONPlaceholder_API_Tests.postman_collection.json – Postman collection
- README.md – This file

---

## How to Run the Tests

### Option 1: Postman (GUI)
1. Open Postman
2. Click Import
3. Select JSONPlaceholder_API_Tests.postman_collection.json
4. Click Run collection

### Option 2: Newman (CLI)
Install Newman:
npm install -g newman

Run the collection:
newman run JSONPlaceholder_API_Tests.postman_collection.json

---

## API Under Test

Base URL: https://jsonplaceholder.typicode.com

Endpoints tested:
- GET /posts
- GET /posts/{id}
- POST /posts

---

## Approach

1. Explored the API manually to understand behavior
2. Wrote test scenarios covering positive, negative, and edge cases
3. Implemented automated tests in Postman with pm.test()
4. Documented bugs found during testing

---

## Test Summary

- Total Test Cases: 32
- Automated: 20
- Bugs Found: 2
- Endpoints Covered: 3