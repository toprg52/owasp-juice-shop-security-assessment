# Finding 8: IDOR — Shopping Basket Access

**OWASP Category:** A01:2021 – Broken Access Control
**Severity:** High
**Endpoint:** `GET /rest/basket/{id}`

## Description

The basket endpoint does not verify that the requesting user owns the basket ID being requested, allowing any authenticated user to view other users' baskets by changing a numeric ID.

## Steps to Reproduce

1. While authenticated, captured the request for one's own basket: `GET /rest/basket/1`.
2. Sent the request to Repeater and changed the ID to `2`.

## Result

HTTP 200 OK, returning a different basket's contents (different `UserId` and products) than the authenticated user's own basket.

## Impact

Any authenticated user can view — and potentially modify — other users' shopping baskets, violating data privacy and potentially allowing manipulation of others' orders.

## Fix

Enforce object-level authorization on every request — verify server-side that the requested resource ID belongs to the currently authenticated user, rather than trusting the client-supplied ID alone.

## Evidence

![Repeater request/response for `/basket/2`](../screenshots/18-idor-basket-request-response.png)
