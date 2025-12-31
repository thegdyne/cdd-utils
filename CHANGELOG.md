# Changelog

All notable changes to cdd-utils will be documented in this file.

## [0.1.0] - 2025-01-01

### Added
- Initial release
- `utf8` command for encoding hygiene
  - `--report` mode: scan and list non-ASCII
  - `--dry-run` mode: preview fixes
  - `--dry-run --smart` mode: categorize legitimate vs suspicious
  - `--fix` mode: normalize all to ASCII
  - `--smart-fix` mode: fix only suspicious (clustered) characters
  - Automatic backup creation
  - Extension filtering (`--ext`)
