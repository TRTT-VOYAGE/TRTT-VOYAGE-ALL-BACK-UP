# TRTT-VOYAGE-ALL-BACK-UP — Documentation

> **Repository ID:** 1471725091  
> **Verified GitHub visibility:** private (2026-12-05)  
> **Role:** Private backup and recovery copy; not canonical source of truth

This repository is a backup destination for selected project materials. Canonical repositories remain authoritative for code, issues, pull requests, releases and history. The backup repository is not an autonomous synchronization or restore service.

## Start here

- [Architecture and boundaries](handbook/architecture.md)
- [Getting started](handbook/getting-started.md)
- [Operating guide](handbook/operations.md)
- [Security and privacy](handbook/security.md)
- [Troubleshooting](handbook/troubleshooting.md)
- [Evidence and change records](handbook/evidence.md)

## Repository boundary

Do not overwrite or delete backup history as routine maintenance. Preserve source repository ID, ref, commit SHA, capture date, method, integrity result and isolated restore result. Never treat a successful copy as a verified recovery.


## Existing repository material
The root README and existing backup/security/provenance documents remain the starting point.

## Preservation rule

Existing docs/, wiki/, snapshot, recovery and evidence files are preserved. This handbook is additive and does not replace existing records or silently migrate content.

## Evidence standard

Use PASS, FAIL, NOT TESTED, NOT VERIFIED and BLOCKED accurately. A snapshot, catalogue entry, backup job or written recovery plan is not proof of a successful restore or live recovery service.
