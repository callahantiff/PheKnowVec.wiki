### Documentation  
- [eMERGE Documentation](https://phekb.org/phenotype/236)  
  - 📄 [Appendicitis-algorithm-2016_5-5.pdf](https://phekb.org/sites/phenotype/files/appendicitis-algorithm-2016_5-5.pdf) _(Downloaded: 03/17/19)_
- [Code Set](https://docs.google.com/spreadsheets/d/1ufcJQc5D6Gs9i9kuPbavRUYxM2h0hDT1aW0RxHkNLNc/edit#gid=368505361)
- [GitHub Issue #22](https://github.com/callahantiff/PheKnowVec/issues/22)
______

_See the [SQL query](https://github.com/callahantiff/PheKnowVec/wiki/Appendicitis#sql-query) to identify the cohort below and note that the mapping between the bolded words at the beginning of each of the case and control criteria and the named query chunks_

### Cohort Criteria
**Case Criteria:**  
_<strike>CASE 1: Pathology report positive for appendicitis</strike>_ (We don’t have this data)

_CASE TYPE 2: No pathology report, treatment is systemic antibiotics_
- **dx_case_inclusion_criteria_1:** Presence of an appendicitis diagnosis ([ICD9 codes](https://docs.google.com/spreadsheets/d/1ufcJQc5D6Gs9i9kuPbavRUYxM2h0hDT1aW0RxHkNLNc/edit#gid=368505361&range=A2:J5) - criteria # 1)    
_AND_   
- Presence of systemic antibiotics (>2 days treatment, starting on encounter of appendicitis diagnosis) ([drug strings](https://docs.google.com/spreadsheets/d/1ufcJQc5D6Gs9i9kuPbavRUYxM2h0hDT1aW0RxHkNLNc/edit#gid=368505361&range=A12:J40) - criteria # 2)    
_AND_  
- NOT presence of an appendicitis comorbidity in same encounter as appendicitis diagnosis ([ICD9 codes](https://docs.google.com/spreadsheets/d/1ufcJQc5D6Gs9i9kuPbavRUYxM2h0hDT1aW0RxHkNLNc/edit#gid=368505361&range=A57:J88) - criteria # 3)   
_AND_   
- NOT presence of an interventional Radiology code ([CPT codes](https://docs.google.com/spreadsheets/d/1ufcJQc5D6Gs9i9kuPbavRUYxM2h0hDT1aW0RxHkNLNc/edit#gid=368505361&range=A89:J93) - criteria # 4)  

_CASE TYPE 2: No pathology report, treatment is interventional radiology_
- **dx_case_inclusion_criteria_1:** Presence of an appendicitis diagnosis ([ICD9 codes](https://docs.google.com/spreadsheets/d/1ufcJQc5D6Gs9i9kuPbavRUYxM2h0hDT1aW0RxHkNLNc/edit#gid=368505361&range=A2:J5) - criteria # 1)   
_AND_   
- Presence of an interventional Radiology code ([CPT codes](https://docs.google.com/spreadsheets/d/1ufcJQc5D6Gs9i9kuPbavRUYxM2h0hDT1aW0RxHkNLNc/edit#gid=368505361&range=A89:J93) - criteria # 5)   
_AND_   
- NOT presence of an appendicitis comorbidity in same encounter as appendicitis diagnosis ([ICD9 codes](https://docs.google.com/spreadsheets/d/1ufcJQc5D6Gs9i9kuPbavRUYxM2h0hDT1aW0RxHkNLNc/edit#gid=368505361&range=A57:J88) - criteria # 3)   
_AND_   
- NOT Presence of systemic antibiotics (>2 days treatment, starting on encounter of appendicitis diagnosis) ([drug strings](https://docs.google.com/spreadsheets/d/1ufcJQc5D6Gs9i9kuPbavRUYxM2h0hDT1aW0RxHkNLNc/edit#gid=368505361&range=A12:J40) - criteria # 6)

_CASE TYPE 3: Reported history of appendicitis/appendectomy, without history of incidental appendectomy_
- Presence of history of appendicitis reported ([condition strings](https://docs.google.com/spreadsheets/d/1ufcJQc5D6Gs9i9kuPbavRUYxM2h0hDT1aW0RxHkNLNc/edit#gid=368505361&range=A6:J8); [drug strings](https://docs.google.com/spreadsheets/d/1ufcJQc5D6Gs9i9kuPbavRUYxM2h0hDT1aW0RxHkNLNc/edit#gid=368505361&range=A9:J11);[measurement strings](https://docs.google.com/spreadsheets/d/1ufcJQc5D6Gs9i9kuPbavRUYxM2h0hDT1aW0RxHkNLNc/edit#gid=368505361&range=A41:J43); [observation strings](https://docs.google.com/spreadsheets/d/1ufcJQc5D6Gs9i9kuPbavRUYxM2h0hDT1aW0RxHkNLNc/edit#gid=368505361&range=A44:J46);[procedure strings](https://docs.google.com/spreadsheets/d/1ufcJQc5D6Gs9i9kuPbavRUYxM2h0hDT1aW0RxHkNLNc/edit#gid=368505361&range=A54:J56) - criteria # 7)  
_AND_    
- NOT presence of an incidental appendectomy ([CPT codes/ICD9 codes](https://docs.google.com/spreadsheets/d/1ufcJQc5D6Gs9i9kuPbavRUYxM2h0hDT1aW0RxHkNLNc/edit#gid=368505361&range=A89:J93) - criteria # 8)

<br>

**Control Criteria:**   
_CONTROL TYPE 1: Pediatric patients_
- NOT presence of history of appendicitis reported ([condition strings](https://docs.google.com/spreadsheets/d/1ufcJQc5D6Gs9i9kuPbavRUYxM2h0hDT1aW0RxHkNLNc/edit#gid=368505361&range=A115:J117); [drug strings](https://docs.google.com/spreadsheets/d/1ufcJQc5D6Gs9i9kuPbavRUYxM2h0hDT1aW0RxHkNLNc/edit#gid=368505361&range=A118:J120); [measurement strings](https://docs.google.com/spreadsheets/d/1ufcJQc5D6Gs9i9kuPbavRUYxM2h0hDT1aW0RxHkNLNc/edit#gid=368505361&range=A121:J123); [observation strings](https://docs.google.com/spreadsheets/d/1ufcJQc5D6Gs9i9kuPbavRUYxM2h0hDT1aW0RxHkNLNc/edit#gid=368505361&range=A124:J126); [procedure strings](https://docs.google.com/spreadsheets/d/1ufcJQc5D6Gs9i9kuPbavRUYxM2h0hDT1aW0RxHkNLNc/edit#gid=368505361&range=A127:J129) - criteria # 9)  
_AND_  
- NOT presence of exclusionary codes ([ICD9 codes](https://docs.google.com/spreadsheets/d/1ufcJQc5D6Gs9i9kuPbavRUYxM2h0hDT1aW0RxHkNLNc/edit#gid=368505361&range=A94:J114) - criteria # 10)

_CONTROL TYPE 2: Adult patients_
- Presence of at least 2 primary care/medical home visits between ages 20-40 years (inclusive)
  - Visit_occurrence (`visit_admitting_type`)
  - Outpatient Hospital
  - Other
  - Care_site
  - Ambulatory visit
  - Other 
   
_AND_   
- NOT presence of history of appendicitis reported ([condition strings](https://docs.google.com/spreadsheets/d/1ufcJQc5D6Gs9i9kuPbavRUYxM2h0hDT1aW0RxHkNLNc/edit#gid=368505361&range=A115:J117); [drug strings](https://docs.google.com/spreadsheets/d/1ufcJQc5D6Gs9i9kuPbavRUYxM2h0hDT1aW0RxHkNLNc/edit#gid=368505361&range=A118:J120); [measurement strings](https://docs.google.com/spreadsheets/d/1ufcJQc5D6Gs9i9kuPbavRUYxM2h0hDT1aW0RxHkNLNc/edit#gid=368505361&range=A121:J123); [observation strings](https://docs.google.com/spreadsheets/d/1ufcJQc5D6Gs9i9kuPbavRUYxM2h0hDT1aW0RxHkNLNc/edit#gid=368505361&range=A124:J126); [procedure strings](https://docs.google.com/spreadsheets/d/1ufcJQc5D6Gs9i9kuPbavRUYxM2h0hDT1aW0RxHkNLNc/edit#gid=368505361&range=A127:J129) - criteria # 9)  
_AND_  
- NOT presence of exclusionary codes ([ICD9 codes](https://docs.google.com/spreadsheets/d/1ufcJQc5D6Gs9i9kuPbavRUYxM2h0hDT1aW0RxHkNLNc/edit#gid=368505361&range=A94:J114) - criteria # 10)
______

### Covariates  
- History of Disease (ICD9, CPT)
  - CPT code used to record procedure such as appendectomy
    - 77261; 77285; 77417; 76003; 77002; 77003; 76360; 77012; 76393; 76942 
  - ICD 9 code used to record disease
    - 540; 047.19; 540.0; 540.1; 540.9
    - Age at first instance and each instance of ICD9 code  
- History of Disease (Medications)  
    - Cefotetan; Cefotan; Cefotaxime; Claforan; Mefotoxin; Piperacillin; Tazobactam; Zosyn; Ampicillin; Sulbactam; Unasyn; Ticarcillin; Clavulanate; Timentin; Cefepime; Maxipime; Gentamicin; Gentacidin; Garamycin; Meropenem; Merrem; Ertapenem; Invanz; Metronidazole; Flagyl; Clindamycin; Cleocin; Levofloxacin; Levaquin
    - Subject age in days at date associated with Systemic Antibiotics prescription
- Demographics
    - Sex of the participant 
    - Race of the participant  
    - Ethnicity of the participant  
    - Year of birth
    - Subject age in days at date of ANY in-person visit
- Features of Disease (CUIs) -- skipping; the requirement is only for clinical notes

______

### SQL Query
```sql

```
This query can can also be accessed via a GitHub Gist [here](https://gist.github.com/callahantiff/1fd107f364a3bf5b759519adf7cca8fe)