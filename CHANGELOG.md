# Changelog

This changelog follows [Keep a Changelog 1.1.0](https://keepachangelog.com/en/1.1.0/).
The RT-BE92U runbook retains version 1.9.1.

## Documentation corrections - 2026-12-17

### Fixed

- Marked the recurring title and printed page number as footer text on all 14 numbered pages. The page links and visible content are unchanged.

### Security

- Explained how to [check command-specific OpenSSH settings](README.md#optional-ssh-snapshot) before collection. A preview without a remote command can miss a matching rule.

## Documentation revision of 1.9.1 - 2026-12-16

### Security review

- Replaced the empty state column and handwriting lines with a [worked verdict](rt-be92u-ssh-audit.pdf#page=2) and example evidence. The case explains how one unresolved DNS policy affects the outcome.
- Kept each example state with its own row when extracting text from the PDF.
- Applied the same connection timeout, command timeout and host-key protections to the snapshot collector and the optional listener check.
- Documented inherited SSH settings and the separate evidence needed to grade DNS privacy.
- Added an [offline firmware digest check](README.md#verify-the-october-firmware-listing) for the October release. Kept the firmware and PDF digests separate.
- Updated the WAN, fish, Linux and Merlin links. Expanded accessible link labels while retaining all 24 checks, the original page labels and 15 pages.

### Added

- Linked all 24 [checks](README.md#check-index) to printed pages. Added scoring examples for disabled SSH, LAN-only FTP, missing DNS evidence and unreadable sensors.
- Explained how to handle stalled SSH reads and why a snapshot cannot restore router settings.
- Added the November and December [ASUS series advisories](README.md#firmware-and-source-confidence) alongside the model’s October release.

### Changed

- Clarified log timing, remote administration and WPS checks. Updated the [PDF size and SHA-256](README.md#verify-the-pdf).
- Distinguished build `38961` password rules from current ASUS advice. Its defaults enabled HTTPS on port 8443 and disabled UPnP. Upgrades can retain older settings.

### Fixed

- Corrected M-02 on printed page 7. Opportunistic DNS over TLS (DoT) scores FAIL. An unidentified policy remains UNKNOWN.

### Security

- Restricted the [optional SSH snapshot](README.md#optional-ssh-snapshot) and listener checks to direct public-key sessions without connection sharing or X11 forwarding.
- Added a local check for inherited identities and certificates, including the `-cert.pub` files OpenSSH checks when no certificate is specified.
- Excluded resets from the review. **Use the [current runbook](rt-be92u-ssh-audit.pdf). Do not repeat older procedures that changed settings or collected private data.**

## Documentation revision of 1.9.1 - 2026-12-15

### Changed

- Clarified [verdicts and exclusions](README.md#record-the-result) for 20 graded checks and four INFO rows. Kept all IDs and the 15-page layout.
- Separated model firmware status under H-01 from series advisories. Distinguished stock documentation from implementation examples and flagged uncertain version suffixes.

### Fixed

- Aligned printed pages 2 and 3. C-01 and C-02 precede optional collection, followed by C-03 and C-04.
- Repaired worksheet links, page labels and paragraph wrapping in the tagged PDF. Updated its size and digest.

### Security

- Replaced broad captures with a private, limited snapshot. Stopped collection on SSH errors, excluded partial files and marked malformed numeric readings UNKNOWN.
- Replaced active login, startup and storage tests with local inspection. Kept disabled services off and separated incident response from maintenance.
- Clarified that WAN SSH fails local policy even behind an upstream firewall. Local checks cannot prove WAN isolation.

## 1.9.1 - 2026-12-05

### Changed

- Clarified that I-01 compares the reboot schedule with the owner’s settings. Kept the existing pass rules and remedies.

## 1.9.0 - 2026-12-03

### Added

- Added severity badges and definitions, plus a cover with contents, check counts and snapshot handling rules.

### Changed

- Expanded the tagged runbook from 13 to 15 pages with a PDF/UA-1 identifier. Updated the summary to use printed pages 1–14 after the cover.

## 1.8.0 - 2026-11-21

### Added

- Added WAN FTP under C-04 and anonymous FTP under M-06. Added FTP, WAN address and IPv6 fields to the collector.
- Extended C-01 to persistent logs, web logins, live key fingerprints and unexpected scheduler changes.
- Expanded the references to 39 and identified open questions about October advisories, guest networks and `/jffs` permissions.

### Changed

- Retained `102_40497` as the baseline. Limited external tests to public WAN addresses and applicable IPv6 paths. Exempted the WAN address from reboot comparisons.
- Classified global Samba guest access as an M-04 failure. Revised C-01 evidence handling and host-key replacement after reset.

## 1.7.2 - 2026-10-29

### Added

- Added the MIT license, credited Ryan Musante and explained the preference for web-interface changes.

### Fixed

- Corrected I-02 cleanup when the web interface had saved the temporary probe to flash. Limited the persistence exception to that probe.

## 1.7.1 - 2026-10-18

### Changed

- Confirmed `102_40497` as the newest listed build. Clarified that the I-02 reconnection check ran on the router.

### Security

- Limited C-01 variables to the capture block and set evidence permissions to `0600` before collection.

## 1.7.0 - 2026-10-14

### Added

- Added the README, changelog and an I-04 fallback when process details were unavailable.

### Changed

- Included health in LOW and hardware or firmware limits in ACCEPTED. Assigned SSH enablement to C-02.
- Clarified persistence after reboots and SSD reconnection. Accepted automatic DNS blocking with DoT enabled under L-01.

### Security

- Flagged SSH port `53282` and unexpectedly missing SSH logs. Prioritized WAN isolation before evidence capture.
- Revised host-key recovery and Telnet shutdown. Narrowed the flash warning to direct partition writes.

## 1.6.0 - 2026-10-14

### Changed

- Adopted `102_40497` from 2026-10-12 and updated H-01 and its SHA-256 reference.
- Required persistence checks after reboot. Documented unset scheduler values and unverified stock log paths.
- Placed SSD backup before TRIM testing and allowed documented exceptions for persistent TRIM failures.

### Security

- Required one fingerprint per stored key. Revised recovery to preserve logs, rotate exposed secrets and exclude suspect backups.
- Required prompt Telnet shutdown, rejected anonymous share access and checked management allowlist entries. Limited L-06 to ports 1024–65535 except `53282`.
- Explained how Strict DoT rejects unauthenticated resolvers and why losing every TLS upstream interrupts DNS.

## 1.5.0 - 2026-10-08

### Changed

- Compared firmware fields numerically. Clarified WAN HTTPS, WPS enable flags, the four-entry allowlist and DNS blocking in Auto mode.
- Revised SSH identity selection, backup handling and listener checks. Clarified empty key lists and limited the RT-AX58U v2 testing claim to collection.

### Fixed

- Required TLS-only transport for Strict DoT and documented rollback on SERVFAIL. Clarified that SMB negotiation errors cannot prove access was denied.

## 1.4.0 - 2026-10-08

### Changed

- Included INFO checks in the procedure and required retesting after each fix. Condensed the severity and persistence guidance.

### Removed

- Removed duplicate checksum text and reduced the references from 32 to 27.

### Fixed

- Corrected the printed date from 2026-10-09 to 2026-10-08.

## 1.3.0 - 2026-10-08

### Changed

- Aligned menus with English Asuswrt labels and moved snapshots under `XDG_DATA_HOME`.
- Checked both WAN web ports, accepted an SPKI pin for DoT and graded Samba by anonymous access.
- Classified TRIM that worked only after intervention as ACCEPTED.

## 1.2.0 - 2026-10-08

### Added

- Added sources for hard resets and AdGuard servers.

### Changed

- Expanded the collector to all single-value checks. Clarified M-05 and L-05 exceptions, management devices and TRIM results.

### Security

- Required a successful key login before disabling SSH password access.

## 1.1.0 - 2026-10-08

### Added

- Added prerequisites, results, verdicts, the `be92u` alias and `.part` files for incomplete snapshots.
- Added DoT hostname checks, scheduler type and the `102_38961` password policy.

### Changed

- Replaced a settings-only reset with a factory reset and required independent firmware verification by SHA-256. Allowed newer builds under H-01.

## 1.0.0 - 2026-10-08

### Added

- Introduced 22 checks for stock Asuswrt `3.0.0.6.102_40311`, covering three CRIT, three HIGH, five MED, seven LOW and four INFO items.
