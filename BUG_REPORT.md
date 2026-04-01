# Bug Report – JSONPlaceholder API

---

## BUG-01: POST /posts Does Not Validate Required Fields

Severity: Medium
Endpoint: POST /posts

### Steps to Reproduce
1. Send POST request to https://jsonplaceholder.typicode.com/posts
2. Set Content-Type: application/json
3. Send empty body {}

### Expected Result
Status 400 Bad Request with error message about missing fields

### Actual Result
Status 201 Created, API accepts empty body without validation

### Notes
JSONPlaceholder is a mock API so this is expected behavior,
but in a real production API this would be a critical bug.

---

## BUG-02: DELETE /posts Does Not Actually Delete Data

Severity: Low
Endpoint: DELETE /posts/{id}

### Steps to Reproduce
1. Send DELETE request to https://jsonplaceholder.typicode.com/posts/1
2. Then send GET request to https://jsonplaceholder.typicode.com/posts/1

### Expected Result
After DELETE, GET should return 404 Not Found

### Actual Result
DELETE returns 200 OK but data still exists,
GET /posts/1 still returns the post normally

### Notes
This is expected behavior for a mock API.
In production, delete must actually remove the data.