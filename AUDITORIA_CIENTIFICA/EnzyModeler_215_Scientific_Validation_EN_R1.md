# Scientific validation report

**IMA Scientific Software** · EnzyModeler 2026 · version 2.0.0.215 · document revision R1 · 27 December 2026

Edition intended for public review, pending publication approval. Internal validation, not independent certification.

| Cases passed out of 1,088 | Test modules | Reported failures, errors or skips |
|---|---|---|
| 1,088 | 34 | 0 |

### Purpose and scope

EnzyModeler is a proprietary application for enzyme kinetics, data fitting and mechanism simulation. This report communicates the recorded results of its scientific engine without exposing source code or private licensing mechanisms. R1 is a documentary review of existing evidence; no tests were repeated and no new build was produced.

### Principal conclusion

The regression suite run on 25 December 2026 against the identified source set of version 2.0.0.215 recorded 1,088 distinct cases executed and passed across 34 modules. The execution summary and the scientific report table agree row by row. The 230 cases from the preliminary run are included and are not added again. [E1–E2]

### Identification method

The build manifest identifies 459 source and test files. In the recorded workflow, 456 initially matched and three were recovered from other copies by exact SHA-256 matching. The reconstructed set and the execution copy were checked against the manifest. The summary records final verification of the sources, copy and installer. This does not amount to repeating the tests on the frozen executable. [E1–E2]

### Recorded environment

64-bit Windows; Python 3.12.10, NumPy 2.5.5, SciPy 1.18.1 and PySide6 6.12.1. Modules were run separately in isolated profiles using unittest. Structured results, identifiers and logs were recorded. The accumulated 95.531 seconds include process startup; they are not a comparative performance measure. [E1–E2]

### Suite acceptance criteria

Each module had to exit with code zero, execute at least one case and report all cases passed, with no failures, errors, skips, expected failures, unexpected successes or duplicate identifiers. All 34 modules meet these criteria according to the summary. This does not imply coverage of every possible parameter domain, model or combination. [E1]

## 2. Results by module (1 of 2)

Identifiers S01–S34 are assigned for this report. Labels describe existing test suites for public readers; they are not internal filenames. Each row represents one module, without exposing individual cases.

| Public ID | Test area | Executed | Passed |
|---|---|---|---|
| S01 | IC50 analysis | 32 | 32 |
| S02 | Mechanism fitting | 36 | 36 |
| S03 | Slow binding | 17 | 17 |
| S04 | Global inhibition fitting | 25 | 25 |
| S05 | Tight binding | 16 | 16 |
| S06 | Mechanism integration | 57 | 57 |
| S07 | Mechanism accuracy | 47 | 47 |
| S08 | Mechanism observables | 80 | 80 |
| S09 | Conservation | 41 | 41 |
| S10 | Conservation monitoring | 52 | 52 |
| S11 | Mechanism comparison | 26 | 26 |
| S12 | Mechanism Jacobians | 51 | 51 |
| S13 | Mechanism differential equations | 41 | 41 |
| S14 | Stiff systems | 51 | 51 |
| S15 | Mechanism validation | 39 | 39 |
| S16 | Mechanism serialisation | 54 | 54 |
| S17 | Reaction mechanisms | 42 | 42 |

The displayed outcomes are execution counts, not numerical errors. The second part of the table contains the remaining modules.

## 3. Results by module (2 of 2)

| Public ID | Test area | Executed | Passed |
|---|---|---|---|
| S18 | Stoichiometry | 32 | 32 |
| S19 | Mass action | 43 | 43 |
| S20 | Mass-action regression | 26 | 26 |
| S21 | Mechanism end-to-end workflow | 40 | 40 |
| S22 | Reference mechanism fitting | 32 | 32 |
| S23 | Mechanism editor | 28 | 28 |
| S24 | Mechanism experiments | 28 | 28 |
| S25 | Mechanism workbench | 24 | 24 |
| S26 | Slow-binding regression I | 12 | 12 |
| S27 | Slow-binding regression II | 8 | 8 |
| S28 | Progress-curve fitting | 15 | 15 |
| S29 | Progress-curve science | 10 | 10 |
| S30 | Irreversible inhibition | 20 | 20 |
| S31 | pH references | 24 | 24 |
| S32 | Comparative validation | 24 | 24 |
| S33 | Classical inhibition | 4 | 4 |
| S34 | Precision regression | 11 | 11 |
|  | Total | 1088 | 1088 |

Recalculated totals: 1,088 executed, 1,088 passed; 34/34 modules with exit code zero. All other counters in the structured records are zero. The accompanying CSV provides the same bilingual rows and counters.

### Scientific interpretation of the matrix

The rows cover inhibition, integration and accuracy, observables, stoichiometry, conservation, differential equations, Jacobians, stiff systems and parameter fitting, as well as functional exercises for the mechanism workbench. The matrix supports verification of counts, but cannot assign each case to a particular equation, tolerance or dataset without the primary records. It is not exhaustive certification of every model in the catalogue.

