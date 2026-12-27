# OWASP Juice Shop — Web Application Penetration Test Report

**Author:** Ryan Gupta  
**Role:** Security Researcher / Penetration Tester

## Overview

This repository documents a hands-on web application security assessment conducted against [OWASP Juice Shop](https://owasp-juice.shop/), an intentionally vulnerable application maintained by OWASP for security training. The assessment combines manual exploitation (Burp Suite) with automated scanning (OWASP ZAP), and is structured around the OWASP Top 10 (2021).

The goal of this project was to practice and demonstrate a real-world penetration testing workflow: reconnaissance, exploitation, impact validation, and remediation reporting — the same process used in professional application security engagements.

## Scope

- OWASP Juice Shop web application (lab instance)
- Authentication & session management
- Authorization and access control
- Input validation and output encoding
- Client-side and server-side security controls
- HTTP security configuration

## Methodology

1. **Reconnaissance** — mapped application structure, REST/API endpoints, and client-side routes via browser DevTools and Burp Suite's HTTP history
2. **Manual exploitation** — tested and validated vulnerabilities using Burp Suite (Repeater, Intruder, Decoder)
3. **Automated scanning** — ran OWASP ZAP to identify configuration-level issues complementing the manual findings
4. **Risk analysis** — rated each finding by severity, aligned with OWASP Top 10 (2021) categories
5. **Professional reporting** — documented each finding with reproduction steps, impact, and remediation guidance

Full methodology details: [METHODOLOGY.md](METHODOLOGY.md)

## Key Vulnerabilities Identified

| # | Finding | OWASP Category | Severity |
|---|---|---|---|
| 1 | [SQL Injection → Admin Authentication Bypass](findings/01-sql-injection-auth-bypass.md) | A03:2021 – Injection | Critical |
| 2 | [Password Hash Exposed in JWT Payload](findings/02-jwt-sensitive-data-exposure.md) | A02:2021 – Cryptographic Failures | High |
| 3 | [Weak/Guessable Passwords](findings/03-weak-passwords.md) | A07:2021 – Auth Failures | High |
| 4 | [Account Takeover via Guessable Security Question](findings/04-password-reset-security-question.md) | A07:2021 – Auth Failures | Medium-High |
| 5 | [Public FTP Directory Exposing Confidential/Backup Files](findings/05-ftp-directory-exposure.md) | A01:2021 – Broken Access Control | High |
| 6 | [Poison Null Byte — File-Type Filter Bypass](findings/06-null-byte-bypass.md) | A03:2021 – Injection | High |
| 7 | [Admin Panel Accessible via Discoverable Route](findings/07-admin-panel-access-control.md) | A01:2021 – Broken Access Control | Medium |
| 8 | [IDOR — Shopping Basket Access](findings/08-idor-basket.md) | A01:2021 – Broken Access Control | High |
| 9 | [Reflected/DOM XSS via Search Bar](findings/09-reflected-dom-xss-search.md) | A03:2021 – Injection | High |
| 10 | [Persistent XSS via HTTP Header](findings/10-persistent-xss-header.md) | A03:2021 – Injection | Critical |
| 11 | [Reflected XSS via Order Tracking ID](findings/11-reflected-xss-tracking.md) | A03:2021 – Injection | High |
| 12 | [Security Misconfigurations (Automated Scan)](findings/12-zap-automated-scan.md) | A05:2021 – Security Misconfiguration | Medium |

**12 findings** spanning **5 of the OWASP Top 10 (2021)** categories, each with full proof-of-concept, screenshots, impact analysis, and remediation guidance.

## Tools Used

- **Burp Suite Community Edition** — interception, Repeater, Intruder, Decoder
- **OWASP ZAP** — automated spidering and passive vulnerability scanning
- **Browser Developer Tools** — JavaScript source inspection and route discovery

## Repository Structure

```
.
├── README.md
├── METHODOLOGY.md
├── findings/        → one markdown report per vulnerability
└── screenshots/     → supporting evidence for each finding
```

## Disclaimer

This assessment was performed against a deliberately vulnerable lab application (OWASP Juice Shop) for educational purposes only. No production systems were tested, and all techniques described here were applied exclusively within an authorized, isolated lab environment.
