# Finding 3: Weak/Guessable Passwords

**OWASP Category:** A07:2021 – Identification and Authentication Failures
**Severity:** High
**Endpoint:** `POST /rest/user/login`

## Description

Multiple accounts, including the administrator, use weak or easily-guessable passwords, and the application enforces no rate-limiting or account lockout on failed login attempts.

## Accounts Affected

- **`admin@juice-sh.op`** — password `admin123`, discovered via dictionary attack
- **`mc.safesearch@juice-sh.op`** — password `Mr. N00dles`, discovered via OSINT

## Steps to Reproduce (admin account)

1. Captured a baseline login request in Burp and sent it to Intruder.
2. Set a payload position on the password field.
3. Loaded SecLists' `best1050.txt` wordlist (1,049 entries).
4. Ran the attack and sorted results by status code.

## Result

Request #117 (password `admin123`) returned HTTP 200 OK while all other 1,048 attempts returned 401 Unauthorized — no lockout, rate-limiting, or CAPTCHA was encountered during the attack.

A second weak credential (`mc.safesearch@juice-sh.op` / `Mr. N00dles`) was identified via publicly available promotional material referencing the password with a leetspeak substitution (o → 0).

## Impact

Weak passwords combined with no brute-force protection make credential compromise straightforward via both automated (dictionary attack) and manual (OSINT) methods — including against the administrator account.

## Fix

Enforce strong password policies, implement account lockout or exponential backoff after repeated failed attempts, add rate-limiting/CAPTCHA to the login endpoint, and avoid publishing password hints in any public-facing material.

## Evidence

![Intruder results showing the successful 200 OK](../screenshots/06-intruder-bruteforce-results.png)
![response detail confirming login success](../screenshots/07-intruder-response-detail.png)
![login attempt with OSINT-derived password](../screenshots/08-mcsafesearch-login-form.png)
![confirmed login](../screenshots/09-mcsafesearch-logged-in.png)
