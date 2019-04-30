### Documentation  
- [eMERGE Documentation](https://phekb.org/phenotype/236)  
  - 📄 [Appendicitis-algorithm-2016_5-5.pdf](https://phekb.org/sites/phenotype/files/appendicitis-algorithm-2016_5-5.pdf) _(Downloaded: 03/17/19)_
- [Code Set](https://docs.google.com/spreadsheets/d/1ufcJQc5D6Gs9i9kuPbavRUYxM2h0hDT1aW0RxHkNLNc/edit#gid=368505361)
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
- Presence of history of appendicitis reported (observation string) -- NO OCCURRENCES IN DATABASES
- NOT presence of an incidental appendectomy (CPT code/ICD9 code)

<br>

**Control Criteria:**   
_CONTROL TYPE 1: Pediatric patients_
- NOT presence of history of appendicitis reported (observation string) -- NO OCCURRENCES IN DATABASES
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
- NOT presence of history of appendicitis reported (observation string) -- NO OCCURRENCES IN DATABASES
- NOT presence of an appendicitis diagnosis (ICD9 code)
- NOT presence of exclusionary codes (ICD9 code)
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