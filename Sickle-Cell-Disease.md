### Documentation  
- [eMERGE Documentation](https://phekb.org/phenotype/615)  
  - 📄[Computable Phenotype Description.pdf](https://phekb.org/sites/phenotype/files/Computable%20Phenotype%20Description.pdf) _(Downloaded: 03/21/19)_
- [Code Set](https://docs.google.com/spreadsheets/d/1ufcJQc5D6Gs9i9kuPbavRUYxM2h0hDT1aW0RxHkNLNc/edit#gid=285207213)
- [GitHub Issue #14](https://github.com/callahantiff/PheKnowVec/issues/14)
______

### Cohort Criteria
**Case Criteria:**  
- Presence of codes for sickle cell disease in the problem list, medical history, as a primary diagnosis at encounter, non-primary diagnosis at encounter, or as a discharge diagnosis ([ICD9 codes](https://docs.google.com/spreadsheets/d/1ufcJQc5D6Gs9i9kuPbavRUYxM2h0hDT1aW0RxHkNLNc/edit#gid=285207213&range=2:9) - criteria # 1)
- Presence of 2 outpatient visits >30 days apart or one hospitalization 
  - Other (visit_admitting_type)
  - Ambulatory visit (visit_admitting_type)
  - Hospice (visit_admitting_type)
  - Skilled nursing facility (visit_admitting_type)
  - Home/self care (visit_admitting_type)
  - Outpatient hospital (care site)
  - Urgent care facility (care site)
  - Emergency Room - Hospital (care site)
  - Other (care site)
  - Other Place of Service (care site)
- NOT greater presence of sickle cell trait diagnoses than qualifying sickle cell disease diagnoses ([ICD9 codes](https://docs.google.com/spreadsheets/d/1ufcJQc5D6Gs9i9kuPbavRUYxM2h0hDT1aW0RxHkNLNc/edit#gid=285207213&range=10:10) - criteria # 2)

<br>

**Control Criteria:**   
- No control group defined
______

### Covariates  
- No specified covariates