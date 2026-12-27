# Finding 6: Poison Null Byte — File-Type Filter Bypass

**OWASP Category:** A03:2021 – Injection / Improper Input Validation
**Severity:** High
**Endpoint:** `/ftp/<filename>`

## Description

The file-serving route restricts downloads to `.md` and `.pdf` extensions via a filename string check, but this check can be bypassed using a URL-encoded null byte.

## Payload

```
package.json.bak%2500.md
```

## Steps to Reproduce

1. Requested `/ftp/package.json.bak` directly — received a 403 error ("Only .md and .pdf files are allowed!").
2. Requested `/ftp/package.json.bak%2500.md` instead.

## Result

The request succeeded and downloaded the actual `package.json.bak` file, bypassing the extension filter entirely. The URL-encoded null byte (`%2500`) terminates the string during file-handling, causing the server to serve the original file despite the extension check passing against the appended `.md`.

## Impact

The file-extension allowlist can be trivially bypassed, exposing any file in the directory regardless of the intended restriction. Combined with Finding 5 (public FTP directory), this significantly increases exposure.

## Fix

Do not rely on filename/extension string matching for access control. Sanitize and reject null bytes and other control characters in all user-supplied input before using it in file-system operations.

## Evidence

![403 error on direct request](../screenshots/14-bak-403-before.png)
![successful download via null byte bypass](../screenshots/15-bak-nullbyte-bypass-success.png)
