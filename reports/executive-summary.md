
# Executive Summary

## Physical Endpoint Security Assessment

| Assessment Information | Details |
|---|---|
| Assessor | Jeremy Gonzalez |
| Assessment Date | December 2026 |
| Assessment Type | Authorized Physical Security Assessment |
| Target | Windows-Based Endpoint |
| Primary Finding | Offline Data Exposure |
| Primary Risk Rating | High (Provisional) |
| Sanitization Verification | Passed — User-Addressable Storage |
| System Restoration | In Progress |

## 1. Background

An authorized physical security assessment was conducted on a 
Windows-based endpoint with inaccessible user accounts.

The assessment was designed to evaluate the effectiveness of 
existing endpoint security controls, determine whether locally 
stored information could be accessed independently of Windows 
authentication, recover authorized information, and securely 
sanitize the underlying storage media.

## 2. Assessment Scope

The assessment included:

- Physical access to the designated endpoint.
- Evaluation of external boot capabilities.
- Offline examination of internal storage.
- Identification of locally accessible information.
- Authorized data recovery and integrity verification.
- Storage media sanitization and verification.
- Development of security remediation recommendations.

Network penetration testing, credential cracking, cloud account 
compromise, and lateral movement were outside the assessment scope.

## 3. Executive Findings

The assessment demonstrated that locally stored information 
could be accessed without authenticating to the installed 
Windows operating system.

The endpoint permitted external USB booting, and the internal 
NTFS filesystem was readable from an alternative operating 
system.

These conditions demonstrated that Windows authentication 
alone did not provide sufficient protection against offline 
access by an individual with physical possession of the device.

## 4. Business Impact

An unauthorized individual with physical access to a similarly 
configured endpoint could potentially access locally stored 
information without possessing valid Windows credentials.

Potential organizational consequences include:

- Unauthorized disclosure of sensitive information.
- Exposure of intellectual property.
- Compromise of business records.
- Exposure of personally identifiable information.
- Contractual and regulatory compliance implications.
- Financial and reputational damage.

The actual impact would depend on the sensitivity of the 
information stored on the endpoint.

## 5. Risk Summary

| Finding | Provisional Risk | Description |
|---|---|---|
| F-001 | High | Locally stored data accessible without Windows authentication |
| F-002 | Medium | External USB boot capabilities permitted |
| F-003 | Informational | Cloud-only files unavailable through offline recovery |

Risk ratings are qualitative and reflect the observed 
configuration, physical access requirements, and potential 
confidentiality impact.

Final organizational risk acceptance requires consideration 
of data sensitivity and applicable compensating controls.

## 6. Data Recovery Results

The assessment identified approximately 8.8 GB of apparent 
OneDrive content, with substantially less data physically 
allocated on the local storage device.

A total of 236 locally allocated OneDrive files were recovered, 
representing approximately 139 MiB of data.

SHA-256 cryptographic verification confirmed that all 236 
recovered copies matched their readable source files.

Recovered information was transferred to an access-controlled 
organizational storage location.

Cloud-only files were not recovered through offline examination.

## 7. Media Sanitization Results

An ATA Enhanced Secure Erase operation was attempted on the 
1 TB internal SATA hard drive.

An ambiguous command response and subsequent storage access 
errors required additional technical troubleshooting.

Independent post-operation verification established that:

- The drive reported its original storage capacity.
- No partition table was detected.
- No filesystem signatures were detected.
- All 1,000,204,886,016 user-addressable bytes matched a 
  zero-byte reference.
- The full-disk comparison completed with exit code 0.
- ATA password protection was disabled.
- The drive was unlocked and accessible.

The full user-addressable storage verification passed.

The firmware erase operation itself could not be independently 
confirmed as successful, and inaccessible or remapped sectors 
were outside the verification scope.

## 8. Recommended Remediation

### Immediate Priority

- Implement and verify full-volume encryption.
- Centrally manage encryption recovery keys.
- Restrict unauthorized external boot capabilities.
- Protect UEFI configuration settings.

### Near-Term Priority

- Enforce Secure Boot on compatible endpoints.
- Validate endpoint encryption through centralized monitoring.
- Review physical access and device custody procedures.
- Establish documented media sanitization requirements.

### Long-Term Priority

- Conduct periodic endpoint security assessments.
- Incorporate physical access scenarios into risk assessments.
- Maintain documented asset lifecycle management procedures.
- Replace aging storage hardware where appropriate.

## 9. Conclusion

The assessment demonstrated the importance of defense in depth 
when protecting endpoint storage.

Operating system authentication should be supplemented by 
storage encryption, firmware protections, physical security 
controls, and centralized security monitoring.

The assessment successfully demonstrated authorized offline 
data recovery, cryptographic integrity verification, and 
full user-addressable disk sanitization verification.

System restoration and final security validation remain 
pending.

## 10. Disclosure

This report is a sanitized professional portfolio document.

Organizational identities, user account information, 
credentials, sensitive filenames, recovered information, 
and unique hardware identifiers have been excluded.
