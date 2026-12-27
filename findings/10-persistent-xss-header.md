# Finding 10: Persistent XSS via `True-Client-IP` Header

**OWASP Category:** A03:2021 – Injection (XSS)
**Severity:** Critical
**Endpoint:** Logout endpoint (`/rest/saveLoginIp`), rendered on "Last Login IP" page

## Description

The application logs the value of the client-supplied `True-Client-IP` header as the "last login IP," without validating that it is a well-formed IP address or sanitizing it before later rendering it in the DOM.

## Payload

```
True-Client-IP: <iframe src="javascript:alert(`xss`)">
```

## Steps to Reproduce

1. Intercepted the logout request (`GET /rest/saveLoginIp`) in Burp.
2. Added the header above in place of a real IP value, then forwarded the request.
3. Logged back in and navigated to the "Last Login IP" page.

## Result

A JavaScript alert fired on page load, and the application confirmed: "You successfully solved a challenge: HTTP-Header XSS."

## Impact

Unlike a reflected XSS (which requires tricking a victim into clicking a crafted link), this payload is **stored server-side** and executes for any user — including other administrators — who later views the affected page, without needing a separate malicious link. This significantly raises severity, as it could be used to directly target privileged users.

## Fix

Never trust client-supplied headers (such as `True-Client-IP` or `X-Forwarded-For`) as sanitized input. Validate that IP-related header values match a valid IP address format before storing or rendering them, and apply output encoding wherever stored values are rendered in the DOM.

## Evidence

![intercepted request with header added](../screenshots/20-persistent-xss-header-request.png)
![alert firing with in-app confirmation banner](../screenshots/21-persistent-xss-alert-confirmed.png)
