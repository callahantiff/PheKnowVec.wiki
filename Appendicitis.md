## Appendicitis
______
### Documentation  
- [eMERGE Documentation](https://phekb.org/phenotype/236) -- appendicitis-algorithm-2016_5-5.pdf (Downloaded: 03/17/19)
- [Code set - Spreadsheet - Tab 3](https://docs.google.com/spreadsheets/d/1ufcJQc5D6Gs9i9kuPbavRUYxM2h0hDT1aW0RxHkNLNc/edit#gid=368505361)
- [GitHub Issue #22](https://github.com/callahantiff/PheKnowVec/issues/22)
______

### Cohort Criteria
**Case Criteria:**  
_CASE 1: Pathology report positive for appendicitis_ (We don’t have this data)

_CASE TYPE 2: No pathology report, treatment is systemic antibiotics_
- Presence of an appendicitis diagnosis (ICD9 code)
- Presence of systemic antibiotics (>2 days treatment, starting on encounter of appendicitis diagnosis) (medication string)
- NOT presence of an appendicitis comorbidity in same encounter as appendicitis diagnosis (ICD9 code)
- NOT presence of an interventional Radiology code (CPT code)

_CASE TYPE 2: No pathology report, treatment is interventional radiology_
- Presence of an appendicitis diagnosis (ICD9 code)
- Presence of an interventional Radiology code (CPT code)
- NOT presence of an appendicitis comorbidity in same encounter as appendicitis diagnosis (ICD9 code)
- NOT Presence of systemic antibiotics (>2 days treatment, starting on encounter of appendicitis diagnosis) (medication string)

_CASE TYPE 3: Reported history of appendicitis/appendectomy, without history of incidental appendectomy_
- Presence of history of appendicitis reported (observation string)
- NOT presence of an incidental appendectomy (CPT code/ICD9 code)

<br>

**Control Criteria:**   
_CONTROL TYPE 1: Pediatric patients_
- NOT presence of history of appendicitis reported (observation string)
- NOT presence of an appendicitis diagnosis (ICD9 code)
- NOT presence of exclusionary codes (ICD9 code)

_CONTROL TYPE 2: Adult patients_
- Presence of at least 2 primary care/medical home visits between ages 20-40 years (inclusive)
  - Visit_occurrence (visit_admitting_type)
  - Outpatient Hospital
  - Other
  - Care_site
  - Ambulatory visit
  - Other
- Other place of service
- NOT presence of history of appendicitis reported (observation string)
- NOT presence of an appendicitis diagnosis (ICD9 code)
- NOT presence of exclusionary codes (ICD9 code)