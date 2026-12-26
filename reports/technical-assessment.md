# Technical Assessment and Remediation Report

## 1. Scope and methodology

The assessment used authorized physical access to a retired Windows workstation. The original Windows volume was mounted read-only for inspection and authorized selected-file recovery. Original documents and identifying information are excluded from the repository. Subsequent destructive storage work occurred after the recovery and integrity checks, before Windows reinstallation. Post-install testing focused on storage encryption, TPM, UEFI Secure Boot, and boot reliability.

Evidence IDs link to the [screenshot register](../evidence/screenshots/README.md). Observations reported by the operator but not corroborated by a published image are identified as such.

## 2. Original endpoint: physical access and data exposure

| Check | Observation | Evidence |
| --- | --- | --- |
| Storage and partitions | Internal SATA disk and Windows/recovery partitions identified | E01–E02 |
| Filesystem access | Original Windows volume mounted read-only in Ubuntu | E03 |
| Encryption status | Fully decrypted, 0% encrypted, protection off | E04 |
| Local/cloud storage distinction | OneDrive apparent size approximately 8.8 GB; allocated size approximately 136 MB | E05 |
| Recovery | 236 selected files, approximately 139 MB | E06 |
| Integrity | SHA-256 verification reported successful (exit status 0) by operator | E07 |

**Finding F-01 — Unprotected local data (High).** A Windows sign-in screen alone did not protect data at rest. The original volume was decrypted, enabling authorized offline access to its locally available content. The OneDrive size discrepancy does not demonstrate that cloud-only files were recovered. Selected recovery files were reportedly accessible after transfer to restricted authorized storage. Individual file hashes, filenames and original material are withheld.

The appropriate control is effective data-at-rest encryption with protected key material plus secure physical handling and lifecycle management. The old logical data exposure was addressed by overwrite; the replacement configuration has not yet passed an independent offline-access retest.

## 3. Media sanitization and verification

ATA capabilities indicated support for enhanced security erase and a frozen security state (E08). A firmware erase was attempted, but successful completion was not established (E09). Kernel messages included ATA security lock and I/O/read errors (E10). The erase attempt is therefore not claimed as successful.

After restoring normal access to the disk, the following logical checks were observed before Windows installation:

| Verification | Result | Evidence |
| --- | --- | --- |
| Disk capacity | 1,000,204,886,016 bytes, approximately 931.51 GiB | E11 |
| Partition enumeration | No partition entries visible | E11 |
| Filesystem signature check | No signatures reported | E12 |
| Initial byte check | First 4,096 bytes all zero | E13 |
| Full logical comparison | Entire stated user-addressable range compared against zero; exit status 0 | E14 |
| ATA security status | Not enabled, not locked; frozen | E15 |

**Outcome:** The logical zero verification succeeded at that point in time. It does not prove a successful ATA firmware erase, removal of data from remapped/reserved/inaccessible areas, or compliance with a formal media sanitization or purge standard. Subsequent installation intentionally wrote new data to the drive.

## 4. OS installation and hardware trust baseline

Windows 11 Home installation reached initial setup (E16), then the operating system desktop. The post-install configuration was assessed using administrative PowerShell, Windows System Information, TPM Management and firmware settings.

| Component | Observed baseline |
| --- | --- |
| Processor | Intel Core i7-6700 |
| Firmware | AMI A0.11, dated September 24, 2015 |
| Motherboard | HP board 2B47 |
| Boot mode | UEFI |
| TPM | Intel TPM 2.0, manufacturer version 11.0.0.1173; ready |
| Secure Boot | Initially enabled; PowerShell returned True |
| PCR7 | Binding Not Possible |

Evidence: E17, E19–E21, E23. The Windows 11 supported-processor list does not include the i7-6700; the OS installation alone is not evidence of supported platform status.

## 5. BitLocker validation

Administrative status output (E17) reported:

| Field | Observed value |
| --- | --- |
| Volume | C:, approximately 930.34 GB |
| Encryption conversion | Used Space Only Encrypted |
| Percentage encrypted | 100.0% |
| Encryption method | XTS-AES 128 |
| Protection status | Protection Off |
| Lock status | Unlocked |
| Listed key protector | Numerical Password |

The operator reported seeing a recovery key in the personal Microsoft account. No recovery key value or ID is recorded; the matching protector ID was not independently verified.

A TPM protector provisioning attempt failed with error **0x80310002**, indicating a BIOS/TPM communication problem (E22). TPM Management separately reported that TPM 2.0 was ready (E21). This establishes that Windows recognized a TPM, but does not establish working TPM-backed encryption protection or the exact cause of the provisioning failure.

**Finding F-02 — BitLocker protection not enforced (High, Open).** A 100% used-space encryption counter is not equivalent to Protection On. Do not consider offline confidentiality restored on the reinstalled system. PCR7 binding was also unavailable (E23); that observation is relevant to the platform trust assessment but does not independently prove the cause of the TPM error.

## 6. Secure Boot failure and boot recovery

