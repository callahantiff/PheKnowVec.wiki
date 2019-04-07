### Documentation  
- [eMERGE Documentation](https://phekb.org/phenotype/77)  
  - 📄 [Demonstration Project_phenotype criteria_Crohns_08_04_07_clean.docx](https://phekb.org/sites/phenotype/files/Demonstration%20Project_phenotype%20criteria_Crohns_08_04_07_clean.doc) _(Downloaded: 03/17/19)_
- [Code Set](https://docs.google.com/spreadsheets/d/1ufcJQc5D6Gs9i9kuPbavRUYxM2h0hDT1aW0RxHkNLNc/edit#gid=418841094)
- [GitHub Issue #20](https://github.com/callahantiff/PheKnowVec/issues/20)
______

### Cohort Criteria
**Case Criteria:**  
_CASE TYPE 1: Crohn’s and medications only_
- Presence of >2 occurrences of relevant diagnosis codes (ICD9 code)
- Presence of >1 medications (medication string)
- NOT presence of any ulcerative colitis diagnosis codes (ICD9 code)

_CASE TYPE 2: Crohn’s and medications with Ulcerative Colitis Diagnosis_
- Presence of >2 occurrences of relevant diagnosis codes (ICD9 code)
- Presence of >1 medications (medication string)
- Presence of >2 ulcerative colitis diagnosis codes (ICD9 code)

<br>

**Control Criteria:**   
- NOT presence of >2 occurrences of relevant codes (ICD9 code)
- NOT presence of >1 medications (medication string)
- NOT presence of >2 ulcerative colitis diagnosis codes (ICD9 code)
- NOT presence of ANY exclusionary diagnosis code (ICD9 code)
- NOT presence of ANY diagnosis keywords (condition keyword)
______

### Covariates  
- None provided