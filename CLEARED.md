# Managed, security-reviewed copy

This fork exists so that installs come from code that has been read first.

- `master` follows upstream (wiedehopf/graphs1090) and is **not** reviewed.
- `cleared` is the only branch the installer in this fork uses. It moves only
  after the incoming upstream changes have been reviewed.

## Current clearance

- Upstream commit reviewed: `2f9631489b8686773d62037159003ee283465940` (2026-10-19), version 1.0.1.
- Reviewed 2026-12-04. Read in full: `install.sh`, `malarky.sh`, `malarky.conf`,
  `service.service`, `service-graphs1090.sh`, `system_stats.py`, `readback.sh`,
  `rrd-restore.sh`, `rrd-integrate-old.sh`, and the start of `boot.sh`.
  Pattern-scanned, not read line by line: every other script, including
  `graphs1090.sh` and `dump1090.py` (network access, downloads, remote
  execution, encoded content, scheduled jobs, account or login changes).
- Findings: no network access outside the installer. The installer downloads
  OS packages with apt and this repository. `dump1090.py` reads the decoder's
  statistics from the locally configured address. The bundled jQuery 3.6.4
  matches the publisher's checksum.

## Changes made to upstream in `cleared`

- `install.sh` installs and version-checks from this fork's `cleared` branch
  instead of upstream `master`.
- Removed from `install.sh`: an Ubuntu-only download of a package over plain
  HTTP, and an edit to another vendor's updater script. Neither applies here.

## Updating

1. Sync `master` with upstream.
2. Review `git diff cleared..master`.
3. If clean, merge into `cleared`, re-apply the `install.sh` changes above if
   they conflict, and update this file.
