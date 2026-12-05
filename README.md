# TRTT VOYAGE — Backup and Recovery Repository

**Role:** private recovery copy for selected TRTT Voyage / DR-DK project materials.

This repository is a backup destination, not the canonical source of truth, not the owner-facing Command Center, and not an autonomous synchronization or restore service.

## Operating rules

- Canonical repositories remain the authoritative source for their code, issues, pull requests, releases and histories.
- Record the source repository, immutable repository ID, branch/ref, commit SHA, capture date and backup method for every backup snapshot.
- Preserve upstream licenses, copyright notices, attribution and provenance. A backup copy does not make third-party material TRTT-owned.
- Keep this repository private. Never expose private backup URLs, personal records, credentials, recovery codes or sensitive operational data.
- Do not overwrite or delete backup history as part of routine synchronization. Any retention or destructive cleanup requires a separately approved plan.
- A backup is not considered reliable until integrity is checked and an isolated restore test succeeds.
- Use feature branches and PRs for changes to this repository; never push directly to main.

## Security and licensing

The root LICENSE reserves rights only in original first-party materials owned by Abu Taher / TRTT VOYAGE. It does not relicense copied repositories, upstream code, assets or third-party documents. See [Third-Party Notices](THIRD-PARTY-NOTICES.md), [Security Baseline](docs/SECURITY-BASELINE.md) and [License & Provenance](docs/LICENSE-AND-PROVENANCE.md).

## Recovery evidence

For each backup/restore event, record source identity, source SHA, backup SHA, timestamp, integrity result, restore environment and test outcome. Label missing evidence NOT TESTED. Do not claim successful recovery from the existence of a backup file alone.

## Current verification boundary

This repository's private visibility does not prove encryption at rest beyond GitHub's service controls, independent off-platform backup, restore readiness, secret scanning, collaborator review or branch protection. These controls remain NOT VERIFIED unless separately tested.
