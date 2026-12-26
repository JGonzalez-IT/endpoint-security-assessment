
# Evidence Register

## Overview

This directory documents the technical evidence collected during an authorized physical endpoint security assessment, offline data recovery, media sanitization, and system restoration.

Evidence was collected to support assessment findings, demonstrate technical methodology, and validate remediation activities.

## Evidence Inventory

| ID | Evidence Description | Result |
|---|---|---|
| E-01 | Physical storage device identification | Completed |
| E-02 | Offline NTFS filesystem enumeration | Completed |
| E-03 | Read-only filesystem mounting | Verified |
| E-04 | Offline access to unencrypted user data | Confirmed |
| E-05 | OneDrive cloud placeholder analysis | Completed |
| E-06 | Locally available file recovery | 236 files recovered |
| E-07 | SHA-256 file integrity verification | Passed |
| E-08 | ATA security capability enumeration | Completed |
| E-09 | Enhanced Secure Erase execution | Attempted |
| E-10 | ATA command error and kernel log analysis | Completed |
| E-11 | Post-sanitization partition inspection | No partitions detected |
| E-12 | Filesystem signature inspection | No signatures detected |
| E-13 | Hexadecimal disk inspection | Zero-filled sample |
| E-14 | Full user-addressable disk comparison | Passed |
| E-15 | Post-sanitization ATA security inspection | Unlocked |
| E-16 | Windows 11 reinstallation | Initial setup reached |
| E-17 | BitLocker implementation | Pending |
| E-18 | Post-remediation offline access testing | Pending |

## Evidence Validation

### Recovered File Integrity

SHA-256 cryptographic hashes were used to compare 236 recovered files against their original readable source files.

All 236 files passed integrity verification.

### Storage Sanitization Verification

- Storage capacity: 1 TB
- Verified addressable bytes: 1,000,204,886,016
- Verification method: Full byte-by-byte comparison against a zero-byte stream
- Verification exit code: 0
- Result: All exposed user-addressable bytes matched zero

The initial ATA erase operation encountered command and device communication errors. Subsequent verification confirmed that the user-addressable storage was zero-filled.

Verification does not independently establish sanitization of inaccessible or remapped physical sectors.

## Evidence Handling

Portfolio evidence must exclude:

- Personal identifying information
- Organizational identifiers
- Usernames and credentials
- Recovered documents and confidential information
- Hardware serial numbers and unique device identifiers
- Proprietary system information

Only appropriately redacted and authorized evidence may be published.

## Screenshots

Approved screenshots will be organized in the `screenshots/` directory and referenced using their corresponding evidence identifiers.

## Assessment Limitations

This assessment was limited to the authorized endpoint and its locally accessible storage.

Cloud-only files, inaccessible physical sectors, and external systems were outside the verified recovery and sanitization scope.

## Final Validation

Post-remediation testing will evaluate whether full-disk encryption prevents unauthorized offline access to synthetic test data.
