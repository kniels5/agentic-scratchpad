---
alwaysApply: false
paths: **/api/**, **/routes/**, **/endpoints/**
---

# API Design Rules

## REST Conventions

- Use nouns for resources: `/users`, `/posts`
- Use HTTP verbs correctly: GET (read), POST (create), PUT (replace), PATCH (update), DELETE (remove)
- Return appropriate status codes: 200, 201, 204, 400, 401, 403, 404, 500

## Request/Response

- Use JSON for request and response bodies
- Include `Content-Type: application/json` header
- Return consistent error format:

```json
{
  "error": {
    "code": "VALIDATION_ERROR",
    "message": "Human-readable description",
    "details": []
  }
}
```

## Validation

- Validate all input at the API boundary
- Return 400 for validation errors with specific field messages
- Sanitize input to prevent injection attacks

## Pagination

- Use cursor-based pagination for large datasets
- Include `next` and `previous` links in response
- Default to reasonable page sizes (20-100 items)
