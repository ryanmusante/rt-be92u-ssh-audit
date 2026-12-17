# RT-BE92U Stock Firmware · SSH Security and Health Audit

**[Open the 15-page runbook](rt-be92u-ssh-audit.pdf)** · [Check index](#check-index) · [Record a result](#record-the-result) · [Verify the PDF](#verify-the-pdf) · [Changelog](CHANGELOG.md) · [License](LICENSE)

Stock Asuswrt · v1.9.1 baseline of 5 December 2026 · US Letter · Guide text dated 16 December 2026 · PDF tags and README revised 17 December 2026

The cover precedes printed pages 1–14. Open the [worked verdict](rt-be92u-ssh-audit.pdf#page=2), [incident guidance](rt-be92u-ssh-audit.pdf#page=5) or [firmware check](rt-be92u-ssh-audit.pdf#page=7) directly.

This runbook covers an ASUS RT-BE92U running stock Asuswrt 3.0.0.6.102 under your administration. It grades locally visible settings. It cannot establish internet reachability, confirm a specific vulnerability or rule out compromise.

## Start with the local web interface

1. Use a trusted computer on the management LAN. Confirm the router model, local HTTPS identity, software version and review date. Leave disabled services off.
2. **Run C-01 first.** Compare the authorized keys, SSH settings, login activity and reboot schedule with approved records. Stop on unexplained changes. Follow the incident guidance on printed page 4 before collecting anything else.
3. Check C-02. If C-01 and C-02 pass and verified LAN-only SSH key access already works, optionally collect a baseline as described below. Otherwise stay in the web interface.
4. Complete C-03 and C-04, then HIGH, MED, LOW and INFO in order. Review IPv4 and IPv6 controls separately. Keep each result and its evidence private.
5. Record proposed changes separately. After approved maintenance, repeat affected checks. Compare a fresh snapshot and revisit persistence after the next scheduled restart.
6. Apply the verdict rules on printed page 1 to your own private evidence. A blank setting, failed connection, hidden control or unfamiliar raw value cannot establish a pass.

**Incident boundary.** [GreyNoise’s AyySSHush report](https://www.greynoise.io/blog/stealthy-backdoor-campaign-affecting-asus-routers) describes unauthorized SSH changes that can survive a reboot or firmware update. A single port value or log gap cannot establish compromise. If suspicious, pause, isolate if safe and authorized, and contact the responsible administrator or ASUS from a trusted system. Preserve evidence before recovery. Never import a suspect backup or bypass an identity warning.

### Evidence that changes a decision

| Check | Local evidence and action |
| --- | --- |
| C-01 · Timeline | Compare the router clock with a trusted clock. [ASUS](https://www.asus.com/support/faq/1044954/) warns that entries can show the wrong time before synchronization. A factory reset deletes the system log. Record the time offset and preserve evidence before recovery. |
| C-03 · Remote administration | Review both **Web Access from WAN** and the [ASUS Router app’s Remote Connection](https://www.asus.com/support/faq/1000926/). If either grants remote administration, record FAIL. A missing app screen alone cannot establish PASS. |
| C-04 and M-06 · FTP | Check [WAN access and guest login](https://www.asus.com/us/support/faq/1011280/) separately. An active LAN-only FTP service that admits guests can pass C-04 and fail M-06. Review the configured permissions without attempting a login. |
| H-03 · WPS | [ASUS pairing guidance](https://www.asus.com/us/support/faq/1035087/) mentions WPS when AiMesh discovery fails. Leave it off during this audit. A planned enrollment belongs in a separate maintenance window. Recheck every supported band and node afterward. |
| M-02 · Resolver identity | [Opportunistic mode](https://www.asus.com/support/faq/1051428/) can use a server after authentication fails. That mode fails M-02. A hidden profile with no corroborating evidence is UNKNOWN. |

## Check index

Page links account for the unnumbered cover. The numbers in the table match the printed footer.

| ID | Priority | Check | Pass or record | Printed page |
| --- | --- | --- | --- | ---: |
| C-01 | CRIT | SSH compromise indicators | Expected keys, activity and settings | [4](rt-be92u-ssh-audit.pdf#page=5) |
| C-02 | CRIT | SSH from WAN | Off or restricted to the trusted LAN | [5](rt-be92u-ssh-audit.pdf#page=6) |
| C-03 | CRIT | Web administration from WAN | Remote administration off | [5](rt-be92u-ssh-audit.pdf#page=6) |
| C-04 | CRIT | FTP from WAN | FTP off or WAN access disabled | [5](rt-be92u-ssh-audit.pdf#page=6) |
| H-01 | HIGH | Firmware currency | Approved current stock release | [6](rt-be92u-ssh-audit.pdf#page=7) |
| H-02 | HIGH | Telnet | Disabled, no conflicting evidence | [6](rt-be92u-ssh-audit.pdf#page=7) |
| H-03 | HIGH | Wi-Fi Protected Setup | WPS off on every supported band | [6](rt-be92u-ssh-audit.pdf#page=7) |
| M-01 | MED | SSH password login | Only approved key access | [7](rt-be92u-ssh-audit.pdf#page=8) |
| M-02 | MED | DNS over TLS | Strict, authenticated upstreams | [7](rt-be92u-ssh-audit.pdf#page=8) |
| M-03 | MED | DNS rebind protection | Protection enabled | [8](rt-be92u-ssh-audit.pdf#page=9) |
| M-04 | MED | Samba guest access | No guest access to any share | [8](rt-be92u-ssh-audit.pdf#page=9) |
| M-05 | MED | UPnP | Automatic mapping disabled | [8](rt-be92u-ssh-audit.pdf#page=9) |
| M-06 | MED | FTP anonymous access | Anonymous access disabled | [9](rt-be92u-ssh-audit.pdf#page=10) |
| L-01 | LOW | Automatic browser DoH | Matches client DNS policy | [9](rt-be92u-ssh-audit.pdf#page=10) |
| L-02 | LOW | Local web administration | HTTPS only, trusted identity | [9](rt-be92u-ssh-audit.pdf#page=10) |
| L-03 | LOW | Management allowlist | Approved hosts and services only | [10](rt-be92u-ssh-audit.pdf#page=11) |
| L-04 | LOW | Idle timeouts | Finite limits on active interfaces | [10](rt-be92u-ssh-audit.pdf#page=11) |
| L-05 | LOW | Dynamic DNS | DDNS disabled | [10](rt-be92u-ssh-audit.pdf#page=11) |
| L-06 | LOW | SSH port | Port matches the approved record | [10](rt-be92u-ssh-audit.pdf#page=11) |
| L-07 | LOW | USB SSD discard support | Documented TRIM support | [10](rt-be92u-ssh-audit.pdf#page=11) |
| I-01 | INFO | Schedule and persistence | Record schedule and storage state | [11](rt-be92u-ssh-audit.pdf#page=12) |
| I-02 | INFO | Startup behavior | Record approved startup features | [11](rt-be92u-ssh-audit.pdf#page=12) |
| I-03 | INFO | Thermals, radios and clients | Record trends and counts | [12](rt-be92u-ssh-audit.pdf#page=13) |
| I-04 | INFO | Listening services | Record local bindings by service | [12](rt-be92u-ssh-audit.pdf#page=13) |

## Record the result

Keep your findings in a private audit log. For each ID, retain the time, evidence reference, outcome, owner role and follow-up date. Exclude identifying details, credentials, keys, logs and backups from public reports.

**Worked verdict on printed page 1.** In the example, SSH and FTP are off. This makes M-01, M-06 and L-06 inapplicable. The reviewer has verified 16 other graded checks. The active DNS privacy profile is hidden, so M-02 remains UNKNOWN. The four INFO observations are complete. With no failed check, the verdict is **PENDING** until the reviewer can establish the DNS policy. These are illustrative results only.

| State | When to use it |
| --- | --- |
| PASS | The documented local rule is met. |
| FAIL | The rule is missed or a previous exception expired. |
| UNKNOWN | Evidence is missing, ambiguous or inconsistent. |
| FIXED | An approved correction resolved a recorded failure. Retesting produced fresh passing evidence. |
| ACCEPTED | A known MED or LOW gap has approval, a reason, an owner and a future review date. |
| N/A | Only M-01 and L-06 for disabled SSH, M-04 for disabled Samba, M-06 for disabled FTP or L-07 for no USB SSD. Confirm and record the reason. |
| RECORDED | For I-01 through I-04 only, record an observation or a specific collection limit. |

Use RECORDED for the four INFO rows. Grade the other 20 checks. Record unconfirmed results as UNKNOWN. A newly discovered suspicious change takes priority over scoring. Stop and follow C-01.

Apply the first matching verdict.

1. **FAIL** if any check fails.
2. **PENDING** for any UNKNOWN, blank, invalid state or incomplete record.
3. **PASS WITH EXCEPTIONS** if any row is ACCEPTED.
4. **PASS AFTER FIXES** if any row is FIXED.
5. **PASS** when all remaining requirements are met.

### How to handle incomplete evidence

| Observation | Local assessment | Effect on the verdict |
| --- | --- | --- |
| SSH is confirmed off. | Record PASS for C-02 if the other controls agree. Review retained keys and activity under C-01. Mark M-01 and L-06 N/A with the reason. | Leave SSH disabled. Missing required C-01 evidence still makes the verdict PENDING unless a check fails. |
| DNS works, but the resolver authentication policy is hidden. | Mark M-02 UNKNOWN until independent evidence establishes the policy. | PENDING takes precedence over an approved exception on another row. |
| A temperature sensor has no documented units. | Enter RECORDED for I-03 and note that the temperature could not be interpreted. | A documented INFO limitation satisfies the reporting requirement. |

An unexplained key or login takes priority over the verdict. Stop and follow [C-01](rt-be92u-ssh-audit.pdf#page=5).

## Optional SSH snapshot

Use a Linux host with fish 4, OpenSSH, GNU Coreutils and GNU Diffutils. Inspect an existing `be92u` alias in `~/.ssh/config`. This illustration uses a private IPv4 address and example port. Use your actual LAN address, administrative login, port and local identity file. Verify the router host key through a trusted independent record before use. An unknown or changed key is a stop condition. Confirm that the effective alias uses the intended direct LAN destination and does not forward sessions through another host.

```sshconfig
Host be92u
    HostName 192.168.1.1
    User ADMIN_LOGIN
    Port 22
    IdentityFile ~/.ssh/ROUTER_KEY
    IdentitiesOnly yes
    StrictHostKeyChecking yes
    UpdateHostKeys no
    ClearAllForwardings yes
```

Review the trusted client configuration first, including files named by `Include` and commands in `Match exec` rules. Then inspect the [effective OpenSSH options](https://man.openbsd.org/ssh#G) locally. This prints configuration and exits before SSH login. Keep the output private.

```fish
command ssh -G -nTax -S none -o BatchMode=yes -o UpdateHostKeys=no \
    -o StrictHostKeyChecking=yes -o ClearAllForwardings=yes -o ConnectTimeout=8 \
    -o PreferredAuthentications=publickey -o ProxyCommand=none be92u
```

**Check for command-specific settings.** The preview above requests no remote command. An OpenSSH [`Match command` rule](https://man.openbsd.org/ssh_config#Match) can select a different account, destination or identity for a particular request. If such rules could apply, keep `-G` and repeat the preview with the exact arguments after `be92u`. For the collector, check `nvram get firmver` and repeat for each remaining field in the list below. For the optional listener check, use `netstat -lntu`. Skip SSH if you cannot confirm the effective settings for every command you intend to use.

Check the LAN destination, account, port, host-key policy and every trusted host file. Confirm `identitiesonly yes` and review every `identityfile` and `certificatefile` line. OpenSSH generally uses the first value it finds, but [identity files](https://man.openbsd.org/ssh_config#IdentityFile) and [certificate files](https://man.openbsd.org/ssh_config#CertificateFile) accumulate across matching sections. If no `CertificateFile` is configured, OpenSSH can also load a matching certificate by appending `-cert.pub` to an identity path. Check for that file beside each key even if `ssh -G` shows no certificate. Stop on any unapproved identity, jump host, proxy, control socket or local command.

Review these effective settings before either optional SSH command. Omitted defaults can vary by client release. Resolve any ambiguity locally before connecting.

| Option | Expected behavior |
| --- | --- |
| `stricthostkeychecking` | Require the router’s existing, independently verified host key. |
| [`updatehostkeys`](https://man.openbsd.org/ssh_config#UpdateHostKeys) | Use `no` to prevent automatic changes to the client’s trusted keys during collection. |
| `verifyhostkeydns` and `knownhostscommand` | Require the intended trust source. Stop if a DNS record or external helper could substitute for the verified key. |
| `permitlocalcommand` and `remotecommand` | Leave local commands disabled. Confirm that no remote command has been supplied by configuration. |
| `proxyjump` and `proxycommand` | Neither may route the session through another system. |
| `clearallforwardings`, `forwardagent` and `forwardx11` | Clear all port forwarding and disable both agent and X11 forwarding. |

The [client options](https://man.openbsd.org/ssh_config) restrict authentication to public keys, disable X11 and agent forwarding and prevent reuse of a shared connection. An approved client key and a trusted router host key serve different purposes. Neither can substitute for the other.

Run the following block from a private local directory outside this repository, sync folders and network shares. It requests 28 specific settings, each in a separate SSH session. Those sessions can generate log activity. No router configuration change is requested. Skip this step if your policy disallows repeated connections.

```fish
function collect_be92u
    set -l keys firmver buildno extendno sshd_enable sshd_port sshd_pass \
        telnetd_enable misc_http_x misc_httpport_x misc_httpsport_x \
        http_enable https_lanport enable_acc_restriction shell_timeout \
        http_autologout ddns_enable_x wps_enable wps_enable_x \
        wan_upnp_enable enable_ftp ftp_wanac dnspriv_enable \
        dnspriv_profile dns_priv_override dns_norebind \
        reboot_schedule_enable reboot_schedule_type ipv6_service
    set -l dir (command mktemp -d ./be92u.XXXXXXXX)
    or return 1
    set -l tmp (command mktemp "$dir/read.XXXXXXXX.part")
    or return 1
    for k in $keys
        set -l v (command timeout -k 2s 20s ssh -nTax -S none -o BatchMode=yes -o UpdateHostKeys=no \
            -o StrictHostKeyChecking=yes -o ClearAllForwardings=yes -o ConnectTimeout=8 \
            -o PreferredAuthentications=publickey -o ProxyCommand=none be92u nvram get $k)
        or begin
            echo "Stopped at $k. Incomplete file $tmp" >&2
            return 1
        end
        set -l rule '^[0-9]{1,10}$'
        test "$k" = firmver; and set rule '^3[.]0[.]0[.]6([.]102)?$'
        test "$k" = extendno; and set rule '^[0-9]{1,10}([-_+][A-Za-z0-9_-]{1,48})?$'
        test "$k" = ipv6_service; and set rule '^[A-Za-z0-9_-]{1,24}$'
        if test (count $v) -ne 1; or not string match -qr "$rule" -- "$v"
            set v UNKNOWN
        end
        printf '%s=%s\n' "$k" "$v" >>"$tmp"
        or return 1
    end
    command mv -- "$tmp" "$dir/settings.txt"
    and echo "$dir/settings.txt"
end
collect_be92u
```

The eight-second [OpenSSH connection timeout](https://man.openbsd.org/ssh_config#ConnectTimeout) covers setup, the handshake and key exchange. For each read, [GNU timeout](https://man7.org/linux/man-pages/man1/timeout.1.html) sends a termination signal after 20 seconds and forces termination two seconds later if necessary. A timeout or nonzero SSH status stops collection. Treat the entire snapshot as incomplete. The listener check on printed page 12 uses the same connection and command timeouts, host-key protections and verified alias.

**[low]** These 28 identifiers are a limited set of firmware clues. In particular, the presence and meaning of `dnspriv_profile` on this stock build remain unconfirmed. A missing field is UNKNOWN in the snapshot. Use the installed DNS Privacy Protocol screen and provider settings to grade M-02. Never infer Strict mode from a single numeric value.

A successful run prints a fresh path ending in `settings.txt`. Replace the entire sample path below with the printed path.

```fish
set snapshot ./BEFORE/settings.txt
wc -l -- "$snapshot"
stat --format='%a %n' -- (dirname -- "$snapshot") "$snapshot"
```

Expect 28 lines. With ordinary Linux permissions the directory is owner-only (0700) and the file is owner-only (0600). A failed read stops collection. Discard incomplete `.part` files under your retention policy. Missing values, multiple output lines and unexpected formats become UNKNOWN. The collector expects one value per query. The filter accepts numeric settings, the expected firmware branch and short build and IPv6 identifiers. A different format can be legitimate. Confirm it in the local interface.

Format checks cannot authenticate a value or guarantee redaction. Keep every snapshot private, including incomplete files. Never paste raw output into tickets or public reports. An accepted value alone cannot establish a pass.

Use explicit paths from two successful runs on the same router. Replace both example directories.

```fish
diff -u -- ./BEFORE/settings.txt ./AFTER/settings.txt
echo $status
```

GNU diff returns 0 for equal inputs, 1 for differences and 2 for an error. Two identical UNKNOWN values remain unresolved. Compare the web interface with the approved policy after maintenance. Retain only necessary records on an encrypted local volume.

**Recovery copies.** The snapshot cannot restore the router. For planned maintenance on a trusted unit, keep an encrypted [ASUS settings export](https://www.asus.com/support/faq/1001376/) for the same model. ASUS warns against uploading a copy saved with password removal selected. Back up attached storage separately. After suspected compromise, follow C-01 and rebuild from trusted records.

## Firmware and source confidence

- **[high]** On 16 December 2026 the [global](https://www.asus.com/supportonly/rt-be92u/helpdesk_bios/) and [US](https://www.asus.com/us/supportonly/rt-be92u/helpdesk_bios/) RT-BE92U pages both listed `3.0.0.6.102_40497` dated 12 October 2026 first. Check the current regional listing before maintenance. Match all 64 SHA-256 digits against the exact artifact ASUS identifies. Stop on a mismatch or uncertainty about the archive and extracted file. The digest below is specific to that October listing.
- **[high]** The [15 August 2025 release notes](https://www.asus.com/supportonly/rt-be92u/helpdesk_bios/) for build `38961` specified at least ten characters, including a letter, a digit and a special symbol. Adjacent characters could not be identical. That build also made HTTPS on port 8443 and disabled UPnP the defaults. ASUS recommended a factory reset after installing that build to activate all its security changes. **Do not reset during this review.** A reset can erase evidence. An upgraded router may retain older settings. For H-01, check the installed password policy privately. Record no passwords. Confirm local HTTPS under [L-02](rt-be92u-ssh-audit.pdf#page=10) and UPnP under [M-05](rt-be92u-ssh-audit.pdf#page=9).
- **[medium]** Indexed publisher text from the [ASUS advisory index](https://www.asus.com/security-advisory/) lists router bulletins for the `3.0.0.6_102` series on 24 November (CVE-2026-75776, CVE-2026-93457) and 2 December 2026 (CVE-2026-16688, CVE-2026-124614). Record advisory applicability separately from H-01. A series listing alone cannot establish whether this exact model and build are affected or fixed.
- **[medium]** For planned maintenance, [ASUS security guidance](https://www.asus.com/support/faq/1039292/) recommends separate Wi-Fi and router login passwords longer than ten characters. Mix uppercase and lowercase letters, digits and symbols. Avoid predictable sequences. During this review, check the policy without testing or changing credentials. Compare the [model manual](https://www.asus.com/supportonly/rt-be92u/helpdesk_manual/) and the installed interface. Ask ASUS about unresolved model or build coverage.
- **[low]** Raw NVRAM field names and related firmware projects do not establish stock defaults or running behavior. A release date alone cannot prove that an advisory was addressed.

### Verify the October firmware listing

For `3.0.0.6.102_40497` only, both regional ASUS listings above showed this SHA-256 on 16 December 2026.

```text
DFE0E1B44443A541D80E49C55541CDCD908400ACD44B425AD8224F8E9C6A7093
```

Read the digest again on the official site. Confirm that ASUS identifies the exact file you have. Replace the example path before running the local check.

```fish
sha256sum -- ./EXACT_VENDOR_FILE
```

Compare all 64 characters, ignoring letter case. A match supports file integrity for that release. It cannot establish what is installed on a router or resolve an advisory. Keep this firmware value separate from the runbook digest below.

## Verify the PDF

Use Poppler utilities and GNU Coreutils in this directory. The digest identifies this revision locally. An independent trusted copy is required to establish origin.

```fish
printf '%s  %s\n' 38a14eafb03c24476c7678f7c2f6b126aafc2f5ba7f891e84d2e575f3076f926 rt-be92u-ssh-audit.pdf | sha256sum --check -
stat --format=%s rt-be92u-ssh-audit.pdf
pdfinfo rt-be92u-ssh-audit.pdf | grep -E '^(Title|Pages|Page size|Tagged):'
pdffonts rt-be92u-ssh-audit.pdf
```

Expect a 146,514-byte tagged PDF, 15 Letter pages and embedded Liberation fonts.

```text
38a14eafb03c24476c7678f7c2f6b126aafc2f5ba7f891e84d2e575f3076f926  rt-be92u-ssh-audit.pdf
```

The expected output of the first command is `rt-be92u-ssh-audit.pdf: OK`. The block above gives the reference digest for manual comparison.

The PDF, README and historical changelog are covered by the MIT license. Earlier entries document prior editions. Use the dated PDF for current procedures.
