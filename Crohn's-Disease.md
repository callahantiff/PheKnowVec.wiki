### Documentation  
- [eMERGE Documentation](https://phekb.org/phenotype/77)  
  - 📄 [Demonstration Project_phenotype criteria_Crohns_08_04_07_clean.docx](https://phekb.org/sites/phenotype/files/Demonstration%20Project_phenotype%20criteria_Crohns_08_04_07_clean.doc) _(Downloaded: 03/17/19)_
- [Code Set](https://docs.google.com/spreadsheets/d/1ufcJQc5D6Gs9i9kuPbavRUYxM2h0hDT1aW0RxHkNLNc/edit#gid=418841094)
- [GitHub Issue #20](https://github.com/callahantiff/PheKnowVec/issues/20)
______

### Cohort Criteria
**Case Criteria:**  
_CASE TYPE 1: Crohn’s and medications only_
- Presence of >2 occurrences of relevant diagnosis codes ([ICD9 code](https://docs.google.com/spreadsheets/d/1ufcJQc5D6Gs9i9kuPbavRUYxM2h0hDT1aW0RxHkNLNc/edit#gid=418841094&range=2:14))
- Presence of >1 medications ([medication string](https://docs.google.com/spreadsheets/d/1ufcJQc5D6Gs9i9kuPbavRUYxM2h0hDT1aW0RxHkNLNc/edit#gid=418841094&range=15:53))
- NOT presence of any ulcerative colitis diagnosis codes ([ICD9 code](https://docs.google.com/spreadsheets/d/1ufcJQc5D6Gs9i9kuPbavRUYxM2h0hDT1aW0RxHkNLNc/edit#gid=418841094&range=54:61))

_CASE TYPE 2: Crohn’s and medications with Ulcerative Colitis Diagnosis_
- Presence of >2 occurrences of relevant diagnosis codes ([ICD9 code](https://docs.google.com/spreadsheets/d/1ufcJQc5D6Gs9i9kuPbavRUYxM2h0hDT1aW0RxHkNLNc/edit#gid=418841094&range=2:14))
- Presence of >1 medications ([medication string](https://docs.google.com/spreadsheets/d/1ufcJQc5D6Gs9i9kuPbavRUYxM2h0hDT1aW0RxHkNLNc/edit#gid=418841094&range=15:53))
- Presence of >2 ulcerative colitis diagnosis codes ([ICD9 code](https://docs.google.com/spreadsheets/d/1ufcJQc5D6Gs9i9kuPbavRUYxM2h0hDT1aW0RxHkNLNc/edit#gid=418841094&range=9:14))

<br>

**Control Criteria:**   
- NOT presence of >2 occurrences of relevant codes ([ICD9 code](https://docs.google.com/spreadsheets/d/1ufcJQc5D6Gs9i9kuPbavRUYxM2h0hDT1aW0RxHkNLNc/edit#gid=418841094&range=62:66))
- NOT presence of >1 medications ([string search in medications](https://docs.google.com/spreadsheets/d/1ufcJQc5D6Gs9i9kuPbavRUYxM2h0hDT1aW0RxHkNLNc/edit#gid=418841094&range=324:362))
- NOT presence of >2 ulcerative colitis diagnosis codes ([ICD9 code](https://docs.google.com/spreadsheets/d/1ufcJQc5D6Gs9i9kuPbavRUYxM2h0hDT1aW0RxHkNLNc/edit#gid=418841094&range=67:75))
- NOT presence of ANY exclusionary diagnosis code ([ICD9 code](https://docs.google.com/spreadsheets/d/1ufcJQc5D6Gs9i9kuPbavRUYxM2h0hDT1aW0RxHkNLNc/edit#gid=418841094&range=76:116))
- NOT presence of ANY diagnosis keywords ([string search in conditions](https://docs.google.com/spreadsheets/d/1ufcJQc5D6Gs9i9kuPbavRUYxM2h0hDT1aW0RxHkNLNc/edit#gid=418841094&range=117:323))
______

### Covariates  
- None provided