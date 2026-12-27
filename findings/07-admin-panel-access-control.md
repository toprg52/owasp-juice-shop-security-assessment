# Finding 7: Admin Panel Accessible via Discoverable Client-Side Route

**OWASP Category:** A01:2021 – Broken Access Control
**Severity:** Medium
**Endpoint:** `/#/administration`

## Description

The admin panel's route is defined in client-side JavaScript (`main-es2015.js`) alongside all other application routes. The frontend hides the navigation link for non-admin users, but the route itself is fully discoverable by inspecting the bundled JavaScript.

## Steps to Reproduce

1. Opened Firefox's Debugger, loaded `main.js`, and searched for "admin".
2. Found a route definition: `path: "administration"`.
3. While authenticated as admin (via Finding 1), navigated directly to `/#/administration`.

## Result

The admin panel loaded in full, displaying all registered users and all customer feedback, including the ability to permanently delete feedback entries.

## Impact

While this specific route still required an elevated (admin) token to load data, the broader pattern — every application route being discoverable in bundled client-side JavaScript — shows the app exposes its entire structure to any visitor, reducing the obscurity often (wrongly) relied on as a security layer. The panel also permits destructive actions (feedback deletion) without additional confirmation or an audit trail.

## Fix

Enforce authorization checks server-side for every sensitive endpoint regardless of frontend routing. Avoid relying on hidden/obscured routes as a security control. Add confirmation and audit logging for destructive admin actions.

## Evidence

![JavaScript source showing the discovered route](../screenshots/16-debugger-admin-route.png)
![live admin panel with user list and feedback](../screenshots/17-admin-panel-access.png)
