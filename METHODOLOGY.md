# Methodology

## Approach

Testing followed a structured progression through the OWASP Top 10 (2021), combining manual exploitation with automated scanning:

1. **Reconnaissance** — mapped the application's structure via browser interaction and Burp Suite's HTTP history, identifying REST/API endpoints, client-side routes (via bundled JavaScript), and exposed directories.
2. **Injection testing** — tested login and search inputs for SQL injection and XSS.
3. **Authentication testing** — attempted dictionary-based brute-forcing, tested password-reset security questions, and used OSINT to find credential hints.
4. **Access control testing** — tested for IDOR by manipulating object IDs, and checked whether admin-only routes enforced server-side authorization.
5. **Automated scanning** — ran an OWASP ZAP automated scan (spider + passive scan) to catch configuration issues not covered by manual testing.

## Tools Used

- **Burp Suite Community Edition** — HTTP interception, request manipulation (Repeater), and dictionary attacks (Intruder)
- **OWASP ZAP** — automated spidering and passive vulnerability scanning
- **Browser DevTools (Firefox)** — JavaScript source inspection, route discovery
- **Manual OSINT** — publicly available promotional material used to identify weak credentials

## Limitations

This assessment focused on the OWASP Top 10 categories most relevant to the application and did not attempt to exhaustively test every possible challenge/vulnerability present in Juice Shop. Testing was performed in a lab environment with full knowledge of the target being intentionally vulnerable.
