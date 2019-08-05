### Documentation  
- [eMERGE Documentation](https://phekb.org/phenotype/615)  
  - 📄[Computable Phenotype Description.pdf](https://phekb.org/sites/phenotype/files/Computable%20Phenotype%20Description.pdf) _(Downloaded: 03/21/19)_
- [Code Set](https://docs.google.com/spreadsheets/d/1ufcJQc5D6Gs9i9kuPbavRUYxM2h0hDT1aW0RxHkNLNc/edit#gid=285207213)
- [GitHub Issue #14](https://github.com/callahantiff/PheKnowVec/issues/14)
______

_See the [SQL query](https://github.com/callahantiff/PheKnowVec/wiki/Sickle-Cell-Disease/#sql-query) to identify the cohort below and note that the mapping between the bolded words at the beginning of each of the case criteria and the named query chunks_

### Cohort Criteria
**Case Criteria:**  
- **dx_case_inclusion_criteria_1:** Presence of codes for sickle cell disease in the problem list, medical history, as a primary diagnosis at encounter, non-primary diagnosis at encounter, or as a discharge diagnosis ([ICD9 codes](https://docs.google.com/spreadsheets/d/1ufcJQc5D6Gs9i9kuPbavRUYxM2h0hDT1aW0RxHkNLNc/edit#gid=285207213&range=2:9) - criteria # 1) ON <u>2 outpatient visits >30 days apart or one hospitalization</u>   
  - Other (`admitting_source_concept_id = 44814649`)
  - Ambulatory visit (`admitting_source_concept_id = 44814672`)
  - Hospice (`admitting_source_concept_id = 8546`)
  - Skilled nursing facility (`admitting_source_concept_id = 8863`)
  - Home/self care (`admitting_source_concept_id = 44814675`)
  - Outpatient hospital (`place_of_service_concept_id = 8756`)
  - Urgent care facility (`place_of_service_concept_id = 8782`)
  - Other Place of Service (`place_of_service_concept_id = 8844`)    
- **dx_case_inclusion_criteria_2:** Presence of codes for sickle cell disease in the problem list, medical history, as a primary diagnosis at encounter, non-primary diagnosis at encounter, or as a discharge diagnosis ([ICD9 codes](https://docs.google.com/spreadsheets/d/1ufcJQc5D6Gs9i9kuPbavRUYxM2h0hDT1aW0RxHkNLNc/edit#gid=285207213&range=2:9) - criteria # 1) ON <u>1 hospitalization</u>   
  - Emergency Room - Hospital (`admitting_source_concept_id = 8870`)
  - Inpatient Hospital (`place_of_service_concept_id = 8717`)    
- **dx_case_exclusion_criteria_1:** NOT greater presence of sickle cell trait diagnoses than qualifying sickle cell disease diagnoses ([ICD9 codes](https://docs.google.com/spreadsheets/d/1ufcJQc5D6Gs9i9kuPbavRUYxM2h0hDT1aW0RxHkNLNc/edit#gid=285207213&range=10:10) - criteria # 2)

<br>

**Control Criteria:**   
- No control group defined

<br> 

*** 
**Cohort Logic Table**  

COHORT | CHUNK | LOGICAL OPERATOR   
 -- | :--: | :--: 
CASE | dx_case_inclusion_criteria_1 | OR
CASE | dx_case_inclusion_criteria_2 | AND
CASE | dx_case_exclusion_criteria_1 | --- 
______

### Covariates  
- No specified covariates

______

### SQL Query
```sql

WITH dx_case_inclusion_criteria_1 AS (
  SELECT person_id, code_set
  FROM
    (SELECT v.person_id,
      v.visit_occurrence_id,
      v.visit_start_datetime,
      LAG(visit_start_datetime) OVER (PARTITION BY v.person_id ORDER BY v.person_id, visit_start_datetime) as lag,
      cohort.standard_code_set AS code_set
     FROM 
      {database}.visit_occurrence v,
      {database}.condition_occurrence co, 
      {database}.SICKLECELLDISEASE_COHORT_VARS cohort 
    WHERE co.visit_occurrence_id = v.visit_occurrence_id  
      AND co.condition_concept_id = CAST(cohort.standard_concept_id AS int64) 
      AND (v.visit_occurrence_id IN (SELECT visit_occurrence_id
                                    FROM {database}.visit_occurrence
                                    WHERE visit_concept_id IN (9201, 9203)
                                    GROUP BY visit_occurrence_id
                                    HAVING COUNT(DISTINCT visit_occurrence_id) >= 2)
          OR v.visit_occurrence_id IN (SELECT visit_occurrence_id
                                    FROM {database}.visit_occurrence
                                    WHERE visit_concept_id IN (9202)
                                    GROUP BY visit_occurrence_id
                                    HAVING COUNT(DISTINCT visit_occurrence_id) >= 1))
      AND cohort.phenotype_definition_number = 1
      AND cohort.standard_code_set = {code_set_group}
    GROUP BY
      v.person_id, v.visit_occurrence_id, v.visit_start_datetime, code_set
    HAVING
      COUNT(DISTINCT co.condition_concept_id) >= 1)
  WHERE
    DATETIME_DIFF(DATETIME(visit_start_datetime), DATETIME(lag), DAY) >= 30
    AND lag is not NULL
  GROUP BY person_id, code_set),

dx_case_inclusion_criteria_2 AS (
  SELECT v.person_id, cohort.standard_code_set AS code_set
  FROM 
    {database}.visit_occurrence v,
    {database}.condition_occurrence co, 
    {database}.SICKLECELLDISEASE_COHORT_VARS cohort 
  WHERE 
        co.visit_occurrence_id = v.visit_occurrence_id 
    AND co.condition_concept_id = CAST(cohort.standard_concept_id AS int64) 
    AND v.visit_concept_id IN (9202)
    AND cohort.phenotype_definition_number = 1
    AND cohort.standard_code_set = {code_set_group}
  GROUP BY 
    v.person_id, code_set
  HAVING 
    COUNT(v.visit_concept_id) >= 1
    AND COUNT(DISTINCT co.condition_concept_id) >= 1
),

dx_case_exclusion_criteria_1 AS (
  SELECT v.person_id, cohort.standard_code_set AS code_set
  FROM 
    {database}.visit_occurrence v,
    {database}.care_site c, 
    {database}.condition_occurrence co, 
    {database}.SICKLECELLDISEASE_COHORT_VARS cohort 
  JOIN
    (SELECT DISTINCT v.person_id, COUNT(DISTINCT co.condition_concept_id) AS trait_count, cohort.standard_code_set AS code_set
     FROM 
      {database}.visit_occurrence v,
      {database}.care_site c, 
      {database}.condition_occurrence co, 
      {database}.SICKLECELLDISEASE_COHORT_VARS cohort 
     WHERE co.visit_occurrence_id = v.visit_occurrence_id 
      AND co.condition_concept_id = CAST(cohort.standard_concept_id AS int64) 
      AND cohort.phenotype_definition_number = 2 
      AND cohort.standard_code_set = {code_set_group}
     GROUP BY 
      v.person_id, code_set) b
    ON v.person_id = b.person_id
   WHERE co.visit_occurrence_id = v.visit_occurrence_id 
    AND co.condition_concept_id = CAST(cohort.standard_concept_id AS int64) 
    AND cohort.phenotype_definition_number = 1 
  GROUP BY 
    v.person_id, code_set, b.trait_count
  HAVING
    COUNT(DISTINCT co.condition_concept_id) > b.trait_count
)
  
SELECT * FROM
(SELECT person_id, code_set, 'SICKLECELLDISEASE_CASE_TYPE1' AS cohort_type FROM ((SELECT person_id, code_set FROM dx_case_inclusion_criteria_1
  UNION DISTINCT 
 SELECT person_id, code_set FROM dx_case_inclusion_criteria_2)
  EXCEPT DISTINCT
 SELECT person_id, code_set FROM dx_case_exclusion_criteria_1))
 ;
```
This query can can also be accessed via a GitHub Gist [here](https://gist.github.com/callahantiff/c65b07dd8bb5ec0575701ce02d8cb750)