# Endpoint Security Assessment & Remediation

An authorized, hands-on assessment of a retired Windows workstation focused on physical-access risks, controlled data recovery, cryptographic integrity verification, logical media sanitization, and post-installation security validation.

## Project outcome

| Area | Result |
| --- | --- |
| Original data-at-rest protection | Exposed — original Windows volume was decrypted |
| Controlled file recovery | 236 selected files recovered; SHA-256 verification reported successful |
| Logical disk overwrite | Verified across 1,000,204,886,016 user-addressable bytes before OS installation |
| Windows installation | Windows 11 Home installed; desktop reached |
| TPM | TPM 2.0 detected and ready; TPM-backed BitLocker protector failed to provision |
| BitLocker | Used-space encryption reported at 100%; protection remained off at last verified check |
| Secure Boot | Initially enabled; boot signature violation after update/restart; temporarily disabled to restore bootability |
| Final disposition | Assessment complete; preventive hardening and offline-access retest remain open |

The key lesson: **encryption progress, TPM readiness, and a firmware setting are not substitutes for verifying effective protection.**

## Assessment workflow

1. Enumerate storage and inspect the original Windows filesystem read-only.
2. Assess offline data exposure and recover only authorized selected files.
3. Verify recovered-file integrity and transfer files to restricted storage.
4. Troubleshoot media erase and verify logical zeroing before reinstalling Windows.
5. Validate firmware, TPM, encryption, and boot trust; document observed failures and residual risks.

## Deliverables

- [Executive summary](reports/executive-summary.md)
- [Technical assessment and remediation report](reports/technical-assessment.md)
- [Evidence register](evidence/README.md)
- [Sanitized screenshot evidence](evidence/screenshots/README.md)

## Tools and skills

Ubuntu Linux, Windows PowerShell, Windows Recovery Environment, UEFI firmware, HP hardware diagnostics, Microsoft Secure Boot Recovery, storage and filesystem enumeration, cryptographic integrity checks, endpoint security controls, boot troubleshooting, evidence sanitization, and risk reporting.

## Scope and disclosure

This was a physical assessment of an authorized retired workstation, not a remote intrusion or a test of a live production environment. Recovered documents, usernames, device serial numbers, recovery keys, and original photographs are excluded from the portfolio materials. Device reuse for sensitive workloads is not recommended while the remaining security findings are open. Logical overwrite verification does not establish firmware-level purge or certification of sanitization.
