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
- Presence of at least 1 relevant code in >1 in-person visits, on separate calendar days ([ICD9 codes](#icd9-codes))  
  - In-person visits (visit_admitting_source):
    - Ambulatory visit
    - Emergency Room - Hospital
    - Hospitals, General Acute Care Hospital
    - Skilled Nursing Facility
    - Hospice
- Presence of >1 prescriptions of ADHD-related medications (medication string)
- NOT presence of ANY exclusionary diagnosis codes (ICD9 code)

_CASE TYPE 2_
- Patient is 1460 days or older (age at earliest diagnosis of ADHD)
- Presence of at least 1 relevant code >2 in-person visits, on separate calendar days (ICD9 code)
  - In-person visits (visit_admitting_source):
    - Ambulatory visit
    - Emergency Room - Hospital
    - Hospitals, General Acute Care Hospital
    - Skilled Nursing Facility
    - Hospice
- NOT presence of ANY exclusionary diagnosis codes (ICD9 code)

<br>
                                                  	
**Control Criteria:**
- Patient is 1460 days or older (age at earliest diagnosis of ADHD)
- Presence of >2 visits in the last five years (of last day in record)
- NOT presence of >1 medication addressing psychiatric, neurological or related disorders (medication string)  
_and/or_
- NOT presence of >1 codes for psychiatric, neurological or related disorders (ICD9 code)  
_and/or_
- NOT presence of  includes >1 mentions of an ADHD or hyperkinesias (ICD9 code)

______

**[Table 1.](#icd9-codes)** ADHD Cases: Inclusionary ICD Codes 

ICD-9 Code | Diagnosis
-- | --
314 | Hyperkinetic syndrome of childhood
314.0 | Attention deficit disorder
314.01 | With hyperactivity
314.1 | Hyperkinesis with developmental delay, Developmental disorder of   hyperkinesis
314.2 | Hyperkinetic conduct disorder
314.8 | Other specified manifestations of hyperkinetic syndrome
314.9 | Unspecified hyperkinetic syndrome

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