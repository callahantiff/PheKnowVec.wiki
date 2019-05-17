### Documentation  
- [eMERGE Documentation](https://phekb.org/phenotype/14)  
  - 📄 [EMERGE_supplementary_project_hypothyroidism_definition_09_12_21b.doc](https://phekb.org/sites/phenotype/files/EMERGE_supplementary_project_hypothyroidism_definition_09_12_21b.doc) _(Downloaded: 03/19/19)_
- [Code Set](https://docs.google.com/spreadsheets/d/1ufcJQc5D6Gs9i9kuPbavRUYxM2h0hDT1aW0RxHkNLNc/edit#gid=910431339)
- [GitHub Issue #18](https://github.com/callahantiff/PheKnowVec/issues/18)
______

### Cohort Criteria
**Case Criteria:**  
- Presence of hypothyroidism ([ICD9 code](https://docs.google.com/spreadsheets/d/1ufcJQc5D6Gs9i9kuPbavRUYxM2h0hDT1aW0RxHkNLNc/edit#gid=910431339&range=2:8)) **OR** Abnormal TSH (>5.0) or FT4 (<0.5) lab results ([string search of labs](https://docs.google.com/spreadsheets/d/1ufcJQc5D6Gs9i9kuPbavRUYxM2h0hDT1aW0RxHkNLNc/edit#gid=910431339&range=20:25))
- Require >2 instances of either medication ([string search of medications](https://docs.google.com/spreadsheets/d/1ufcJQc5D6Gs9i9kuPbavRUYxM2h0hDT1aW0RxHkNLNc/edit#gid=910431339&range=9:19)) or lab ([string search of labs](https://docs.google.com/spreadsheets/d/1ufcJQc5D6Gs9i9kuPbavRUYxM2h0hDT1aW0RxHkNLNc/edit#gid=910431339&range=26:43)), or combination of both, with >3 months between the first and last instance of medication or lab
- NOT presence of secondary causes of hypothyroidism ([ICD9 code](https://docs.google.com/spreadsheets/d/1ufcJQc5D6Gs9i9kuPbavRUYxM2h0hDT1aW0RxHkNLNc/edit#gid=910431339&range=87:90))
- NOT presence of other thyroid diseases ([IC9 codes](https://docs.google.com/spreadsheets/d/1ufcJQc5D6Gs9i9kuPbavRUYxM2h0hDT1aW0RxHkNLNc/edit#gid=910431339&range=44:57), [string search of conditions](https://docs.google.com/spreadsheets/d/1ufcJQc5D6Gs9i9kuPbavRUYxM2h0hDT1aW0RxHkNLNc/edit#gid=910431339&range=91:99))
- NOT presence of recent pregnancy TSH/FT4, which means any pregnancy billing code or lab test if all case definition codes, labs, or medications fall within 6 months before pregnancy to one 1 year after pregnancy ([ICD9 code](https://docs.google.com/spreadsheets/d/1ufcJQc5D6Gs9i9kuPbavRUYxM2h0hDT1aW0RxHkNLNc/edit#gid=910431339&range=58:86))
- NOT presence of abnormally high b-HCG in urine or serum ([string search of medications](https://docs.google.com/spreadsheets/d/1ufcJQc5D6Gs9i9kuPbavRUYxM2h0hDT1aW0RxHkNLNc/edit#gid=910431339&range=151:156))
- NOT presence of recent contrast exposure -  all abnormal lab or medication instances within 6 weeks of a contrast study ([string search of medications](https://docs.google.com/spreadsheets/d/1ufcJQc5D6Gs9i9kuPbavRUYxM2h0hDT1aW0RxHkNLNc/edit#gid=910431339&range=117:133);[string search of labs](https://docs.google.com/spreadsheets/d/1ufcJQc5D6Gs9i9kuPbavRUYxM2h0hDT1aW0RxHkNLNc/edit#gid=910431339&range=134:150))
- NOT presence of ANY radiation therapy codes that proceeds hypothyroidism dx ([CPT code](https://docs.google.com/spreadsheets/d/1ufcJQc5D6Gs9i9kuPbavRUYxM2h0hDT1aW0RxHkNLNc/edit#gid=910431339&range=157:217))
- NOT presence of ANY Thyroidectomy codes ([CPT code](https://docs.google.com/spreadsheets/d/1ufcJQc5D6Gs9i9kuPbavRUYxM2h0hDT1aW0RxHkNLNc/edit#gid=910431339&range=218:231))
- NOT presence of ANY thyroid-altering medications ([string search of medications](https://docs.google.com/spreadsheets/d/1ufcJQc5D6Gs9i9kuPbavRUYxM2h0hDT1aW0RxHkNLNc/edit#gid=910431339&range=100:116))

<br>

**Control Criteria:**   
- Have a normal TSH (0.5 – 5) and normal FT4 (0.5-1.2; if checked) ([string search of labs](https://docs.google.com/spreadsheets/d/1ufcJQc5D6Gs9i9kuPbavRUYxM2h0hDT1aW0RxHkNLNc/edit#gid=910431339&range=232:237))
- Presence of >2 past medical history sections and medication lists; could substitute two non-acute clinic visits or annual physical
  - use "Ambulatory visit"
- NOT presence of ANY billing codes for hypothyroidism ([ICD9 code](https://docs.google.com/spreadsheets/d/1ufcJQc5D6Gs9i9kuPbavRUYxM2h0hDT1aW0RxHkNLNc/edit#gid=910431339&range=238:244))
- NOT presence of ANY evidence of thyroid replacement medications ([string search of medications](https://docs.google.com/spreadsheets/d/1ufcJQc5D6Gs9i9kuPbavRUYxM2h0hDT1aW0RxHkNLNc/edit#gid=910431339&range=316:332))
- NOT presence of ANY cause of hypothyroidism or hyperthyroidism (string search of:
[conditions](https://docs.google.com/spreadsheets/d/1ufcJQc5D6Gs9i9kuPbavRUYxM2h0hDT1aW0RxHkNLNc/edit#gid=910431339&range=303:304); [medications](https://docs.google.com/spreadsheets/d/1ufcJQc5D6Gs9i9kuPbavRUYxM2h0hDT1aW0RxHkNLNc/edit#gid=910431339&range=314:315); [labs](https://docs.google.com/spreadsheets/d/1ufcJQc5D6Gs9i9kuPbavRUYxM2h0hDT1aW0RxHkNLNc/edit#gid=910431339&range=333:334); [procedures](https://docs.google.com/spreadsheets/d/1ufcJQc5D6Gs9i9kuPbavRUYxM2h0hDT1aW0RxHkNLNc/edit#gid=910431339&range=413:414); [observations](https://docs.google.com/spreadsheets/d/1ufcJQc5D6Gs9i9kuPbavRUYxM2h0hDT1aW0RxHkNLNc/edit#gid=910431339&range=335:336))
- NOT presence of ANY radiation therapy codes that proceeds hypothyroidism dx ([CPT code](https://docs.google.com/spreadsheets/d/1ufcJQc5D6Gs9i9kuPbavRUYxM2h0hDT1aW0RxHkNLNc/edit#gid=910431339&range=337:397))
- NOT presence of ANY thyroidectomy codes ([CPT code](https://docs.google.com/spreadsheets/d/1ufcJQc5D6Gs9i9kuPbavRUYxM2h0hDT1aW0RxHkNLNc/edit#gid=910431339&range=398:412))
- NOT presence of other thyroid diseases ([IC9 codes](https://docs.google.com/spreadsheets/d/1ufcJQc5D6Gs9i9kuPbavRUYxM2h0hDT1aW0RxHkNLNc/edit#gid=910431339&range=245:302), [string search of conditions](https://docs.google.com/spreadsheets/d/1ufcJQc5D6Gs9i9kuPbavRUYxM2h0hDT1aW0RxHkNLNc/edit#gid=910431339&range=305:313))
- NOT presence of ANY thyroid-altering medications ([string search of medications](https://docs.google.com/spreadsheets/d/1ufcJQc5D6Gs9i9kuPbavRUYxM2h0hDT1aW0RxHkNLNc/edit#gid=910431339&range=316:332))
______

### Covariates  
- Demographics
    - Sex of the participant 
    - Race of the participant  
    - Ethnicity of the participant  
    - Year of birth
    - Age at first hypothyroidism indication
    - Age when clinical event recorded in record (medication)
    - Subject's weight at enrollment
    - Subject's height at enrollment
    - Subject's BMI over time