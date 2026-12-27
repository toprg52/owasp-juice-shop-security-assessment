# Finding 12: Security Misconfigurations (Automated Scan)

**OWASP Category:** A05:2021 – Security Misconfiguration
**Severity:** Medium (aggregate; individual items range Low–Medium)
**Method:** OWASP ZAP automated scan (spider + passive scan)

## Description

An automated scan using OWASP ZAP was run against the application to complement manual testing, identifying configuration-level gaps not specifically targeted by the manual findings above.

## Key Findings

- **Vulnerable JS Library** — outdated client-side JavaScript dependencies with known CVEs
- **Content Security Policy (CSP) Header Not Set** — no CSP in place
- **Missing Anti-Clickjacking Header** (`X-Frame-Options`) — the app can be embedded in a malicious iframe for clickjacking attacks
- **Session ID in URL Rewrite** — session tokens may leak via browser history, referrer headers, or server logs
- **Cross-Domain Misconfiguration / Cross-Domain JavaScript Source File Inclusion** — overly permissive cross-origin policies
- Lower-priority informational items: Private IP Disclosure, Timestamp Disclosure, X-Content-Type-Options Header Missing

## Impact

These are defense-in-depth gaps. Individually lower severity than the actively exploited vulnerabilities (Findings 1–11), but they removed layers that could have reduced the impact of the XSS findings above — notably, a properly configured CSP would likely have blocked all three XSS payloads (Findings 9–11) from executing.

## Fix

Set `Content-Security-Policy`, `X-Frame-Options`, and `X-Content-Type-Options` headers; update outdated JavaScript dependencies; avoid passing session identifiers in URLs.

## Evidence

![ZAP alerts list (first half)](../screenshots/24-zap-alerts-list-1.png)
![ZAP alerts list (second half)](../screenshots/25-zap-alerts-list-2.png)
