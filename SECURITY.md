# Security policy

## Supported versions

Only the latest `main` receives security fixes. This repository is a method (Markdown files, templates and a few small scripts), not a versioned package: always use the current `main`.

## Reporting a vulnerability

Please do **not** open a public issue. Report it privately through GitHub: open the repository's **Security** tab and click **Report a vulnerability**, or go directly to <https://github.com/getlytos/lytos-method/security/advisories/new>.

Useful details: the file or script concerned, how you ran it, and the smallest steps that reproduce the problem.

## What to expect

An acknowledgement within a few days and a fix or a clear answer as soon as it can be investigated. Credit is given in the advisory unless you prefer otherwise.

## Scope

In scope: `install.sh` (which users run through `curl | bash`), `scripts/generate-board.py`, and the GitHub Actions workflows in `.github/workflows/` and `starter/`, which users copy into their own repositories. Reports about command injection, writing outside the target folder, executing unintended commands, or leaking private data are welcome.

Out of scope: the contents of the documentation itself, and findings that need a hostile local environment you already control.
