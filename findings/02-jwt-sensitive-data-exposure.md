# Finding 2: Password Hash Exposed in JWT Payload

**OWASP Category:** A02:2021 – Cryptographic Failures
**Severity:** High
**Endpoint:** `POST /rest/user/login` (response token)

## Description

The JWT issued on login includes the user's password hash in its payload. JWT payloads are Base64-encoded, not encrypted, so this data is readable by anyone who obtains the token.

## Steps to Reproduce

1. Authenticate (e.g., via Finding 1) and obtain the JWT.
2. Decode the middle (payload) segment of the token as Base64 (e.g., using Burp Decoder).

## Result

The decoded payload includes `id`, `email`, `role`, and critically, a `password` field containing a 32-character hash (consistent with MD5).

## Impact

If an attacker obtains a token (via interception, XSS, or other means), they can extract the password hash and attempt offline cracking. The use of MD5, a known-weak hashing algorithm, compounds the risk.

## Fix

Never include password hashes or other sensitive fields in JWT payloads — only include the minimal claims needed for authorization. Use a modern, slow hashing algorithm (bcrypt, argon2) for password storage.

## Evidence

![Burp Decoder showing the decoded payload with the password hash](../screenshots/05-jwt-decoder-password-hash.png)
