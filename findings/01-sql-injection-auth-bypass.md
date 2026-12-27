# Finding 1: SQL Injection → Admin Authentication Bypass

**OWASP Category:** A03:2021 – Injection
**Severity:** Critical
**Endpoint:** `POST /rest/user/login`

## Description

The login endpoint builds its SQL query by directly concatenating user-supplied input, without parameterization or input sanitization.

## Payload

```json
{"email":"' or 1=1-- ","password":"demo123"}
```

## Steps to Reproduce

1. Send a POST request to `/rest/user/login` with the payload above.
2. The injected `'` breaks out of the SQL string literal, `1=1` makes the WHERE clause always true, and `-- ` comments out the remainder of the query (including the password check).

## Result

HTTP 200 OK. The server returned a valid JWT for `admin@juice-sh.op` — the first user in the database — without any valid password.

## Impact

Full authentication bypass. An attacker can log into any account, including the administrator, without knowing any credentials.

## Fix

Use parameterized queries / prepared statements, or an ORM's safe query builder, instead of string concatenation for building SQL queries.

## Evidence

![normal login page](../screenshots/01-login-form-baseline.png)
![Repeater request/response showing 200 OK](../screenshots/02-sqli-repeater-request-response.png)
![decoded JWT showing admin email](../screenshots/03-sqli-decoded-jwt-admin.png)
![logged in as admin in the browser](../screenshots/04-sqli-logged-in-browser.png)