After an update and restart, the workstation displayed a Secure Boot Violation / invalid signature warning (E24). The firmware boot menu at one stage displayed only network boot entries. HP diagnostic SMART and short drive self-test returned Passed (E25); these limited tests do not eliminate all possible storage faults.

The operator inspected firmware boot configuration, restored boot device visibility during troubleshooting, and temporarily disabled Secure Boot while keeping the system in UEFI mode. Windows recovery media booted; Startup Repair was attempted, but no successful repair outcome was established. With Secure Boot restored, the signature error recurred; a Boot Device Not Found (3F0) message was also observed. Internal Windows subsequently booted with Secure Boot disabled.

Bootability was restored, but this was a recovery workaround, **not closure of the security finding**. The precise failed boot component and causal relationship to the update were not established.

## 7. Certificate servicing investigation

Windows reported UEFICA2023Status = InProgress and UEFICA2023Error = 2147942750 (0x8007015E) during troubleshooting. The status code corresponds to a reboot-required condition; it is not proof of certificate installation. System event inspection showed:

| Event | Observed significance |
| --- | --- |
| 1800 | Servicing required a reboot |
| 1801 | Secure Boot update not completed |
| 1803 | A required platform-key-signed Key Exchange Key could not be found for the device |
| 1796 | Updates to 3P UEFI CA 2023, Option ROM CA 2023 and Windows UEFI CA 2023 in the signature database failed; environment option not found |

E26 provides the event list and E27 provides the relevant detailed messages. These errors support a firmware/certificate servicing compatibility concern, but do not establish an exact hardware defect.

UEFI signature database reads succeeded (db: 4,591 bytes; KEK: 3,009 bytes). A text search of db returned False for Windows UEFI CA 2023 and True for Microsoft Windows Production PCA 2011 (E28). This is a limited name-presence check, not a complete cryptographic certificate-chain or revocation validation.

Microsoft Secure Boot Recovery Version 1.0 ran from prepared recovery media, reported that the database already contained a Microsoft UEFI 2023 certificate, and indicated no changes were required (E29). Following this, the operator reported that the Windows-specific name check still returned False. These observations concern potentially different certificate identities or checks. The recovery output alone does not prove that the required Windows certificate, KEK, boot manager, or full servicing sequence is correct.

The HP A0.20 firmware package was identified as a possible vendor lead for the board family, but its suitability for the exact configuration and ability to resolve the issue were not established; no firmware flash was performed as part of that investigation.

**Finding F-03 — Boot trust and certificate servicing unresolved (High, Open).** Secure Boot is temporarily disabled to permit booting. Investigate using supported vendor guidance; do not manually clear or replace platform keys based on these observations alone.

**Finding F-04 — Unsupported Windows 11 processor (High for sensitive reuse, Open).** The installed OS is running on a platform outside the listed processor requirements. Prefer supported hardware rather than relying on firmware workarounds.

## 8. Final disposition and validation criteria

| Control | Current result | Closure criteria |
| --- | --- | --- |
| Original logical data removal | Verified before reinstallation | Preserve verification evidence; apply organization-approved disposal process where required |
| Windows installation | Completed | Use a supported OS/hardware configuration for sensitive use |
| TPM detection | TPM 2.0 ready | Confirm successful supported protector provisioning |
| BitLocker | Protection Off at last verified check | Confirm Protection On, expected protector, and securely escrowed matching recovery key |
| Secure Boot | Temporarily disabled | Confirm enabled and stable internal boot; validate boot certificate servicing using vendor-supported methods |
| Offline-access retest | Not completed (E18) | Verify that a powered-off protected volume resists unauthorized offline reading |
| Other endpoint controls | Not evaluated for closure | Validate patch state, endpoint protection, firewall and relevant baseline before reuse |

Maintain the device as a restricted lab system without sensitive data or replace it with supported hardware. Do not claim production approval or complete endpoint hardening. The assessment is complete; the preventive controls and independent retest remain open.

## 9. Technical references

- [Microsoft — BitLocker overview](https://learn.microsoft.com/en-us/windows/security/operating-system-security/data-protection/bitlocker/)
- [Microsoft — Secure Boot DB and DBX variable update events](https://support.microsoft.com/en-us/servicing/os/windows/2022/06/secure-boot-db-and-dbx-variable-update-events)
- [Microsoft — Secure Boot troubleshooting guide](https://support.microsoft.com/en-us/servicing/os/secure-boot/2026/03/secure-boot-troubleshooting-guide)
- [Microsoft — Secure Boot registry settings for managed devices](https://support.microsoft.com/en-us/servicing/os/secure-boot/2025/09/registry-key-updates-for-secure-boot-windows-devices-with-it-managed-updates)
- [Microsoft — Windows system error codes](https://learn.microsoft.com/en-us/windows/win32/debug/system-error-codes--0-499-)
- [Microsoft — Windows 11 supported Intel processors](https://learn.microsoft.com/en-us/windows-hardware/design/minimum/supported/windows-11-supported-intel-processors)
- [HP — SoftPaq SP85633 release information (firmware research lead, not installed)](https://ftp.hp.com/pub/softpaq/sp85501-86000/sp85633.html)
