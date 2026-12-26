
# Detailed Technical Assessment

**Assessor:** Jeremy Gonzalez  
**Date:** December 2026  
**Assessment Type:** Authorized Physical Endpoint Security Assessment

---

## 1. Introduction

This document provides a detailed technical account of an 
authorized security assessment conducted on a legacy Windows 
desktop computer.

The assessment focused on physical endpoint security, offline 
filesystem exposure, authorized data recovery, cryptographic 
integrity verification, and storage media sanitization.

All identifying information has been anonymized.

## 2. Assessment Environment

### Target Hardware

| Component | Specification |
|---|---|
| Manufacturer | HP |
| Form Factor | Desktop |
| Storage Manufacturer | Western Digital |
| Storage Type | Mechanical HDD |
| Storage Interface | SATA |
| Storage Capacity | 1 TB |
| Rotational Speed | 7200 RPM |
| Logical Sector Size | 512 bytes |
| Physical Sector Size | 4096 bytes |
| Boot Architecture | UEFI |

### Assessment Environment

| Component | Specification |
|---|---|
| Operating System | Ubuntu Live |
| Boot Media | USB |
| USB Creation Tool | Rufus |
| USB Creation Mode | ISO Image Mode |
| Primary Interface | Linux Terminal |
| Initial Filesystem Access | Read-Only |

## 3. Physical Security Evaluation

### Objective

Determine whether physical access to the endpoint permitted 
access to locally stored information independently of the 
installed operating system's authentication mechanisms.

### Observations

The endpoint permitted booting from external USB media.

The Windows authentication mechanism remained intact; however, 
the underlying storage was readable from an alternative 
operating system.

No Windows account passwords were recovered or cracked during 
the assessment.

### Security Implication

Operating system authentication alone did not prevent offline 
access to locally stored information.

This demonstrated the importance of full-volume encryption 
and firmware-level security controls.

## 4. Hardware Enumeration

### Objective

Identify the internal storage device, partition layout, 
filesystem types, and connected removable media.

### Commands

```bash
lsblk -o NAME,SIZE,TYPE,FSTYPE,LABEL
```

```bash
lsblk -d -o NAME,SIZE,MODEL,SERIAL,ROTA,TRAN
```

```bash
sudo blkid /dev/sda3
```

### Results

The internal storage device was identified as a 1 TB SATA 
mechanical hard drive.

The assessment environment identified the following original 
partition layout:

| Partition | Approximate Size | Purpose |
|---|---|---|
| /dev/sda1 | 360 MiB | EFI System Partition |
| /dev/sda2 | 128 MiB | Microsoft Reserved Partition |
| /dev/sda3 | 912.2 GiB | Windows NTFS Partition |
| /dev/sda4 | 832 MiB | Recovery Partition |
| /dev/sda5 | 18.1 GiB | Recovery Partition |

The internal disk and external assessment media were 
distinguished before performing storage operations.

Unique hardware identifiers have been excluded.

## 5. Offline Filesystem Analysis

### Objective

Evaluate the accessibility and structure of the Windows 
filesystem while minimizing modifications to the source media.

### Methodology

The Windows NTFS partition was initially accessed in read-only 
mode.

The read-only mount configuration was independently verified 
using the Linux mount inspection utility.

### Validation Command

```bash
findmnt -S /dev/sda3
```

### Results

The filesystem was readable without authenticating to the 
installed Windows operating system.

Multiple Windows user profiles were identified.

For reporting purposes, these profiles are designated:

- User A
- User B

The assessment examined profile directories, storage utilization, 
and locally available file categories.

No actual usernames or sensitive filenames are included in 
this report.

## 6. Storage Utilization Analysis

### Objective

Determine which directories contained locally stored 
information and identify potential recovery targets.

### Analysis Utilities

```bash
du -sh
```

```bash
du -sh --apparent-size
```

```bash
find . -type f | wc -l
```

### Observations

User profile analysis identified locally stored documents, 
desktop files, application data, and cloud synchronization 
artifacts.

Application data accounted for a significant portion of one 
user profile's storage utilization.

Cloud synchronization directories required additional 
investigation because their reported logical sizes did not 
necessarily represent physically available file contents.

## 7. OneDrive Filesystem Artifact Analysis

### Objective

Differentiate locally available OneDrive files from cloud-only 
placeholder files.

### Initial Challenge

