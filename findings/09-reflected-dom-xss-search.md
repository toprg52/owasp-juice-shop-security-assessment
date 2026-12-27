# Finding 9: Reflected/DOM XSS via Search Bar

**OWASP Category:** A03:2021 – Injection (XSS)
**Severity:** High
**Endpoint:** Product search bar / `/rest/products/search`

## Description

The product search feature reflects user input directly into the DOM without sanitizing HTML/JavaScript content.

## Payload

```html
<iframe src="javascript:alert(`xss`)">
```

## Steps to Reproduce

1. Entered the payload into the product search bar.
2. Submitted the search.

## Result

A JavaScript alert fired, confirming arbitrary script execution via the search input. This technique (an iframe with a `javascript:` URI) is also known as Cross-Frame Scripting (XFS).

## Impact

An attacker could craft a malicious search URL (e.g., shared via a phishing link) that executes arbitrary JavaScript in a victim's browser session, potentially stealing session data or performing actions as the victim.

## Fix

Sanitize and HTML-encode all user input before rendering it in the DOM. Apply a Content Security Policy (CSP) to restrict inline script/iframe execution as defense in depth.

## Evidence

![alert firing with payload visible in the URL](../screenshots/19-dom-xss-alert.png)
