
# Physical Endpoint Security Assessment

### Digital Forensics | Data Recovery | Media Sanitization

**Author:** Jeremy Gonzalez  
**Assessment Date:** December 2026  
**Assessment Type:** Authorized Physical Endpoint Security Assessment  
**Status:** System Restoration in Progress

---

## Project Overview

This project documents an authorized security assessment of a 
Windows-based endpoint with inaccessible user accounts.

The assessment evaluated the effectiveness of physical endpoint 
security controls, the exposure of locally stored information, 
and the ability to recover and securely sanitize storage media.

The project also demonstrates practical Linux administration, 
digital forensic techniques, cryptographic integrity verification, 
and hardware-level troubleshooting.

## Assessment Objectives

- Evaluate physical endpoint security controls.
- Assess offline exposure of locally stored data.
- Identify filesystem and storage configurations.
- Recover authorized, locally available information.
- Verify recovered data using SHA-256 hashing.
- Perform and verify media sanitization.
- Restore the endpoint to an operational state.
- Develop security findings and remediation recommendations.

## Technical Environment

| Component | Configuration |
|---|---|
| Target Endpoint | HP Windows Desktop |
| Original Operating System | Microsoft Windows |
| Assessment Environment | Ubuntu Live USB |
| Boot Architecture | UEFI |
| Storage Media | Western Digital 1 TB SATA HDD |
| Filesystem | NTFS |
| Cloud Storage | Microsoft OneDrive |
| Integrity Verification | SHA-256 |
| Sanitization Method | ATA Enhanced Secure Erase Attempt |
| Restoration OS | Windows 11 |

## Tools and Technologies

| Tool | Purpose |
|---|---|
| Rufus | Bootable USB creation |
| Ubuntu | Offline assessment environment |
| lsblk | Block device enumeration |
| blkid | Filesystem identification |
| ntfs3 | NTFS filesystem access |
| find | File enumeration |
| du | Storage utilization analysis |
| stat | File allocation analysis |
| sha256sum | Cryptographic integrity verification |
| hdparm | ATA security and storage management |
| dmesg | Kernel-level troubleshooting |
| fdisk | Partition verification |
| wipefs | Filesystem signature inspection |
| hexdump | Raw hexadecimal inspection |
| cmp | Full-disk zero comparison |

## Assessment Methodology

1. Scope and Authorization
2. Physical Endpoint Security Evaluation
3. Assessment Environment Preparation
4. Hardware and Filesystem Enumeration
5. Offline Data Exposure Analysis
6. Authorized Data Recovery
7. Cryptographic Integrity Verification
8. Media Sanitization
9. Post-Sanitization Verification
10. System Restoration
11. Findings and Remediation

## Key Findings

### F-001: Offline Data Exposure

Locally stored Windows data was readable from an external 
operating system without authenticating to Windows.

This demonstrated that operating system authentication alone 
was insufficient to protect the underlying storage media 
against physical access.

### F-002: External Boot Exposure

The endpoint permitted booting from external USB media, 
allowing an alternative operating system to access the 
internal storage device.

### F-003: Cloud Storage Recovery Limitations

OneDrive filesystem analysis identified a significant 
difference between apparent file sizes and locally allocated 
storage.

Cloud-only placeholders could not be recovered through 
offline filesystem access alone.

## Assessment Results

| Metric | Result |
|---|---|
| OneDrive Apparent Data Size | Approximately 8.8 GB |
| Locally Recovered OneDrive Files | 236 |
| Recovered Data Size | Approximately 139 MiB |
| SHA-256 Integrity Verification | 236/236 Passed |
| Storage Capacity Verified | 1,000,204,886,016 bytes |
| User-Addressable Zero Verification | 100% |
| Remaining Filesystem Signatures | None Detected |
| ATA Password Status | Disabled |
| System Restoration | In Progress |

## Sanitization Verification

An ATA Enhanced Secure Erase operation was attempted.

The operation produced an ambiguous command response and 
subsequent storage access errors, requiring additional 
hardware-level troubleshooting.

Following restoration of normal disk access, independent 
verification confirmed:

- Full reported storage capacity was accessible.
- No partition table was detected.
- No filesystem signatures were detected.
- All user-addressable bytes matched a zero-byte reference.
- The full-disk comparison returned exit code 0.
- ATA security was disabled and the drive was unlocked.

Verification was limited to user-addressable storage. 
Inaccessible or remapped sectors were not independently 
verified.

## Security Recommendations

- Implement BitLocker full-volume encryption.
- Use TPM-backed encryption where supported.
- Restrict unauthorized external boot capabilities.
- Protect UEFI configuration with administrative controls.
- Enable Secure Boot where supported.
- Establish centralized recovery key management.
- Maintain approved media sanitization procedures.
- Validate sanitization results before media reuse or disposal.

## Framework Alignment

This assessment is relevant to the following security frameworks:

- NIST SP 800-88 — Media Sanitization
- NIST SP 800-171 Rev. 2 — Media Protection
- NIST SP 800-171 Rev. 2 — Physical Protection
- NIST SP 800-171 Rev. 2 — System and Communications Protection
- MITRE ATT&CK — T1005: Data from Local System

Framework references represent relevant security concepts 
and do not constitute a formal compliance determination.

## Skills Demonstrated

- Physical endpoint security assessment
- Linux command-line administration
- NTFS filesystem analysis
- Digital forensic techniques
- Cloud storage artifact analysis
- Cryptographic integrity verification
- ATA storage security
- Hardware-level troubleshooting
- Media sanitization verification
- Technical security reporting
- Risk assessment and remediation

## Authorization and Disclosure

All assessment activities were performed with authorization.

This repository is intended for professional portfolio and 
educational purposes. Sensitive organizational information, 
user identities, credentials, hardware identifiers, and 
recovered files are excluded from publication.
