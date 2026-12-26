# Executive Summary

## Purpose

Evaluate whether physical access to a retired Windows workstation exposed locally stored data, recover authorized selected files without modifying the original filesystem, verify the subsequent logical disk cleanup, and assess the effectiveness of security protections following Windows reinstallation.

## Results

The original Windows volume was fully decrypted. Read-only inspection demonstrated that local files were accessible without relying on the installed Windows sign-in screen. A selected recovery set of 236 files was collected; the operator reported successful SHA-256 verification and transfer into authorized restricted storage. Cloud-only content was not established to have been recovered.

Before reinstallation, the complete user-addressable disk range of 1,000,204,886,016 bytes was compared against zeros successfully. This establishes logical overwrite verification, not proof of a completed firmware-level ATA secure erase or sanitization of inaccessible areas.

Windows 11 Home was subsequently installed. TPM 2.0 was ready and Secure Boot initially reported enabled. However, BitLocker reported used-space encryption at 100% while protection remained off. Attempting to provision the TPM-based protector failed. Following an update and restart, Secure Boot rejected boot signatures; bootability was restored with Secure Boot temporarily disabled. Certificate servicing and recovery-utility observations were inconclusive, and the system uses an older platform with an unsupported Windows 11 processor.

## Risk and disposition

| Finding | Assessment | Disposition |
| --- | --- | --- |
| Original unencrypted local data | High | Original logical data exposure addressed by verified overwrite; preventive retest outstanding |
| BitLocker enforcement | High | Open; TPM protector provisioning failed |
| Secure Boot trust | High | Open; temporary recovery configuration is not a security fix |
| Unsupported Windows 11 platform | High | Open; recommend supported hardware and OS |

Risk ratings are qualitative, based on confidentiality and boot-integrity impact in a sensitive-use scenario. They are not CVSS scores.

**Assessment status:** Complete, with unresolved remediation findings. The device is not validated for sensitive or production use. Recommended disposition is replacement with supported hardware, or restricted lab use until supported firmware, active encryption, reliable Secure Boot and an independent offline-access retest can be verified.

See the [technical assessment](technical-assessment.md) for the observations, evidence references, limitations, and outstanding validation criteria.
