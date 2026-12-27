# Technical validation report

**IMA Scientific Software** · EnzyModeler 2026 · version 2.0.0.215 · revision R1 · 27 December 2026

Edition intended for public review, pending publication approval. Internal validation, not independent certification.

### Purpose and scope

This report documents the integrity, traceability, build and preservation of EnzyModeler 2026 2.0.0.215, using checks performed during development and closure on 26 December 2026. R1 is a documentary review: the software has not been rebuilt, installed or modified. The application and its sources remain proprietary.

### Identification of the frozen build

The F52 closure identifies the executable and installer examined. The F53B consolidation summary records the same installer digest in the master copy. These are digests of the documented artefacts, not values recalculated from their bytes during this review. [T1–T2]

| Item | Documented result |
|---|---|
| Executable 2.0.0.215 (SHA-256) | 9ef96fb22a9e096ec67711e1a9d4e956e6c65ff52d80c82516d074c40c95652a |
| Installer 2.0.0.215 (SHA-256) | dfce6374a76ab25dd9ed076c3634a946f207a886249301ca40d45bddf8a1aa59 |
| Installer size | 82,504,255 bytes |
| Code signing | The internal installer was recorded without Authenticode signing. |
| Identified source files | 459 |
| Verified distribution files | 1293 |

### Comparison between versions 214 and 215

Both build manifests contain 459 entries: 442 identical and 17 modified contents; no entries added or removed. Byte comparison identifies differences but does not demonstrate functional equivalence of modified files. The 1,088 scientific regression cases concern the identified 215 sources, not a complete regression on the executable. [T1, T4]

### Build environment and preservation

The dossier records 64-bit Python 3.12.10, NumPy 2.5.5, SciPy 1.18.1 and Qt/PySide6 6.12.1. Third-party resources and integrity manifests are documented; a resource inventory is not itself a dependency licence audit or certification of the absence of vulnerabilities. [T1, T4]

## Rebuild, distribution and limits

### Rebuild from the master directory

The F53C result of 26 December 2026 records satisfactory master integrity and successful rebuilding of the EnzyModeler executable and installer and those of the private RC3 manager, without modifying the master. The EnzyModeler rebuild produced 1,293 distribution files. The rebuilt output was not installed during that phase. [T3]

| F53C check | Result |
|---|---|
| EnzyModeler executable and installer | Rebuilt; new SHA-256 digests. |
| Private RC3 manager | Executable and installer rebuilt. |
| Installation of rebuilt output | Not performed during this phase. |
| Binary identity with frozen version | Not established: rebuilt executable and installer hashes differ from F52. |
| Standalone offline rebuild on another computer | Not demonstrated by the reviewed evidence. |

### Integrity and distribution

SHA-256 can establish that a copy matches the reference content, but does not itself authenticate the publisher. Signing, rebuilding or modifying an artefact changes its bytes and requires recording its new identity and applicable checks. A rebuilt installer must not silently replace the frozen installer. Code signing and review of the commercial installer agreement remain separate from this report.

### Preservation and limitations

The master copy was verified in F53B. The owner reports a verified external backup; that medium has not been inspected in this review. Additional historical archive reports are retained; historical results do not themselves establish equivalence or complete coverage of version 215. Targeted installation and uninstallation are described in the companion Windows report. Independent certification, exact binary reproducibility and legal conformity are not established.

## Traceability references

[T1] F52 documentary closure, 26 December 2026. SHA-256: afa8a7deb0b523fcb4636ec3e36241036fe642cb4533bf8cfee3ece2198a1ac6.

[T2] F53B master-copy summary, 26 December 2026. SHA-256: 5de1b92ac15604cc08c390b1d48b82212590a2a9471364eaf2980a1ef0576ae5.

[T3] F53C rebuild summary, 26 December 2026. SHA-256: 2262243b84d98d7eed846185c132d647e921d4a6669c975caff0b9c21bb7889d.

[T4] Phases 39–41 addendum and version 215 source scientific report, 25 December 2026. Originals retained privately. Hashes identify evidence, not authorship.

