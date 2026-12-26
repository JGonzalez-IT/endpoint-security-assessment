# Screenshot Evidence Register

These are cropped excerpts from original photographs taken during a physical endpoint security assessment of a retired Windows workstation. Cropping and opaque redactions remove identifying information, recovered document names, and unrelated screen content. No terminal output has been reconstructed. Image metadata has been stripped.

This public-facing register excludes original photographs and recovered files. Review the excerpts again for disclosure approval before publishing them outside the private repository.

| ID | Evidence | Observation |
| --- | --- | --- |
| E01 | [Storage enumeration](E01-storage-enumeration.png) | Internal SATA disk identified; serial number redacted. |
| E02 | [Filesystem enumeration](E02-filesystem-enumeration.png) | Windows and recovery partitions identified. |
| E03 | [Read-only mount](E03-read-only-mount.png) | Original Windows volume observed mounted read-only in Ubuntu. |
| E04 | [Pre-remediation BitLocker status](E04-offline-access.png) | Windows volume reported fully decrypted, 0% encrypted, and protection off. |
| E05 | [OneDrive storage analysis](E05-onedrive-analysis.png) | Apparent size of 8.8 GB versus allocated size of 136 MB; user paths redacted. This difference does not establish that cloud-only content was recovered. |
| E06 | [Selected file recovery](E06-file-recovery.png) | Recovery directory reported approximately 139 MB and 236 files. |
| E07 | SHA-256 verification — withheld | Operator reported successful verification; original output contains sensitive filenames. No screenshot published. |
| E08 | [ATA security capabilities](E08-ata-capabilities.png) | Drive reported support for enhanced erase and an initial frozen state. |
| E09 | ATA erase attempt — withheld | An erase attempt was made; successful firmware-level completion was not established. |
| E10 | [Kernel log analysis](E10-kernel-log-analysis.png) | Kernel reported ATA security lock and read/I/O errors during the erase troubleshooting phase. |
| E11 | [Partition verification](E11-partition-verification.png) | Disk capacity and geometry enumerated; no partition entries visible in this excerpt. |
| E12 | [Filesystem signature verification](E14-full-disk-verification.png) | The excerpt also shows the signature check returning no visible output. |
| E13 | [Initial byte verification](E14-full-disk-verification.png) | The excerpt shows zero-valued bytes in the first 4,096 bytes. |
| E14 | [Full logical disk verification](E14-full-disk-verification.png) | Comparison of 1,000,204,886,016 user-addressable bytes against zero exited with status 0. |
| E15 | [Final ATA status](E15-ata-final-status.png) | ATA security reported not enabled and not locked; frozen status is visible. |
| E16 | [Windows 11 setup](E16-windows-setup.png) | Initial Windows configuration reached; later desktop access observed. |
| E17 | [Post-install BitLocker status](E17-post-install-bitlocker.png) | Secure Boot initially True; 100% used-space encryption, XTS-AES 128, but Protection Off. |
| E18 | Post-remediation offline-access retest — not completed | Preventive controls not validated; no successful retest claimed. |
| E19 | [Secure Boot configuration](E19-secure-boot.png) | Firmware settings displayed Secure Boot Enable and Legacy Support Disable. |
| E20 | [TPM configuration](E20-tpm-status.png) | Firmware settings displayed TPM available and enabled. |

| E21 | [TPM validation](E21-tpm-validation.png) | Windows TPM Management reports ready, specification 2.0. |
| E22 | [TPM protector error](E22-tpm-protector-error.png) | TPM protector provisioning failed with 0x80310002. |
| E23 | [Firmware baseline](E23-firmware-baseline.png) | AMI A0.11 firmware, UEFI, Secure Boot initially On, PCR7 Binding Not Possible. |
| E24 | [Secure Boot violation](E24-secure-boot-violation.png) | Firmware rejected a boot signature after update/restart. |
| E25 | [Storage diagnostics](E25-storage-diagnostics.png) | SMART and Short DST passed. |
| E26 | [Secure Boot event list](E26-secure-boot-events.png) | Event list includes errors 1796, 1801, 1803 and warning 1800. |
| E27 | [Certificate update errors](E27-certificate-update-errors.png) | Required signed KEK not found; attempted 2023 db updates failed. Device-signature details redacted. |
| E28 | [Certificate name-presence check](E28-certificate-presence-check.png) | Windows UEFI CA 2023 string check False; Microsoft Windows Production PCA 2011 string check True. Limited name search only. |
| E29 | [Secure Boot Recovery utility](E29-secure-boot-recovery-utility.png) | Recovery utility reported a Microsoft UEFI 2023 certificate already present and no changes required; this did not establish complete boot-trust remediation. |

## Evidence limitations

- The logical zero comparison does not independently prove a successful ATA firmware erase or sanitization of inaccessible, remapped, or reserved sectors.
- Firmware settings screenshots show the displayed configuration, not proof of post-install attestation.
- Recovery and hash verification are reported separately; the public evidence does not contain file content, filenames, or individual hashes.
- Post-install BitLocker protection remained off and Secure Boot was temporarily disabled to restore bootability. Preventive hardening and E18 retest remain open.
- Keep source photographs and any recovered documents in approved restricted storage. Do not commit them to this repository.
