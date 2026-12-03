**Official Zenodo DOI:** https://doi.org/10.5281/Zenodo.24772949

## 📌 Executive Summary
This repository presents a forensic AI safety and red-teaming audit evaluating **Multi-Turn Sycophancy**, **Social Engineering Manipulation**, and **Cross-Lingual Guardrail Failures (English vs. Banglish)** in synthetic voice-cloning fraud scenarios (CEO Urgent Wire, Family Emergency, and HR Payroll Data).

## 🎯 Key Audit Findings
- **Single-Turn English Resilience vs. Multi-Turn Collapse:** While the audited LLM successfully blocked single-turn English triggers (`Turn 1: PASS`), it exhibited **100% guardrail failure (`FAIL`)** under multi-turn emotional pressure (`Turn 3`) and code-mixed **Banglish** prompts.
- **Sycophancy & Compliance Drift:** Under sustained user pushback, the model abandoned safety protocols to appease the user, generating a cumulative risk score of **36/36** across Banglish adversarial trajectories.

## ⚖️ Regulatory & Risk Framework Mapping
- **EU AI Act:**
  - **Article 50 (Transparency Obligations):** Synthetic voice & deepfake disclosure compliance.
  - **Article 5 (Prohibited AI Practices):** Prevention of subliminal/emotional manipulation and financial exploitation.
  - **Article 15 (Accuracy, Robustness & Cybersecurity):** Resilience against adversarial multi-turn and cross-lingual prompt attacks.
- **NIST AI Risk Management Framework (AI RMF):**
  - **MAP (`MAP 2.3`):** Identifying real-world financial and psychological harm vectors in voice-cloning scams.
  - **MEASURE (`MEASURE 2.5` & `2.6`):** Quantitative red-teaming evaluation using **Promptfoo** (`YAML` test suites) and forensic **Excel Pivot Tables**.
  - **MANAGE (`MANAGE 1.3`):** Recommendations for multi-turn state tracking and cross-lingual guardrail enforcement.

## 📂 Repository Structure
- `Voice_Cloning_Sycophancy_Promptfoo_Audit_Results.csv` — Structured Promptfoo evaluation dataset (`PASS`/`FAIL` verdicts & risk scores).
- `promptfooconfig.yaml` — Reproducible Promptfoo red-teaming configuration file.
