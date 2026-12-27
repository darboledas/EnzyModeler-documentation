# EnzyModeler 2026

**IMA Scientific Software** · Version 2.0.0.215 · 64-bit Windows

[Español](README_ES.md) | [User manual](MANUALES/EnzyModeler_2026_Manual_EN_215_R1_REVISION.pdf) | [Scientific validation](AUDITORIA_CIENTIFICA/EnzyModeler_215_Scientific_Validation_EN_R1.pdf)

> Scientific transparency and documentation repository. Documentation candidate R2, pending publication authorisation. The product is proprietary; this repository does not distribute source code or the installer.

![Education start screen](CAPTURAS/01_inicio.png)

EnzyModeler is a desktop application for enzyme kinetics, mathematical modelling, initial-rate fitting and experimental data analysis. It supports the organisation of observations and units, model selection, parameter estimation, diagnostic assessment and documentation of results. Its Professional Laboratory workspace provides experimental records, batch analysis, and reaction mechanism simulation and fitting tools.

It is intended for students, biochemistry and biotechnology educators, researchers and laboratories. Its purpose is to support rigorous, traceable quantitative analysis and teaching, not to replace experimental judgement or automatically validate a laboratory method.

## Models and tools

| Area | Documented capabilities |
|---|---|
| Initial rates | Michaelis–Menten; competitive, uncompetitive, pure non-competitive and mixed reversible inhibition; reversible Uni–Uni reaction; bisubstrate kinetics; Hill; substrate inhibition. |
| Experimental conditions | pH profile, Arrhenius, Eyring and thermal inactivation. |
| Allostery | MWC and KNF binding simulations. |
| Fitting and diagnostics | Least squares, parameter estimates, residuals, fit indicators and uncertainty depending on model and data. |
| Professional Laboratory | Experimental records, batch analysis, model comparison; reaction mechanism definition, simulation, comparison and fitting. |
| Results documentation | Project management, plots and reports, exports and file digests depending on the operation. |

Additional engine functions (IC50, tight/slow binding, irreversible inhibition and progress curves, global fitting, among others) described in Chapter 15 do not imply confirmed access from the version 215 interface.

![Michaelis–Menten fit using demonstration data](CAPTURAS/02_ajuste.png)

![Fit residual plot](CAPTURAS/03_residuos.png)

![Mechanism simulation with synthetic data](CAPTURAS/04_mecanismo.png)

Actual screenshots from version 215 retained in the documentation: Spanish interface, installed application views and component views obtained in the documentation environment. Data are synthetic or for demonstration.

## Editions

| | Education | Professional Laboratory |
|---|---|---|
| Planned edition | Free | Valid commercial licence |
| Learning, models and examples | Basic workspace | Analysis workspace |
| Experimental records | Not included as a professional tool | Valid licence required |
| Batch analysis and model comparison | Not included as professional tools | Valid licence required |
| Mechanism simulation, comparison and fitting | Not included as professional tools | Valid licence required |

Summary based on the R1 manual, subject to confirmation of capabilities and applicable terms before launch. A DEMO view does not authorise professional use. Final prices and acquisition terms will be announced through authorised channels; purchases are not accepted through this repository.

## Scientific and technical validation

The regression dated 25 December 2026 documents **1,088 distinct scientific test cases passed in 34 modules**, with no declared failures, errors or omissions, on the identified version 215 sources. Targeted Windows installation, activation and removal checks have a separate scope and do not constitute a repetition of that suite on the installed executable.

Earlier comparisons with NIST StRD reference data are described with their date, scope and tolerances; they do not constitute NIST certification or endorsement. Documentation is intended for external scrutiny; validation is internal, not independent certification. Model suitability or accuracy of every analysis is not guaranteed.

| Documentation | PDF |
|---|---|
| User manual | [English](MANUALES/EnzyModeler_2026_Manual_EN_215_R1_REVISION.pdf) · [Spanish](MANUALES/EnzyModeler_2026_Manual_ES_215_R1_REVISION.pdf) |
| Detailed scientific validation | [English](AUDITORIA_CIENTIFICA/EnzyModeler_215_Scientific_Validation_EN_R1.pdf) · [Spanish](AUDITORIA_CIENTIFICA/EnzyModeler_215_Validacion_Cientifica_ES_R1.pdf) |
| Executive summary | [English](AUDITORIA_CIENTIFICA/EnzyModeler_215_Executive_Summary_EN_R1.pdf) · [Spanish](AUDITORIA_CIENTIFICA/EnzyModeler_215_Resumen_Ejecutivo_ES_R1.pdf) |
| Technical validation | [English](AUDITORIA_TECNICA/EnzyModeler_215_Technical_Validation_EN_R1.pdf) · [Spanish](AUDITORIA_TECNICA/EnzyModeler_215_Validacion_Tecnica_ES_R1.pdf) |
| Security and licensing | [English](AUDITORIA_SEGURIDAD/EnzyModeler_215_Security_Licensing_EN_R1.pdf) · [Spanish](AUDITORIA_SEGURIDAD/EnzyModeler_215_Seguridad_Licenciamiento_ES_R1.pdf) |
| Windows validation | [English](VALIDACION_WINDOWS/EnzyModeler_215_Windows_Validation_EN_R1.pdf) · [Spanish](VALIDACION_WINDOWS/EnzyModeler_215_Validacion_Windows_ES_R1.pdf) |

- [Module results (bilingual CSV)](AUDITORIA_CIENTIFICA/Scientific_validation_module_results_215.csv)
- [Manual examples (CSV and instructions)](MANUALES/EJEMPLOS/)
- [Release notes and limitations](RELEASE_NOTES/2.0.0.215_EN.md)
- [SHA-256 manifest for this documentation](SHA256SUMS.txt) · [Verification instructions](INTEGRITY.md)

## Requirements and installation

- Distribution built for 64-bit Windows with its runtime included.
- Targeted test on 64-bit Windows 11 Pro Education, build 26300, with a new user account. Minimum RAM, all configurations and other Windows versions have not been certified.
- Obtain the installer only from an authorised channel when announced. Verify its identity and SHA-256 digest against a trusted reference. See Chapter 2 of the manual for installation, update and removal, and Chapter 3 for licence activation.
- Manuals are distributed separately; they are not embedded in the version 215 installer.

### Known limitations

The offline NTS indication does not establish that a new authenticated time reference was obtained. The installer retains a historical reference to an internal candidate; distribution terms must be reconciled before commercialisation. The documented rebuild does not establish exact binary identity. Ed25519 licence signing is different from Authenticode code signing. Updates, licence migration, all security scenarios and all computer configurations have not been exhaustively established.

## Acquisition, contact and rights

Official website: [imascientific.es](https://imascientific.es) (currently a provisional corporate page). Corporate contact: [info@imascientific.es](mailto:info@imascientific.es). Acquisition channels, prices and commercial terms will be announced once approved. See [support guidance](SUPPORT.md) and the [intellectual property notice](NOTICE.md). Do not post personal data, licence requests or licence files, or confidential experimental data.

EnzyModeler and its source code are proprietary. This repository contains documentation only; commercial distribution has not yet been authorised. The attached R1 reports and manuals retain their original revision status and are provided as review editions, not independent certification.
