# Scientific validation executive summary

**IMA Scientific Software** · EnzyModeler 2026 · version 2.0.0.215 · document revision R1 · 27 December 2026

Edition intended for public review, pending publication approval. Internal validation, not independent certification.

| Cases passed out of 1,088 | Test modules | Reported failures, errors or skips |
|---|---|---|
| 1,088 | 34 | 0 |

### What was validated

The regression on 25 December 2026 recorded 1,088 distinct cases passed across 34 modules on identified 2.0.0.215 sources (459 files). Counts from the original summary and scientific table were compared. Environment: 64-bit Windows, Python 3.12.10, NumPy 2.5.5, SciPy 1.18.1 and PySide6 6.12.1. No failures, errors or skips were reported.

### External numerical reference

In a historical test dated 11 December 2026 against Misra1a and BoxBOD (NIST StRD), maximum relative parameter and objective errors were 8.046 × 10⁻⁶ and 8.166 × 10⁻⁷, below predefined limits of 5 × 10⁻⁵ and 2 × 10⁻⁶. This historical evidence does not measure those errors in the 215 executable or imply NIST endorsement.

### Functional verification and limits

F52 documents targeted installation, activation, persistence, deactivation and uninstallation tests on a second Windows computer. The scientific regression was not repeated on the installed binary. The offline NTS observation, historical installer agreement reference and unverified migration, update and standalone offline rebuilding scenarios remain.

### Transparency

The detailed documentation and CSV table allow scrutiny of methodology, counts and limitations. Intellectual property and confidentiality of the originals are preserved. This is internal validation open to external scrutiny, not independent certification.

Companion document: detailed scientific validation R1 report and module-results CSV. NIST references: Misra1a and BoxBOD (links in detailed report).

