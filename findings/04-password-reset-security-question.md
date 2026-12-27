# Finding 4: Account Takeover via Guessable Security Question

**OWASP Category:** A07:2021 – Identification and Authentication Failures
**Severity:** Medium-High
**Endpoint:** Forgot Password flow (`/#/forgot-password`)

## Description

The password-reset flow uses a security question system where answers can be derived through basic OSINT, without any rate-limiting on reset attempts.

## Steps to Reproduce

1. Entered the target account's email (`jim@juice-sh.op`) on the Forgot Password page.
2. The security question displayed: "Your eldest sibling's middle name?"
3. Using the app's Star Trek theming as a clue, identified that "Jim" corresponds to James T. Kirk, whose canonical brother is Sam(uel) Kirk.
4. Entered "Samuel" as the answer and set a new password.

## Result

Password reset succeeded, and the account was accessed with the new password.

## Impact

Security questions based on predictable, publicly researchable, or thematically-hinted facts provide weak protection and can be bypassed through manual research rather than any technical exploit.

## Fix

Avoid using security questions as the sole account-recovery mechanism. Use time-limited reset tokens sent to a verified email or phone number instead. If questions must be used, allow custom user-defined questions rather than predictable defaults.

## Evidence

![reset form with security question](../screenshots/10-password-reset-form.png)
![confirmed account access after reset](../screenshots/11-logged-in-as-jim.png)
