# Changelog

All notable changes to this project will be documented in this file.

## [1.2.1] - 2026-12-03

### Bug Fixes

- **deps:** Update symfony/filesystem for CVE-2026-135803 (#20)

### CI/CD

- Auto-merge dependabot github-actions minor/patch (#17)
- Sync dependabot-auto-merge with the approved template (#19)

## [1.2.0] - 2026-11-04

### CI/CD

- Auto-merge dependabot github-actions minor/patch

### Dependencies

- **deps:** Bump orhun/git-cliff-action (#10)
- **deps:** Bump shivammathur/setup-php (#11)
- **deps:** Bump stefanzweifel/git-auto-commit-action (#13)

### Miscellaneous Tasks

- Upgrade to Laravel Zero 13

### Other

- Auto-assign issues and pull requests

Co-Authored-By: Claude Opus 5.5 <noreply@anthropic.com>

## [1.1.6] - 2026-09-24

### Bug Fixes

- Ignore Unix-only platform reqs on Windows composer install

### CI/CD

- Pass release version input through env
- Standardize dependabot config
- Standardize tests workflow
- Remove run-tests.yml (replaced by tests.yml)
- Standardize tests workflow

### Dependencies

- **deps:** Bump orhun/git-cliff-action from 4.8.0 to 4.9.0

### Documentation

- Point tests badge to tests.yml

## [1.1.5] - 2026-09-08

### Bug Fixes

- **ci:** Publish release as draft until PHAR asset is attached

### Documentation

- Add Buy Me a Coffee sponsor link
- Standardize README section structure

### Miscellaneous Tasks

- Add GitHub Sponsors to FUNDING.yml

## [1.1.4] - 2026-08-26

### Features

- Rewrite APP_URL host when copying .env from main worktree

## [1.1.3] - 2026-08-24

### CI/CD

- **release:** Generate CHANGELOG.md and release notes with git-cliff

### Features

- Copy .env from main worktree before install when run from a linked git worktree

## [1.1.2] - 2026-08-21

### Bug Fixes

- Only queue composer post-update-cmd when the script is defined

## [1.1.1] - 2026-08-18

### Features

- Support yarn and bun, ask before guessing on ambiguous package.json

## [1.1.0] - 2026-08-14

### Features

- Add self-update and global/per-repo config

## [1.0.0] - 2026-08-14

### CI/CD

- Add run-tests, code-style, and release workflows

### Documentation

- Add portfolio banner and expand README

### Other

- Initial commit

CLI tool that detects composer.json/package.json/pnpm-lock.yaml in a
directory and runs the matching install/build commands. Built with
Laravel Zero, modeled on the other CLIs in this monorepo.


