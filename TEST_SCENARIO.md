# Test Scenarios – JSONPlaceholder API

Base URL: https://jsonplaceholder.typicode.com

---

## Endpoint 1: GET /posts

### Positive Test Cases
- TC-01: Get all posts, expected status 200 OK, returns array of 100 posts
- TC-02: Response contains required fields userId, id, title, body
- TC-03: Response Content-Type is application/json
- TC-04: Response time is below 2000ms
- TC-05: Total posts count is 100

### Negative Test Cases
- TC-06: Wrong HTTP method DELETE /posts, expected 200 OK (bug, see bug report)
- TC-07: Unknown query param ?foo=bar, still returns all posts

### Edge Cases
- TC-08: Filter by userId=1, returns 10 posts
- TC-09: Filter by userId=9999, returns empty array
- TC-10: Filter by userId=0, returns empty array

---

## Endpoint 2: GET /posts/{id}

### Positive Test Cases
- TC-11: Get post by id=1, expected status 200 OK
- TC-12: Get post by id=100, expected status 200 OK
- TC-13: Response has fields userId, id, title, body
- TC-14: Returned id matches requested id

### Negative Test Cases
- TC-15: id=9999 not found, expected 404
- TC-16: id=0 not found, expected 404
- TC-17: id=-1 not found, expected 404
- TC-18: id=abc not found, expected 404

### Edge Cases
- TC-19: id=1.5 not found, expected 404
- TC-20: id=99999999 not found, expected 404
- TC-21: id=@#$ not found, expected 404

---

## Endpoint 3: POST /posts

### Positive Test Cases
- TC-22: Create post with all fields, expected 201 Created
- TC-23: Response contains new generated id
- TC-24: Response echoes back submitted title, body, userId
- TC-25: Response Content-Type is application/json

### Negative Test Cases
- TC-26: Empty body {}, expected 400 but API returns 201 (bug)
- TC-27: Missing title, expected 400 but API returns 201 (bug)
- TC-28: Missing userId, expected 400 but API returns 201 (bug)

### Edge Cases
- TC-29: Extra unknown fields, included in response
- TC-30: Very long title, accepted without truncation
- TC-31: Numeric string as userId, accepted
- TC-32: Null as body value, accepted