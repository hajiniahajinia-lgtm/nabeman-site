# Repository layout — نه به من

## Current layout policy

This repository is a PHP website deployed on Tetrahost. Its root directory intentionally contains public entry points and legacy PHP endpoints. Keep those files at the repository root unless every URL, include/require path, rewrite rule, scheduled task, and deployment rule has been audited and updated together.

## Directory responsibilities

- `.github/workflows/`: CI and deployment workflows.
- `docs/`: operational runbooks, architecture notes, deployment guidance, and repository documentation.
- `migrations/`: ordered database migration scripts; review and back up the database before any execution.
- `tests/`: automated and contract tests.
- Repository root: public HTML/PHP entry points and root-relative application assets/configuration expected by the current hosting layout.

## Safety rules

- Keep the Tetrahost-specific `db.php` out of Git and do not overwrite the host copy during deployment.
- Never commit credentials, database dumps, backups, session data, or production secrets.
- Do not move public PHP endpoints into subdirectories as a cosmetic cleanup.
- Do not run SQL migrations as part of a file deployment.
- Keep host deployment configuration separate from application source.
- Make structural changes on a dedicated branch and review the resulting diff before merging.

## Deployment note

The current `.cpanel.yml` copies selected root-level files to the Tetrahost document root. Moving files or changing its exclusions can alter live deployment behavior. Treat any change to that file as a deployment change requiring a separate review.
