# PLAN: MedViet Data Governance & Security Lab

This plan outlines the step-by-step implementation of the Data Governance and Security pipeline for the MedViet AI Platform, following the requirements in `README.md`.

## 📌 Objectives

- Build a robust data governance pipeline.
- Implement PII detection and anonymization for Vietnamese data.
- Enforce Role-Based Access Control (RBAC).
- Implement Envelope Encryption for sensitive data.
- Ensure data quality and security standards (NĐ13/ISO 27001).

---

## 🛠 Phase 1: Environment & Data Preparation

**Goal:** Set up the playground and generate sample patient data.

- [x] **Task 1.1: Environment Setup**
  - Create a new conda environment.
  - Install dependencies from `medviet-governance/requirements.txt`.
  - Download the spaCy Vietnamese model: `python -m spacy download vi_core_news_lg`.
- [ ] **Task 1.2: Data Generation**
  - Run `medviet-governance/scripts/generate_data.py`.
  - Verify `data/raw/patients_raw.csv` is created.
  - **Learning Point:** Identify PII columns (ho_ten, cccd, ngay_sinh, so_dien_thoai, email, dia_chi).

---

## 🛡 Phase 2: PII Detection & Anonymization

**Goal:** Automatically detect and mask/replace sensitive information.

- [ ] **Task 2.1: Custom Vietnamese Recognizers**
  - Implement `src/pii/detector.py`.
  - Add regex for VN CCCD (12 digits) and VN Phone (0[3|5|7|8|9]xxxxxxxx).
  - Configure spaCy NLP engine with `vi_core_news_lg`.
- [ ] **Task 2.2: Anonymization Pipeline**
  - Implement `src/pii/anonymizer.py`.
  - Define strategies: `mask`, `replace` (using Faker), `hash` (SHA-256).
  - Implement `anonymize_dataframe` to process PII columns.
- [ ] **Task 2.3: Verification**
  - Run `pytest tests/test_pii.py`.
  - Ensure detection rate is > 95%.

---

## 🔑 Phase 3: RBAC with Casbin & FastAPI

**Goal:** Control who can see what data based on their role.

- [ ] **Task 3.1: Policy Definition**
  - Complete `src/access/policy.csv` and `src/access/model.conf`.
  - Define roles: `admin`, `ml_engineer`, `data_analyst`, `intern`.
- [ ] **Task 3.2: RBAC Logic**
  - Implement `src/access/rbac.py` using Casbin.
  - Create a decorator `require_permission`.
- [ ] **Task 3.3: API Implementation**
  - Complete `src/api/main.py`.
  - Implement endpoints with different permission requirements.
- [ ] **Task 3.4: Verification**
  - Test endpoints using `curl` with different Bearer tokens.

---

## 🔐 Phase 4: Encryption (Envelope Pattern)

**Goal:** Secure data using Advanced Encryption Standard (AES) and Envelope Encryption.

- [ ] **Task 4.1: Vault Implementation**
  - Complete `src/encryption/vault.py`.
  - Implement KEK (Key Encryption Key) and DEK (Data Encryption Key) logic.
  - Implement `encrypt_data` and `decrypt_data` using AES-GCM.
- [ ] **Task 4.2: Column Encryption**
  - Implement `encrypt_column` to secure specific DataFrame columns.
- [ ] **Task 4.3: Verification**
  - Run the round-trip test in a Python shell to ensure data can be decrypted.

---

## 📈 Phase 5: Data Quality Validation

**Goal:** Ensure the anonymized data is still valid for model training.

- [ ] **Task 5.1: Expectation Suite**
  - Implement `src/quality/validation.py` using Great Expectations.
  - Add checks for nulls, CCCD length, test result ranges, etc.
- [ ] **Task 5.2: Validation Pipeline**
  - Run validation on anonymized data and report failures.

---

## 🔍 Phase 6: Security Scanning

**Goal:** Final audit for secrets and vulnerabilities.

- [ ] **Task 6.1: Secret Scanning**
  - Setup `git-secrets`.
  - Scan for accidental leaks of PII or keys.
- [ ] **Task 6.2: Static Analysis**
  - Run `bandit -r src/` to find security issues in the code.

---

## ✅ Final Review

- [ ] Check all compliance checkboxes in `medviet-governance/compliance_checklist.md`.
- [ ] Ensure all tests pass.
