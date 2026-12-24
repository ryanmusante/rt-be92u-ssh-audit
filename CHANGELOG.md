# Changelog

All notable changes to the ASUS RT-BE92U audit runbook are recorded here using [Keep a Changelog 1.1.0](https://keepachangelog.com/en/1.1.0/). Dated documentation revisions retain the version of the runbook they update.

Use the [current runbook](rt-be92u-ssh-audit.pdf) and [README](README.md) for audit procedures. **Do not repeat older procedures that changed settings or collected private data.**

## [Unreleased]

## 1.9.1 documentation revision - 2026-12-23

### Added

- Added the optional [listener check](README.md#optional-listener-check) to the README.

### Fixed

- Updated `L-01` to cite ASUS guidance on automatic DNS over HTTPS in browsers.
- Aligned `I-01` with the restart scheduling controls ASUS documents.
- Verified the [October firmware ZIP](README.md#verify-the-october-firmware-listing) against the SHA-256 digest on both ASUS support pages. Updated the printed runbook, page links and [PDF digest](README.md#verify-the-pdf).

### Security

- Updated the [optional collector](README.md#optional-ssh-snapshot) to flag malformed replies, including embedded NUL bytes. Separated SSH diagnostics from collected values and made terminal control characters visible.
- Checked the exit status of every stage in each local pipeline.
- Kept SSH in the foreground and disabled tunnel forwarding, local commands, DNS-based host key verification and external host key lookups.
- Preserved OpenSSH warnings even when the client configuration requested quiet logging.
- Requested the default SSH session type in the preview and both checks so an inherited `SessionType none` could no longer suppress remote commands.
- Updated `I-04` to flag blank output, missing rows, BusyBox diagnostics and output that reached the display limit even when SSH reported success.
- Required `I-04` to validate every socket row, including the port. Tested complete, missing and malformed tables with synthetic IPv4 and IPv6 data.

## 1.9.1 documentation revision - 2026-12-17

### Fixed

- Tagged the recurring title and page number as footer text on all 14 numbered pages. Preserved the visible content and page links.

### Security

- Explained how to [check command-specific OpenSSH settings](README.md#optional-ssh-snapshot) before collection. A preview without a remote command can miss a matching rule.

## 1.9.1 documentation revision - 2026-12-16

### Added

- Linked all 24 [checks](README.md#check-index) to their printed pages.
- Added scoring examples for disabled SSH, LAN-only FTP, missing DNS evidence and unreadable sensors.
- Explained how to handle stalled SSH reads and why a snapshot cannot restore router settings.
- Added the November and December [ASUS series advisories](README.md#firmware-and-source-confidence) alongside the model’s October firmware release.
- Added an [offline firmware digest check](README.md#verify-the-october-firmware-listing) for the October release and distinguished the firmware digest from the PDF digest.

### Changed

- Replaced the blank state column and handwriting lines with a [worked verdict](rt-be92u-ssh-audit.pdf#page=2) and supporting evidence. The example shows how an unresolved DNS policy affects the verdict.
- Clarified log timing, remote administration and WPS checks.
- Distinguished the password rules for build `38961` from later ASUS recommendations. That build enabled HTTPS on port `8443` and disabled UPnP by default. Upgrades could retain older settings.
- Updated the WAN, fish, Linux and Merlin references. Expanded accessible link labels while preserving all 24 checks, the page labels and the 15-page layout.
- Updated the [PDF size and SHA-256](README.md#verify-the-pdf).

### Fixed

- Kept each example state with its row when extracting text from the PDF.
- Corrected `M-02` on printed page 7. Opportunistic DNS over TLS (DoT) scores `FAIL`. An unidentified policy remains `UNKNOWN`.

### Security

- Restricted the [optional SSH snapshot](README.md#optional-ssh-snapshot) and listener check to direct public-key sessions without connection sharing or X11 forwarding.
- Applied the same connection timeouts, command timeouts and host key protections to both checks.
- Documented inherited SSH settings and added a local check for identities and certificates, including the `-cert.pub` files OpenSSH checks when no certificate is specified.
- Identified the independent evidence needed to grade DNS privacy.
- Excluded resets from the audit.

## 1.9.1 documentation revision - 2026-12-15

### Changed

- Clarified [verdicts and exclusions](README.md#record-the-result) for 20 graded checks and four `INFO` rows. Preserved all check IDs and the 15-page layout.
- Separated model-specific firmware status under `H-01` from series advisories. Distinguished stock documentation from implementation examples and flagged uncertain version suffixes.

### Fixed

- Aligned the sequence on printed pages 2 and 3. Checks `C-01` and `C-02` precede optional collection, followed by `C-03` and `C-04`.
- Repaired worksheet links, page labels and paragraph wrapping in the tagged PDF. Updated the file size and digest.

### Security

- Replaced broad captures with a limited, private snapshot. Stopped collection on SSH errors, excluded partial files and marked malformed numeric readings `UNKNOWN`.
- Replaced active login, startup and storage tests with local inspection. Kept disabled services off and separated incident response from maintenance.
- Clarified that WAN SSH fails local policy even behind an upstream firewall. Local checks cannot establish WAN isolation.

## [1.9.1] - 2026-12-05

### Changed

- Clarified that `I-01` compares the reboot schedule with the owner’s settings. Preserved the pass criteria and remedies.

## [1.9.0] - 2026-12-03

### Added

- Added severity badges and definitions.
- Added a cover with a table of contents, check counts and snapshot handling rules.

### Changed

- Expanded the tagged runbook from 13 to 15 pages and added a PDF/UA-1 identifier. Updated the summary to use printed pages 1–14 after the cover.

## [1.8.0] - 2026-11-21

### Added

- Added checks for WAN FTP under `C-04` and anonymous FTP under `M-06`.
- Added FTP, WAN address and IPv6 fields to the collector.
- Extended `C-01` to cover persistent logs, web logins, live key fingerprints and unexpected scheduler changes.
- Expanded the reference list to 39 sources and identified open questions about October advisories, guest networks and `/jffs` permissions.

### Changed

- Retained `102_40497` as the baseline and limited external tests to public WAN addresses and applicable IPv6 paths.
- Excluded the WAN address from reboot comparisons.
- Classified global Samba guest access as a failure under `M-04`.
- Revised `C-01` evidence handling and host key replacement after a reset.

## [1.7.2] - 2026-10-29

### Added

- Added the MIT license, credited Ryan Musante and explained the preference for changes through the web interface.

### Fixed

- Corrected `I-02` cleanup when the web interface saved the temporary probe to flash. Limited the persistence exception to that probe.

## [1.7.1] - 2026-10-18

### Changed

- Confirmed `102_40497` as the latest listed build at the time of release.
- Clarified that the `I-02` reconnection check ran on the router.

### Security

- Limited `C-01` variables to the capture block and set evidence permissions to `0600` before collection.

## [1.7.0] - 2026-10-14

### Added

- Added the README and changelog.
- Added a fallback for `I-04` when process details were unavailable.

### Changed

- Included health checks in `LOW` and hardware or firmware limits in `ACCEPTED`.
- Assigned SSH enablement to `C-02`.
- Clarified how to assess persistence after a reboot or SSD reconnection.
- Accepted automatic DNS blocking with DoT enabled under `L-01`.

### Security

- Flagged SSH port `53282` and unexpectedly missing SSH logs. Prioritized WAN isolation before evidence capture.
- Revised host key recovery and Telnet shutdown.
- Limited the flash warning to direct partition writes.

## [1.6.0] - 2026-10-14

### Changed

- Adopted build `102_40497`, released on 2026-10-12, and updated `H-01` and its SHA-256 reference.
- Required persistence checks after reboot. Documented unset scheduler values and unverified stock log paths.
- Placed SSD backup before TRIM testing and allowed documented exceptions for persistent TRIM failures.

### Security

- Required one fingerprint per stored key.
- Revised recovery guidance to preserve logs, rotate exposed secrets and exclude suspect backups.
- Required prompt Telnet shutdown, rejected anonymous share access and checked management allowlist entries.
- Limited `L-06` to ports `1024`–`65535`, excluding `53282`.
- Explained how Strict DoT rejects unauthenticated resolvers and why losing every TLS upstream interrupts DNS.

## [1.5.0] - 2026-10-08

### Changed

- Compared firmware fields numerically.
- Clarified WAN HTTPS, WPS enable flags, the four-entry allowlist and DNS blocking in Auto mode.
- Revised SSH identity selection, backup handling and listener checks.
- Explained how to interpret empty key lists and limited the RT-AX58U v2 testing claim to collection.

### Fixed

- Required TLS-only transport for Strict DoT and documented rollback on `SERVFAIL`.
- Clarified that SMB negotiation errors cannot establish that access was denied.

## [1.4.0] - 2026-10-08

### Changed

- Included `INFO` checks in the procedure and required retesting after each fix.
- Condensed the severity and persistence guidance.

### Removed

- Removed duplicate checksum text and reduced the reference list from 32 sources to 27.

### Fixed

- Corrected the printed date from 2026-10-09 to 2026-10-08.

## [1.3.0] - 2026-10-08

### Changed

- Aligned menu names with English Asuswrt labels and moved snapshots under `XDG_DATA_HOME`.
- Checked both WAN web ports, accepted an SPKI pin for DoT and graded Samba by anonymous access.
- Classified TRIM that worked only after intervention as `ACCEPTED`.

## [1.2.0] - 2026-10-08

### Added

- Added sources for hard resets and AdGuard servers.

### Changed

- Extended the collector to all single-value checks.
- Clarified exceptions for `M-05` and `L-05`, management devices and TRIM results.

### Security

- Required a successful key login before disabling SSH password access.

## [1.1.0] - 2026-10-08

### Added

- Added prerequisites, results and verdicts.
- Added the `be92u` alias and `.part` files for incomplete snapshots.
- Added DoT hostname checks, the scheduler type and the password policy for build `102_38961`.

### Changed

- Replaced the settings-only reset with a factory reset.
- Required independent SHA-256 verification of firmware and allowed newer builds under `H-01`.

## [1.0.0] - 2026-10-08

### Added

- Introduced 22 checks for stock Asuswrt `3.0.0.6.102_40311`, covering three `CRIT`, three `HIGH`, five `MED`, seven `LOW` and four `INFO` items.
