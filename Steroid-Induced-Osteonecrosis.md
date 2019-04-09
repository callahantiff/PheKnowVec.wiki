### Documentation  
- [eMERGE Documentation](https://phekb.org/phenotype/155)  
  - 📄 [Steroid ON phenotype definition_Jan_10_2013.docx](https://phekb.org/sites/phenotype/files/Steroid%20ON%20phenotype%20definition_Jan_10_2013.docx) _(Downloaded: 03/21/19)_
- [Code Set](https://docs.google.com/spreadsheets/d/1ufcJQc5D6Gs9i9kuPbavRUYxM2h0hDT1aW0RxHkNLNc/edit#gid=840834273)
- [GitHub Issue #12](https://github.com/callahantiff/PheKnowVec/issues/12)
______

### Cohort Criteria
**Case Criteria:**  
- Presence of ANY corticosteroid (no minimum dose IV, IM or PO ≥ 14 days cumulative) (medication string)
- NOT presence of Alcohol Abuse (ICD9 code, condition string)
- NOT presence of Sickle Cell (ICD9 code, condition string)
- NOT presence of Gaucher (ICD9 code, condition string)
- NOT presence of Legge-Calve-Perthes (ICD9 code)
- NOT HIV+ (Exclude if value ≠ “undetectable” or is NULL) (ICD9 code, lab codes, medication string) 
- NOT presence of Organ Transplant (ICD9 code, CPT code, condition string)
- NOT presence of specific keywords related to comorbidities (all domains string, except medication)
- Presence of aseptic necrosis of bone (query window from steroid initiation to termination + 1 yr) (ICD9 code)
_OR_
- Presence of specific keywords suggestive of osteonecrosis (all domains string, except medication)

<br>

**Control Criteria:**   
- Presence of ANY corticosteroid (no minimum dose IV, IM or PO ≥ 14 days cumulative) (medication string)
- NOT presence of bisphosphonates (medication string)
- NOT presence of Alcohol Abuse (ICD9 code, condition string)
- NOT presence of Sickle Cell (ICD9 code, condition string)
- NOT presence of Gaucher (ICD9 code, condition string)
- NOT presence of Legge-Calve-Perthes (ICD9 code)
- NOT HIV+ (Exclude if value ≠ “undetectable” or is NULL) (ICD9 code, lab codes, medication string) 
- NOT presence of Organ Transplant (ICD9 code, CPT code, condition string)
______

### Covariates  
- No covariates provided  