# Security and licensing report

**IMA Scientific Software** · EnzyModeler 2026 · version 2.0.0.215 · revision R1 · 27 December 2026

Edition intended for public review, pending publication approval. Internal validation, not independent certification.

### Purpose and scope

This document communicates internal licensing and custody checks performed during development of EnzyModeler 2026 2.0.0.215 and closure of the private 1.0-RC3 manager. No new security assessment or penetration test has been performed. The documentation is prepared for future public scrutiny without revealing private operational material.

### Three distinct controls

Ed25519 licence signing protects licence-document authenticity and integrity relative to the corresponding public key. SHA-256 identifies content by its digest. Authenticode is Windows code-signing technology that supports verification of signed software integrity and publisher identity through a trust chain. None of these three mechanisms establishes overall software security on its own. [S1, R1–R2]

| Control | Documented state |
|---|---|
| Ed25519 licence signing | Used by the licensing system. |
| SHA-256 manifests | Used for integrity and traceability checks. |
| Authenticode for installer 215 | F52 records the internal installer without code signing. The commercial signing decision remains separate. |

### Evidence preceding closure

F52 records comparison of earlier evidence of 15 cryptographic checks, 22 manager checks and eight integration modules, as well as an updated contract. Counts are kept separate; they are not described as one independent suite or added to the 1,088 scientific cases. They are not automatically attributed to RC3. [S1]

### Activation and functional validation

On the second Windows computer on 26 December 2026, issuance of a test licence by RC2, its import into version 215, Professional access, persistence and return to Education after deactivation were documented. This is targeted evidence for the installed product, not exhaustive security testing or verification of all commercial workflows. [S1]

## Subsequent manager status and limitations

### RC3 checks

Later documentation records compilation and functional RC3 checks on Windows: startup, preservation of the register and signing material, filename suggestion, licence issuance and verification, audit-register checking and creation of a verified local backup. The initial production commercial register was kept empty of clients, orders and licences according to the consolidation summary and improvement register. Subsequent rebuilding of its artefacts is recorded in F53C. This report does not distribute the manager or reproduce its operation. [S2–S4]

### Custody and privacy

The documentation records verification of correspondence of public production material, an encrypted private backup and an integrity-checked register copy. These checks are limited to the described evidence; they do not establish the absence of exposure, vulnerabilities or data loss in all scenarios. Keys, custody paths, passwords, machine fingerprints, requests, issued licences, commercial records and manager installers are not published.

### NTS observation and security scope

The offline test reported by the operator does not establish that a new authenticated time reference was obtained. The source of the indication was not determined and connectivity was not instrumented. Clarification of the message is reserved for a future version. The observation is neither declared resolved nor established as a vulnerability. Exhaustive temporal protection against manipulation, legacy licence migration, comprehensive security testing and the absence of secrets in unexamined formats are not established. [S1, S4]

### Distribution conditions

The installer agreement retains a historical reference to an earlier candidate; its contractual suitability requires review before sales are authorised. Authenticode software signing is not replaced by licence signing. This documentation provides no independent security certification, guarantee of invulnerability or formal regulatory-compliance assessment.

## References

[S1] F52 documentary closure, 26 December 2026. SHA-256: afa8a7deb0b523fcb4636ec3e36241036fe642cb4533bf8cfee3ece2198a1ac6.

[S2] F53B summary, 26 December 2026. [S3] F53C summary, 26 December 2026. [S4] Improvement register and private RC3 manual, post-F52 revision. Restricted originals.

[R1] RFC 8032, EdDSA: https://www.rfc-editor.org/info/rfc8032/

[R2] Microsoft Learn, Authenticode digital signatures: https://learn.microsoft.com/en-us/windows-hardware/drivers/install/authenticode

