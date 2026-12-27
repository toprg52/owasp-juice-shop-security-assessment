# Finding 11: Reflected XSS via Order Tracking ID Parameter

**OWASP Category:** A03:2021 – Injection (XSS)
**Severity:** High
**Endpoint:** `/#/track-result?id={value}`

## Description

The order-tracking page reflects the `id` query parameter directly into the page without sanitization when no matching order is found.

## Payload

```html
<iframe src="javascript:alert(`xss`)">
```

(passed as the `id` query parameter)

## Steps to Reproduce

1. Opened a legitimate order's tracking page to observe the URL format (e.g., `/#/track-result?id=5267-aeaa4dc1b19d7164`).
2. Replaced the `id` value with the payload above and loaded the URL.

## Result

A JavaScript alert fired, confirming the unsanitized parameter was reflected into the page and executed.

## Impact

An attacker could send a victim a crafted tracking link (e.g., disguised as a legitimate order-update notification) that executes arbitrary JavaScript when opened.

## Fix

Sanitize and HTML-encode all URL parameters before rendering them in the DOM. Validate that tracking IDs match an expected format (e.g., alphanumeric with hyphens) before processing or displaying them.

## Evidence

![legitimate tracking page](../screenshots/22-track-result-baseline.png)
![alert firing with payload in URL](../screenshots/23-reflected-xss-track-result.png)
