### Documentation  
- [eMERGE Documentation](https://phekb.org/phenotype/240)  
- [Code Set](https://docs.google.com/spreadsheets/d/1ufcJQc5D6Gs9i9kuPbavRUYxM2h0hDT1aW0RxHkNLNc/edit#gid=2122319888)
- [GitHub Issue #13](https://github.com/callahantiff/PheKnowVec/issues/13)
______

_See the [SQL query](https://github.com/callahantiff/PheKnowVec/wiki/Sleep-Apnea/#sql-query) to identify the cohort below and note that the mapping between the bolded words at the beginning of each of the case and control criteria and the named query chunks_

### Cohort Criteria
**Case Criteria:**  
- Presence of >1 specific sleep apnea codes ([ICD9 codes](https://docs.google.com/spreadsheets/d/1ufcJQc5D6Gs9i9kuPbavRUYxM2h0hDT1aW0RxHkNLNc/edit#gid=2122319888&range=2:5) - criteria # 1)

> "The computable phenotype can be cross-referenced against the following to increase specificity: AHI (sleep lab report) >= 5 or HCPCS code E0601 (CPAP) or E0470 or E0471 (BIPAP) or A7034 (CPAP mask) or HCPCS A9270 or E)486 (Mandibular devices) or CPT 95811 (CPAP titration) or CPT 95811 (Split night CPAP titration)" [Phenotype Definition](https://phekb.org/phenotype/240).

   [**GitHub issue #13:**](https://github.com/callahantiff/PheKnowVec/issues/13) - _"Do not use CPT codes in cohort selection, instead use them for performing a sensitivity analysis looking at requiring the HCPCS codes with the goal of improving the phenotype for subsequent users"_

<br>

**Control Criteria:**   
- No control group defined
______

### Covariates  
- No provided covariates 

______

### SQL Query
```sql
WITH dx_case_inclusion_criteria_1 AS (
  SELECT co.person_id, cohort.standard_code_set AS code_set
    FROM 
     {database}.condition_occurrence co, 
     {database}.SLEEPAPNEA_COHORT_VARS cohort 
   WHERE co.condition_concept_id = CAST(cohort.standard_concept_id AS int64) 
     AND cohort.phenotype_definition_number = 1 
     AND cohort.standard_code_set = {code_set_group} 
   GROUP BY
      co.person_id, code_set
   HAVING
     COUNT(DISTINCT co.condition_concept_id) > 1
)
  
SELECT person_id, code_set, 'SLEEPAPNEA_CASE_TYPE1' AS cohort_type FROM (
  SELECT * FROM dx_case_inclusion_criteria_1)
;
```
This query can can also be accessed via a GitHub Gist [here](https://gist.github.com/callahantiff/6efbf01a6087f088e9e1eaa0ca69430c)