---
alwaysApply: false
paths: **/*.test.*, **/*.spec.*, **/test/**, **/tests/**
---

# Testing Rules

## Test Structure

- Use descriptive test names that explain the expected behavior
- Follow the Arrange-Act-Assert pattern
- One assertion per test when practical
- Group related tests using describe blocks

## Test Naming

- Name tests: `should [expected behavior] when [condition]`
- Example: `should return empty array when input is null`

## Mocking

- Mock external dependencies (APIs, databases, file system)
- Don't mock the code under test
- Reset mocks between tests

## Coverage

- Aim for meaningful coverage over arbitrary percentages
- Focus on testing business logic and edge cases
- Integration tests for critical paths
