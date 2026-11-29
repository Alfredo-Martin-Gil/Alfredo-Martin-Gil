# Alfredo Martín Gil, MD

**Physician | Clinical AI Evaluation & Safety**

Based in San Juan, Argentina. Open to remote opportunities with Canadian healthcare teams.
I bring prehospital emergency and haemodialysis experience and postgraduate training in healthcare AI to clinical AI evaluation, governance, and clinical informatics.

## Selected technical evidence

- **Clinical AI evaluation and safety.** In 4 of 8 authored synthetic pairs, rephrasing the same prehospital scenario removed all lexical matches and changed the prototype’s internal band. [Reproducible wording evaluation](https://github.com/Alfredo-Martin-Gil/clinical-nlp-triage-open-source/blob/main/docs/synthetic_rephrasing_evaluation_v0.1.md) · [Automated benchmark checks](https://github.com/Alfredo-Martin-Gil/clinical-nlp-triage-open-source/pull/10)
- **Clinical informatics.** A reproducible workflow converts synthetic encounters to FHIR R4-shaped resources and a 30-day readmission table, with data-quality checks. [EHR–FHIR readmissions workflow](https://github.com/Alfredo-Martin-Gil/ehr-fhir-readmissions#reproduce-locally)
- **ML methodology audit.** A re-analysis of cardiovascular datasets isolates the test set before preprocessing and resampling. [Methodology and reproducible holdout](https://github.com/Alfredo-Martin-Gil/TFM_Cardiovascular_AI#what-was-repaired)

## Portfolio at a glance

- [One-page portfolio](ONE_PAGE_PORTFOLIO.md) — concise, printable overview.
- [Evidence inventory](EVIDENCE_INVENTORY.md) — artefacts, current commits, evidence types, and limits.
- [Reusable CV summary](CV_SUMMARY.md) — short descriptions for Canadian applications.
- [Comparative portfolio audit](PORTFOLIO_AUDIT_2026-08-22.md) — verified before/after review of all nine public repositories.

## Selected Clinical AI portfolio

### 1. Clinical NLP Triage — applied research prototype

[**clinical-nlp-triage-open-source**](https://github.com/Alfredo-Martin-Gil/clinical-nlp-triage-open-source)

An open-source research prototype for auditable clinical risk-signal detection in free-text triage notes. It uses synthetic data and transparent rule-based logic to make assumptions, failure modes, and evaluation boundaries inspectable.

**Demonstrates:** clinical problem framing, traceability, synthetic evaluation, conservative failure messaging, human oversight, and governance documentation.

**Boundary:** research and education only. It is not clinically validated, deployed, production-ready, or intended for real-patient decisions.

### 2. Clinical Reflection Band — research concept

[**clinical-reflection-band**](https://github.com/Alfredo-Martin-Gil/clinical-reflection-band)

A research-stage conceptual architecture exploring whether AI could support reassessment when the clinician's working frame becomes less coherent with an evolving patient trajectory.

**Demonstrates:** safety-oriented research framing, human factors, workflow boundaries, failure-mode thinking, and validation planning.

**Boundary:** conceptual research artefact. It has no implemented algorithm, clinical validation, deployment, or regulatory status.

### 3. Prehospital Clinical Decision Uncertainty — clinical foundation

[**prehospital-clinical-decision-uncertainty**](https://github.com/Alfredo-Martin-Gil/prehospital-clinical-decision-uncertainty)

A clinical-operational analysis of decision-making under uncertainty in prehospital care, using acute dyspnoea as a worked context.

**Demonstrates:** workflow analysis, uncertainty management, reassessment, responsibility boundaries, and requirements for responsible decision support.

**Boundary:** operational analysis, not a guideline, protocol, algorithm, or software implementation.

## Reproducible implementation case studies

### Synthetic EHR to FHIR readmissions

[**ehr-fhir-readmissions**](https://github.com/Alfredo-Martin-Gil/ehr-fhir-readmissions)

A deterministic local workflow that turns six fully synthetic encounters into quality-checked FHIR R4-shaped resources and a derived 30-day readmission table.

**Demonstrates:** interoperability reasoning, data contracts, quality gates, reproducible artefacts, tests, licensing, and CI.

**Boundary:** synthetic technical demonstration only. It is not a predictive model, deployed integration, externally validated FHIR conformance implementation, or clinical system.

### Cardiovascular ML methodology audit

[**TFM_Cardiovascular_AI**](https://github.com/Alfredo-Martin-Gil/TFM_Cardiovascular_AI)

A reproducible repair of a previous thesis analysis: raw data are split before learned transformations; imputation, scaling, and Framingham SMOTE remain inside training pipelines; the test set stays isolated.

**Demonstrates:** leakage detection and repair, pipeline design, provenance hashes, reproducible holdout reporting, tests, CI, and preservation of negative results.

**Boundary:** retrospective technical holdout only. It is not externally validated, calibrated for clinical use, geographically generalisable, or suitable for patient decisions. Dataset redistribution terms still require confirmation.

## How the three core projects connect

1. **Clinical foundation:** describe the workflow, uncertainty, and responsibility boundaries.
2. **Applied prototype:** test a transparent, auditable approach with synthetic data and explicit failure analysis.
3. **Research concept:** explore a complementary human-factors question around reassessment and cognitive safety.

This sequence supports implementation work without turning a prototype or concept into evidence of clinical deployment.

## Working focus

- Clinical workflow and implementation analysis
- Patient safety, human oversight, and failure-mode analysis
- Evaluation and validation planning
- Explainability, traceability, and governance boundaries
- Communication across clinical, technical, research, and product teams

## Published books

- **Implantación y gobernanza de inteligencia artificial en sanidad: Del problema clínico a la validación, integración, monitorización y retirada del sistema.** ISBN-13: `979-8189973345`. Kindle ASIN: `B0HCF3K6J3`. Paperback ASIN: `B0HCDQM3Y7`.
- **IA GENERATIVA EN LA PRÁCTICA SANITARIA: Cómo utilizar, evaluar y supervisar sistemas generativos con seguridad.** ISBN-13: `979-8189603921`. Kindle ASIN: `B0H6BGQKQS`. Paperback ASIN: `B0HCDG1N63`.
- **Clinical AI Implementation and Governance: From Clinical Need and Local Validation to Safe Deployment, Monitoring, and System Retirement.** ISBN-13: `979-8190508161`. Kindle ASIN: `B0HCKMHRCQ`. Paperback ASIN: `B0HCTSNL6T`.

### Editorial work in progress

- **Inteligencia artificial para la vida real.** Forthcoming 2026 via Amazon KDP. Paperback ISBN-13: `979-8193680574`. Imprint: `Independently published`. ISBN assigned; the title is not represented as already released until the Amazon listing is live.
- **Inteligencia artificial en pacientes complejos y de alto riesgo.** Spanish-language manuscript in final editorial proofing, with a verified reflowable EPUB and 17 × 25 cm print-layout proof. Not yet published; no ISBN is claimed.

## Current professional development

- **Procesos de decisión organizacional con modelos analíticos y ciencia de datos** — postgraduate course, Facultad de Ciencias Exactas, Físicas y Naturales, Universidad Nacional de San Juan, Argentina (August–September 2026; 50 hours).
- The course covers descriptive, predictive, and prescriptive analytics; exploratory data analysis and visualisation; machine learning and model validation; optimisation and simulation; decision-support systems; and data/model governance.
- This is a postgraduate course offered within the Doctorado en Ciencias de la Informática academic programme; it is not represented here as doctoral enrolment.

## Evidence and representation boundaries

The repositories above contain different kinds of evidence: a research prototype, a conceptual architecture, and a clinical-operational analysis. None should be described as:

- a validated clinical AI system;
- a deployed hospital implementation;
- proven to improve clinical outcomes;
- a production-ready medical device;
- compliant with Health Canada or another regulator;
- supported by an active or certified quality-management system.

Synthetic benchmark results are engineering evidence only and do not establish clinical performance or safety.

## Verified repository state

The [evidence inventory](EVIDENCE_INVENTORY.md) links the current integration commits, reproducible artefacts, metrics, and explicit limits. The [comparative audit](PORTFOLIO_AUDIT_2026-08-22.md) records the verified before/after state of all nine public repositories and the remaining non-cosmetic work.

## Connect

- Email: [alfredomartinmedico@gmail.com](mailto:alfredomartinmedico@gmail.com)
- [LinkedIn](https://www.linkedin.com/in/alfredo-martin-gil-healthcare-ai/)
- [GitHub repositories](https://github.com/Alfredo-Martin-Gil?tab=repositories)

---

Portfolio content © Alfredo Martín Gil. Repository reuse terms are described in [LICENSE](LICENSE). Citation metadata are available in [CITATION.cff](CITATION.cff).
