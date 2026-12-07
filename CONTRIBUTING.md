# Contributing to TRTT Voyage All Back-Up

This repository is a **private backup and recovery destination**. Canonical repositories remain the source of truth. A backup copy does not authorize source changes, publication or destructive cleanup.

## 1. Authority and scope

- The Owner retains final authority over backup scope, retention, recovery and access.
- Keep this repository private.
- Work only on the task assigned to this repository.
- Do not change canonical source repositories from a backup task.
- Do not publish backup contents, private URLs, screenshots or recovery details.

## 2. Required GitOps workflow

1. Inspect the current backup inventory and source provenance before changing anything.
2. Create a feature branch from the latest `main`.
3. Make one scoped change per pull request.
4. Preserve existing snapshots and history.
5. Validate metadata and integrity relevant to the change.
6. Record exact commands, evidence and results; use `NOT TESTED` when a check was not run.
7. Inspect the final diff and read back changed files from the branch.
8. Wait for Owner review and merge. Never push directly to `main` or force-push.

## 3. Snapshot provenance

For every new or changed backup record, capture where applicable:

- Source repository name and immutable repository ID
- Source branch/ref and exact commit SHA
- Capture timestamp and backup method
- Destination path and resulting backup commit/SHA
- Integrity-check method and result
- Restore-test environment, command and result

Preserve upstream licences, copyright notices, attribution and provenance. Do not label third-party or unclear-provenance material as original TRTT-owned work.

## 4. Integrity and restore claims

- A backup is not verified until its contents or checksums have been validated.
- A backup is not restore-ready until an isolated restore test has succeeded.
- Record separate outcomes for capture, integrity verification and restore testing.
- Never invent a successful backup, checksum, restore or recovery result.
- Mark unavailable evidence `NOT TESTED` or `BLOCKED`.

## 5. Destructive and sensitive operations

- Never delete, overwrite, prune or replace existing backup history as routine synchronization.
- Retention changes, bulk replacement, restore into a canonical repository, visibility changes and destructive cleanup require separate explicit Owner approval.
- Never commit credentials, recovery codes, private keys, personal records or unredacted environment files.
- Keep examples synthetic and redact sensitive metadata.

## 6. Pull request checklist

- [ ] One scoped backup/recovery task
- [ ] Source repository and immutable source SHA recorded
- [ ] Existing snapshots and history preserved
- [ ] Licence and provenance notices retained
- [ ] Integrity/restore evidence reported accurately
- [ ] No secrets or private data exposed
- [ ] Diff inspected; changed files read back
- [ ] Owner review and required checks complete before merge

The existence of a backup file is not proof of recoverability. Evidence is required.