### Precision and fitting

The regression includes suites described as mechanism accuracy, Jacobians, reference mechanism fitting and precision regression (S07, S12, S22 and S34). Counts are not measures of absolute or relative error for all functions. The historical quantitative NIST comparison is documented separately on the following page.

## 4. Comparison with NIST references (historical)

The step 203 verification record (11 December 2026) documents internal nonlinear fitting against two public datasets from the NIST Statistical Reference Datasets (StRD) programme. Misra1a contains 14 observations and BoxBOD 6. Both use the two-parameter exponential model y = b1(1 − exp(−b2 x)). [E3, R1–R2] This is historical development evidence, not new measurements of version 215.

The model is represented by the differential equation dC/dt = q − kC, C(0)=0. With t=x/L and C=y/U, k=b2·L and q=b1·b2·L/U; b1=Uq/k and b2=k/L are recovered. The original objective is U² times the normalised objective. This is a mathematical equivalence, not an interpretation of the data as physical enzyme kinetics.

The historical matrix used three published starting points per dataset and four integration methods (RK45, DOP853, Radau, BDF): 24 main fits. Four additional checks included fitting, for 28 fits within 32 identities; the other checks also covered provenance, reference objective, coordinates, record order and export. Coverage was compared across Linux, isolated Windows and active Windows. The errors below are maxima for the 28 fits on active Windows according to the record. [E3]

| Quantity | Predefined limit | Observed maximum |
|---|---|---|
| Relative parameter error | 5 × 10⁻⁵ | 8.04598119182 × 10⁻⁶ |
| Relative objective error vs. NIST | 2 × 10⁻⁶ | 8.16569559719 × 10⁻⁷ |
| Relative difference: numerical vs. closed-form objective | 2 × 10⁻⁶ | 8.16526553876 × 10⁻⁷ |

All three historical maxima fall below the thresholds defined before execution. The objective recomputed with Decimal (70 digits) at the published parameters was approximately 0.124551388944 for Misra1a and 1168.008876556 for BoxBOD; relative agreement ≤ 2 × 10⁻⁹ with the published references according to E3. Unweighted fitting was used, without treating NIST standard errors as instrumental deviations.

Link to 215: regression 37 R2 includes a reference mechanism fitting module with 32/32 cases passed (S22). The summary contains no per-fit metrics and by itself does not establish complete identity of cases and thresholds with step 203. Historical figures are therefore not transferred to the installed version, and no NIST certification or endorsement, global-minimum guarantee or chemical validation is claimed.

## 5. Scope, limitations and traceability

### Distinction between sources and installed product

The targeted test on 26 December 2026 on a second computer with 64-bit Windows 11 (build 26300) documented installation, launch in Education, Professional activation, persistence, return to Education after deactivation and uninstallation. Offline operation was reported by the operator, not instrumented. This does not validate all binary calculations, a completely clean Windows installation or all migration, update and connectivity scenarios. [E4]

### Known observations

The offline NTS reference indication does not establish new time authentication. The installer agreement retains a historical reference to an earlier candidate; its commercial terms must be reconciled before distribution. Standalone offline rebuilding on an independent computer has not been certified. [E4]

### Nature and limits of this review

Verification for this edition is documentary: 34 rows were compared, sums recalculated and the summary digest verified against the scientific report. Individual case records and the 34 log digests were not recalculated during this review; outcomes are those reported by the original execution. Historical reports are not added to the 1,088 total. No code coverage, universal accuracy, clinical validity or reliability across all environments is estimated.

### Transparency with product protection

Figures, general protocol, external references and the aggregate CSV are intended for critical scrutiny. Proprietary code, unredacted logs, personal data, machine identifiers, keys, licences and private records are excluded from publication materials. These results do not constitute an independent audit or third-party endorsement.

## Documentary sources and identifiers

[E1] Structured execution summary, 37 R2, 25 December 2026. SHA-256: c5eed0b7a6e6bf5607e62c1811f806a15c372b685989b243bff703a651a457ad. Archived original with restricted access.

[E2] Scientific report for the version 215 sources, chapter 4, table 4.1 (25 December 2026), recovered from the F52 dossier. Internal original; aggregate results reproduced in this edition.

[E3] Step 203 verification record, 11 December 2026, NIST comparison section. Documented internal historical evidence.

[E4] Version 215 F52 documentary closure, 26 December 2026. SHA-256: afa8a7deb0b523fcb4636ec3e36241036fe642cb4533bf8cfee3ece2198a1ac6. Internal original.

[R1] NIST StRD, Misra1a: https://www.itl.nist.gov/div898/strd/nls/data/misra1a.shtml

[R2] NIST StRD, BoxBOD: https://www.itl.nist.gov/div898/strd/nls/data/boxbod.shtml

R1–R2 identify third-party references. The official links were checked during documentary preparation. SHA-256 identifies content; it does not certify authorship or results.

Companion file: Scientific_validation_module_results_215.csv. Public identifiers S01–S34 link the report and table without revealing internal names.

