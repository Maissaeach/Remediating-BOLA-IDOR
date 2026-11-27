# Remediating-BOLA-IDOR

## Project Overview

This project focuses on identifying and remediating Broken Object Level Authorization (BOLA), also known as Insecure Direct Object Reference (IDOR), vulnerabilities in backend API endpoints using Next.js, TypeScript, and Node.js.

The objective is to ensure that authenticated users can only access resources they are authorized to view, preventing unauthorized access to sensitive candidate or customer data.

## Problem Statement

Vulnerable backend endpoints may retrieve database records using only a resource identifier without verifying whether the authenticated user owns the requested resource.

This creates a security vulnerability that allows unauthorized access to sensitive information.

The proposed solution introduces defensive authorization middleware and ownership-based database queries to prevent unauthorized resource access.

## Project Objectives

- Identify vulnerable backend route handlers.
- Implement secure authentication and authorization checks.
- Enforce resource ownership validation.
- Prevent unauthorized access to sensitive data.
- Implement secure HTTP error responses.
- Develop automated security integration tests.
- Prevent database structure and internal error leakage.

## Technology Stack

| Technology | Purpose |
|---|---|
| Next.js | Application framework and API routes |
| Node.js | Backend runtime |
| TypeScript | Type-safe backend development |
| JWT / Authenticated Session | User identity verification |
| Jest / Vitest | Automated integration testing |
| Git & GitHub | Version control and code review |

## Implementation Strategy

1. Locate vulnerable route handlers accepting resource identifiers.
2. Validate the authenticated user session.
3. Reject unauthenticated requests with HTTP 401 Unauthorized.
4. Implement authorization middleware to verify resource ownership.
5. Update database queries to filter by both the resource ID and the authenticated user's email or ID.
6. Reject unauthorized resource access without exposing sensitive information.
7. Implement automated integration tests.
8. Document security improvements through a GitHub pull request.

## Security Response Handling

| Scenario | HTTP Status |
|---|---|
| Authenticated owner accesses their resource | 200 OK |
| Missing or invalid authentication | 401 Unauthorized |
| Authenticated user lacks permission | 403 Forbidden or 404 Not Found |
| Resource does not exist | 404 Not Found |
| Unexpected internal error | 500 Internal Server Error |

All error responses must avoid exposing database structures, internal implementation details, or stack traces.

## Automated Security Testing

The integration test suite will validate the following scenarios:

- [ ] Authenticated users can access their own resources.
- [ ] User A cannot access User B's resources.
- [ ] Unauthenticated requests are rejected.
- [ ] Invalid or expired sessions are rejected.
- [ ] Nonexistent resources are handled securely.
- [ ] Error responses do not expose sensitive information.

## Expected Deliverables

- Hardened backend route handlers.
- Defensive authorization middleware.
- Secure ownership-based database queries.
- Automated integration test suite.
- Git diff and pull request documenting security improvements.

## Security Principles

- Principle of Least Privilege
- Deny by Default
- Server-Side Authorization
- Resource Ownership Validation
- Secure Error Handling
- Defense in Depth

## Skills Demonstrated

- Application Security
- API Security
- Backend Development
- Authentication and Authorization
- BOLA/IDOR Remediation
- Secure Database Queries
- Automated Security Testing
- Secure Coding Practices
- Git Version Control

## References

- [OWASP IDOR Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Insecure_Direct_Object_Reference_Prevention_Cheat_Sheet.html)
- [OWASP API Security Top 10](https://owasp.org/API-Security/)
- [Next.js Documentation](https://nextjs.org/docs)
- [TypeScript Documentation](https://www.typescriptlang.org/docs/)

## Project Status

In Progress