The initial NTFS filesystem driver interpreted certain OneDrive 
reparse points as unsupported symbolic link targets.

This prevented normal traversal of the OneDrive directory.

Windows filesystem inspection also identified cloud-related 
reparse point tags.

### Technical Investigation

An alternative Linux NTFS driver was used to inspect the 
directory structure while maintaining read-only source access.

The alternative driver permitted enumeration of the OneDrive 
directory and its associated filesystem artifacts.

### Observed Reparse Point Tags

- 0x9000601A
- 0x9000701A

These artifacts were associated with cloud synchronization 
behavior.

### Logical vs. Allocated Storage

| Measurement | Result |
|---|---|
| Apparent OneDrive Size | Approximately 8.8 GiB |
| Allocated OneDrive Storage | Approximately 136 MiB |

The difference demonstrated that apparent file size was not 
a reliable indicator of locally recoverable content.

### Security and Recovery Implications

Cloud-only placeholders did not contain all corresponding 
file content on the local storage device.

Offline filesystem access alone was insufficient to recover 
the complete cloud-hosted dataset.

## 8. Authorized Data Recovery

### Objective

Recover locally allocated files while preserving directory 
structure and avoiding modification of the original source.

### Methodology

Files were evaluated using filesystem allocation information.

Locally allocated files were copied to authorized removable 
storage while retaining their relative directory paths.

The original Windows filesystem remained read-only during 
the recovery process.

### Results

| Recovery Metric | Result |
|---|---|
| Locally Allocated Source Files | 236 |
| Recovered Files | 236 |
| Recovered Storage Utilization | Approximately 139 MiB |
| Directory Structure | Preserved |
| Source Access | Read-Only |

The recovered information was subsequently transferred to 
secure, access-controlled storage.

No recovered information is included in this repository.

### Limitations

Allocated storage alone does not guarantee that every file 
contains complete or valid application-level content.

The recovery was limited to locally readable files and did 
not include cloud-only content.

## 9. Cryptographic Integrity Verification

### Objective

Verify that recovered file contents matched their readable 
source files.

### Hashing Algorithm

SHA-256

SHA-256 produces a 256-bit cryptographic digest that can be 
used to detect differences between file contents.

### Verification Methodology

A SHA-256 hash manifest was generated from the recovered 
files.

The manifest was then checked against the corresponding 
original source files.

### Verification Utilities

```bash
sha256sum
```

```bash
sha256sum -c recovered-hashes.txt
```

The verification process returned an exit status of zero.

### Results

| Verification Metric | Result |
|---|---|
| Files Verified | 236 |
| Matching Hashes | 236 |
| Hash Mismatches | 0 |
| Verification Success Rate | 100% |
| Exit Status | 0 |

This confirmed that the recovered copies matched the readable 
source files at the byte level.

The verification did not independently establish application-
level validity or completeness of cloud-hosted content.

The original hash manifest is excluded from publication.

## 10. Media Sanitization Preparation

### Objective

Prepare the internal hard drive for authorized sanitization 
following data recovery.

### Preparation Activities

- Confirmed the intended storage device.
- Unmounted the Windows filesystem.
- Inspected ATA security capabilities.
- Identified supported erase mechanisms.
- Disabled automatic system sleep.
- Confirmed the drive's reported storage capacity.

### ATA Inspection Command

```bash
sudo hdparm -I /dev/sda
```

### Initial ATA Security Observations

| Attribute | Initial Status |
|---|---|
| ATA Security Supported | Yes |
| ATA Security Enabled | No |
| ATA Security Locked | No |
| ATA Security Frozen | Initially Yes |
| Enhanced Secure Erase Supported | Yes |
| Estimated Erase Duration | 120 Minutes |

## 11. ATA Enhanced Secure Erase Attempt

### Objective

Attempt firmware-level sanitization of the internal 
mechanical hard drive.

### Methodology

The drive's ATA security capabilities were evaluated and 
the supported enhanced erase mechanism was invoked.

A temporary ATA password was used during the authorized 
sanitization procedure.

The temporary password and destructive command sequence 
are excluded from this portfolio report.

### Unexpected Behavior

The erase operation produced an ambiguous SCSI sense-data 
response.

Subsequent inspection identified storage access errors 
and inconsistent ATA security states.

These observations prevented immediate confirmation that 
the firmware erase operation had completed successfully.

