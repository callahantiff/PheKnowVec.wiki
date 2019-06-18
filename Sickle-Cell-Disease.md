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
  - Other (`admitting_source_concept_id = 44814649`)
  - Ambulatory visit (`admitting_source_concept_id = 44814672`)
  - Hospice (`admitting_source_concept_id = 8546`)
  - Skilled nursing facility (`admitting_source_concept_id = 8863`)
  - Home/self care (`admitting_source_concept_id = 44814675`)
  - Emergency Room - Hospital (`admitting_source_concept_id = 8870`)
  - Outpatient hospital (`place_of_service_concept_id = 8756`)
  - Urgent care facility (`place_of_service_concept_id = 8782`)
  - Other (`admitting_source_concept_id = 44814649`)
  - Other Place of Service (`place_of_service_concept_id = 8844`)
  - Inpatient Hospital (`place_of_service_concept_id = 8717`)
- NOT greater presence of sickle cell trait diagnoses than qualifying sickle cell disease diagnoses ([ICD9 codes](https://docs.google.com/spreadsheets/d/1ufcJQc5D6Gs9i9kuPbavRUYxM2h0hDT1aW0RxHkNLNc/edit#gid=285207213&range=10:10) - criteria # 2)

<br>

**Control Criteria:**   
- No control group defined
______

### Covariates  
- No specified covariates