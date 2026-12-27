# Finding 5: Public FTP Directory Exposing Confidential/Backup Files

**OWASP Category:** A01:2021 – Broken Access Control
**Severity:** High
**Endpoint:** `/ftp/`

## Description

An `/ftp/` directory linked from the application's "Terms of Use" page has directory listing enabled and requires no authentication, exposing confidential and backup files.

## Steps to Reproduce

1. Followed the "Check out our terms of use" link from the About Us page, which pointed to `/ftp/legal.md`.
2. Navigated directly to `/ftp/` to view the full directory listing.

## Result

The directory listing revealed multiple files, including:
- `acquisitions.md` — marked "confidential, do not distribute," containing planned company acquisitions
- `incident-support.kdbx` — an exposed KeePass password database file
- `package.json.bak` / `package-lock.json.bak` — backup files leaking dependency versions
- `coupons_2013.md.bak` — old backup file

## Impact

Confidential business documents are exposed to any visitor. The exposed `.kdbx` file could be targeted for offline password cracking. Backup files leak internal dependency information that could be cross-referenced against known CVEs.

## Fix

Disable directory listing on the web server, move all internal/confidential files outside the public web root, and remove backup files from production deployments.

## Evidence

![full directory listing](../screenshots/12-ftp-directory-listing.png)
![confidential document content](../screenshots/13-acquisitions-md-content.png)
