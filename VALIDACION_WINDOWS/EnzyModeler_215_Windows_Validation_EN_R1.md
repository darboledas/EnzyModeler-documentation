# Windows validation report

**IMA Scientific Software** · EnzyModeler 2026 · version 2.0.0.215 · revision R1 · 27 December 2026

Edition intended for public review, pending publication approval. Internal validation, not independent certification.

### Purpose and environment

Targeted functional test of installation, activation, persistence, deactivation and uninstallation of EnzyModeler 2026 2.0.0.215, performed on 26 December 2026 on a second computer with 64-bit Windows 11 Pro Education, build 26300, under a new test account. This is not a certified completely clean Windows installation. Detection of Python aliases does not establish the absence of other Python installations. [W1–W2]

### Identification of the tested installer

The installer is 82,504,255 bytes and its SHA-256 recorded and checked during the test is: dfce6374a76ab25dd9ed076c3634a946f207a886249301ca40d45bddf8a1aa59. The installer hashes have not been recalculated and the test has not been rerun during this documentary review.

| Observed scenario | Result and scope |
|---|---|
| Interactive installation | Wizard completed successfully. |
| First launch | Application launched in Education mode. |
| Professional access without licence | Licence-management dialogue displayed. |
| Import of test licence | Professional activation observed. |
| Professional access and persistence | Confirmed by the operator after closing and reopening. |
| Offline import and persistence | Reported by the operator, without instrumented connectivity records. |
| Local deactivation | Return to Education and licence request on attempted Professional access, according to operator. |

### Limit of the activation test

The test licence was issued using the private RC2 manager. RC3-specific tests are later and documented separately. The 1,088 source-based scientific cases are not claimed to have been repeated on this computer or on the installed program.

## Uninstallation and observations

### Removal check

The Windows wizard and test evidence show removal of version 215. A check report dated 26 December 2026 records the following values, compared with the original JSON retained in the dossier. [W1–W3]

| Post-uninstallation check | Recorded result |
|---|---|
| Executable retained | No |
| Installation directory retained | No |
| Matching registered installations | 0 |
| Matching active processes | 0 |
| Matching shortcuts | 0 |

### Interpretation and limits

The results cover the paths, records, processes and names examined during the test. They do not establish the absence of all residual user data or preservation of untested projects. Update mechanisms, legacy licence migration, silent installations, other Windows versions and all possible configurations were not exhaustively verified by this test.

### Outstanding NTS interface observation

The operator reported operation in airplane mode and a time indication that did not unambiguously distinguish a new authenticated reference from another available reference. Connectivity was not instrumented and the time source was not determined; neither new authentication nor a demonstrated vulnerability can be claimed. The observation remains open for a later update, and the warning in the manual is retained.

### Conclusion

The documented targeted workflow was satisfactory within its scope. Testing on a second computer is not independent certification by a separate organisation and does not validate all scientific functionalities or installation on all computers. The historical installer-agreement reference remains subject to contractual review before commercial distribution.

## References

[W1] F52 documentary closure, 26 December 2026. SHA-256: afa8a7deb0b523fcb4636ec3e36241036fe642cb4533bf8cfee3ece2198a1ac6.

[W2] F45 installation and licensing test addendum, 26 December 2026.

[W3] Original F45I post-uninstallation check JSON, 26 December 2026. SHA-256: 03327c2294312b6b7763976aff50e1166590b7237633f7cac18ddd40db6ce2bb.

Originals, screenshots and private identifiers remain in the internal dossier. Published values are limited to non-identifying outcomes.

