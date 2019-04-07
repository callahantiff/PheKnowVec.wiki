### Documentation  
- [eMERGE Documentation](https://phekb.org/phenotype/14)  
  - 📄 [EMERGE_supplementary_project_hypothyroidism_definition_09_12_21b.doc](https://phekb.org/sites/phenotype/files/EMERGE_supplementary_project_hypothyroidism_definition_09_12_21b.doc) _(Downloaded: 03/19/19)_
- [Code Set](https://docs.google.com/spreadsheets/d/1ufcJQc5D6Gs9i9kuPbavRUYxM2h0hDT1aW0RxHkNLNc/edit#gid=910431339)
- [GitHub Issue #18](https://github.com/callahantiff/PheKnowVec/issues/18)
______

### Cohort Criteria
**Case Criteria:**  
- Presence of hypothyroidism OR Abnormal TSH (>5.0) or FT4 (<0.5) lab results (ICD9 code, lab code)
- Presence of thyroid replacement medications (medication string)
- Require >2 instances of either medication or lab (or combination of both) with >3 months between the first and last instance of medication or lab
- NOT presence of secondary causes of hypothyroidism (ICD9 code)
- NOT presence of other thyroid diseases (IC9 codes, condition string)
- NOT presence of recent pregnancy TSH/FT4, which means any pregnancy billing code or lab test if all case definition codes, labs, or medications fall within 6 months before pregnancy to one 1 year after pregnancy (labs string, ICD9 code, medication string)
  - NOT presence of abnormally high b-HCG in urine or serum
- NOT presence of recent contrast exposure (all abnormal lab or medication instances within 6 weeks of a contrast study) (labs or medication keyword)
- NOT presence of ANY radiation therapy codes that proceeds hypothyroidism dx (CPT code)
- NOT presence of ANY Thyroidectomy codes (CPT code)
- NOT presence of ANY thyroid-altering medications (medication string)

<br>

**Control Criteria:**   
- Have a normal TSH (0.5 – 5) and normal FT4 (0.5-1.2; if checked) (lab code)
- Presence of >2 past medical history sections and medication lists (could substitute two non-acute clinic visits or annual physical)
  - use "Ambulatory visit"
- NOT presence of ANY billing codes for hypothyroidism (ICD9 code)
- NOT presence of ANY evidence of thyroid replacement medications (medication string)
- NOT presence of ANY cause of hypothyroidism or hyperthyroidism (all domains string)
- NOT presence of ANY radiation therapy codes that proceeds hypothyroidism dx (CPT code)
- NOT presence of ANY thyroidectomy codes (CPT code)
- NOT presence of other thyroid diseases (IC9 codes, condition string)
- NOT presence of ANY thyroid-altering medications (medication string)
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