## 12. Hardware-Level Troubleshooting

### Objective

Determine the cause of the storage accessibility issues 
and restore normal communication with the hard drive.

### Diagnostic Command

```bash
sudo dmesg -T | grep -Ei \
'ata[0-9]|sda|timeout|reset|failed|sense' | tail -60
```

### Observed Conditions

- SATA link revalidation failures.
- ATA security lock conditions.
- Temporary zero-byte reported capacity.
- Input/output errors.
- Failed cache synchronization.
- Access-denied storage responses.
- SATA link renegotiation.

### Representative Diagnostic Messages

```text
Security locked, setting capacity to zero
revalidation failed
I/O error, dev sda
Synchronize Cache failed
Access denied - no access rights
```

### Resolution

Additional ATA security inspection and device reinitialization 
were performed.

The hard drive subsequently reported its original storage 
capacity and became accessible for independent verification.

The ambiguous firmware erase result was retained as an 
assessment limitation rather than treated as a confirmed 
successful operation.

## 13. Post-Sanitization Verification

### Objective

Independently verify the condition of the user-addressable 
storage rather than relying exclusively on the firmware 
erase response.

### Test 1: Storage Capacity

```bash
sudo fdisk -l /dev/sda
```

Result:

```text
Disk capacity: 1,000,204,886,016 bytes
Logical sectors: 1,953,525,168
Logical sector size: 512 bytes
```

The drive reported its original storage capacity.

No partition table was detected.

### Test 2: Filesystem Signature Inspection

```bash
sudo wipefs -n /dev/sda
```

Result:

```text
No output
```

No recognized filesystem or partition signatures were 
detected by the utility.

### Test 3: Raw Storage Inspection

```bash
sudo hexdump -C -n 4096 /dev/sda
```

Result:

```text
00000000  00 00 00 00 00 00 00 00
*
00001000
```

The first 4096 bytes contained zero values.

This was an initial sample verification and did not 
independently establish the condition of the entire disk.

### Test 4: Full User-Addressable Storage Comparison

```bash
sudo cmp -n 1000204886016 /dev/sda /dev/zero
```

```bash
echo $?
```

Result:

```text
0
```

The comparison verified that all 1,000,204,886,016 
user-addressable bytes matched a zero-byte reference.

### Test 5: Final ATA Security Verification

```bash
sudo hdparm -I /dev/sda | grep -A 12 'Security:'
```

### Final Observations

| Verification | Result |
|---|---|
| Original Storage Capacity | Restored |
| Partition Table | None Detected |
| Filesystem Signatures | None Detected |
| Initial Byte Inspection | Passed |
| Full User-Addressable Comparison | Passed |
| ATA Password Protection | Disabled |
| ATA Lock Status | Unlocked |

### Verification Limitations

The full-disk comparison verified user-addressable storage.

Inaccessible sectors, remapped sectors, and firmware-reserved 
storage were not independently verified.

The successful comparison does not independently establish 
that the firmware enhanced erase command completed as 
specified.

No formal Purge-level sanitization determination is claimed.

## 14. System Restoration

### Objective

Return the endpoint to an operational state following 
storage sanitization.

### Planned Validation

- Complete Windows 11 installation.
- Confirm successful operating system boot.
- Inspect the newly created partition layout.
- Evaluate storage health.
- Verify TPM availability.
- Verify Secure Boot status.
- Evaluate BitLocker availability.

### Current Status

Windows 11 installation initiated.

Final restoration and security validation remain pending.

## 15. Technical Conclusion

The assessment demonstrated that physical access to an 
insufficiently protected endpoint can expose locally stored 
information independently of operating system authentication.

The assessment also demonstrated the importance of:

- Read-only source examination.
- Understanding cloud synchronization artifacts.
- Preserving recovered file integrity.
- Interpreting hardware-level diagnostic messages.
- Independently verifying sanitization outcomes.
- Documenting technical limitations.

All 236 recovered OneDrive files passed SHA-256 integrity 
verification.

All user-addressable bytes of the internal hard drive 
passed independent zero-byte comparison.

The assessment findings support the implementation of 
full-volume encryption, firmware protections, physical 
security controls, and documented media lifecycle procedures.

## 16. Disclosure

This document represents an anonymized, authorized security 
assessment.

Sensitive information, actual user identities, credentials, 
unique hardware identifiers, and recovered files have been 
excluded from publication.
