### Documentation  
- [eMERGE Documentation](https://phekb.org/phenotype/179)   
  - 📄 [ADHD algorithm.docx](https://phekb.org/sites/phenotype/files/ADHD%20algorithm.docx) _(Downloaded: 03/14/19)_
- [Code Set](https://docs.google.com/spreadsheets/d/1ufcJQc5D6Gs9i9kuPbavRUYxM2h0hDT1aW0RxHkNLNc/edit#gid=0)
- [GitHub Issue #21](https://github.com/callahantiff/PheKnowVec/issues/21)
______

### Cohort Criteria
**Case Criteria:**  
_CASE TYPE 1_
- Patient is 1460 days or older (age at earliest diagnosis of ADHD)
- Presence of at least 1 relevant code in >1 in-person visits, on separate calendar days ([ICD9 codes](https://docs.google.com/spreadsheets/d/1ufcJQc5D6Gs9i9kuPbavRUYxM2h0hDT1aW0RxHkNLNc/edit#gid=0&range=A2:J9) - criteria # 1)  
  - In-person visits (`visit_admitting_source_concept_id`):
    - Ambulatory visit (`44814672`)
    - Emergency Room - Hospital (`8870`)
    - Hospitals, General Acute Care Hospital (`38004279`)
    - Skilled Nursing Facility (`8863`)
    - Hospice (`8546`)
- Presence of >=1 prescriptions of ADHD-related medications ([drug strings](https://docs.google.com/spreadsheets/d/1ufcJQc5D6Gs9i9kuPbavRUYxM2h0hDT1aW0RxHkNLNc/edit#gid=0&range=A10:J140) - criteria # 2)
- NOT presence of ANY exclusionary diagnosis codes ([ICD9 codes](https://docs.google.com/spreadsheets/d/1ufcJQc5D6Gs9i9kuPbavRUYxM2h0hDT1aW0RxHkNLNc/edit#gid=0&range=A141:J640) - criteria # 3)

_CASE TYPE 2_
- Patient is 1460 days or older (age at earliest diagnosis of ADHD)
- Presence of at least 1 relevant code >2 in-person visits, on separate calendar days ([ICD9 codes](https://docs.google.com/spreadsheets/d/1ufcJQc5D6Gs9i9kuPbavRUYxM2h0hDT1aW0RxHkNLNc/edit#gid=0&range=A2:J9) - criteria # 1)
  - In-person visits (`visit_admitting_source_concept_id`):
    - Ambulatory visit (`44814672`)
    - Emergency Room - Hospital (`8870`)
    - Hospitals, General Acute Care Hospital (`38004279`)
    - Skilled Nursing Facility (`8863`)
    - Hospice (`8546`)
- NOT presence of ANY exclusionary diagnosis codes ([ICD9 codes](https://docs.google.com/spreadsheets/d/1ufcJQc5D6Gs9i9kuPbavRUYxM2h0hDT1aW0RxHkNLNc/edit#gid=0&range=A141:J640) - criteria # 3)

<br>
                                                  	
**Control Criteria:**
- Patient is 1460 days or older (age at earliest diagnosis)
- Presence of ANY visits in the last five years (of last day in record -- latest `visit_end_date` in EHR)
- NOT presence of ANY medication addressing psychiatric, neurological or related disorders ([drug strings](https://docs.google.com/spreadsheets/d/1ufcJQc5D6Gs9i9kuPbavRUYxM2h0hDT1aW0RxHkNLNc/edit#gid=0&range=A2034:J2151) - criteria # 4)  
_AND/OR_
- NOT presence of ANY codes addressing psychiatric, neurological or related disorders ([ICD9 codes](https://docs.google.com/spreadsheets/d/1ufcJQc5D6Gs9i9kuPbavRUYxM2h0hDT1aW0RxHkNLNc/edit#gid=0&range=A641:J2025) - criteria # 5)
- NOT presence of ANY ADHD or hyperkinesias codes ([ICD9 codes](https://docs.google.com/spreadsheets/d/1ufcJQc5D6Gs9i9kuPbavRUYxM2h0hDT1aW0RxHkNLNc/edit#gid=0&range=2026:2033) - criteria # 6)

______
### Covariates  
- Demographics
  - Age at each medication and visit
  - Gender
  - Ethnicity
  - Race
  - Birth month
- Subject age in days at date associated with diagnosis code for ADHD
- Subject age in days at date associated with ADHD prescription
- Subject age in days at date associated with diagnosis code for any other psychiatric condition
- Subject age in days at date of ANY in-person visit