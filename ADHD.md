### Documentation  
- [eMERGE Documentation](https://phekb.org/phenotype/179)   
  - 📄 [ADHD algorithm.docx](https://phekb.org/sites/phenotype/files/ADHD%20algorithm.docx) _(Downloaded: 03/14/19)_
- [Code Set](https://docs.google.com/spreadsheets/d/1ufcJQc5D6Gs9i9kuPbavRUYxM2h0hDT1aW0RxHkNLNc/edit#gid=0)
- [GitHub Issue #21](https://github.com/callahantiff/PheKnowVec/issues/21)
______

_See the [SQL query](https://github.com/callahantiff/PheKnowVec/wiki/ADHD#sql-query) to identify the cohort below and note that the mapping between the bolded words at the beginning of each of the case and control criteria and the named query chunks_

### Cohort Criteria
**Case Criteria:**  
_CASE TYPE 1_
- **age_criteria_1:** Patient is 1460 days or older (age at earliest diagnosis of ADHD)  
_AND_  
- **dx_case_inclusion_criteria_1:** Presence of at least 1 relevant code in >1 in-person visits, on separate calendar days ([ICD9 codes](https://docs.google.com/spreadsheets/d/1ufcJQc5D6Gs9i9kuPbavRUYxM2h0hDT1aW0RxHkNLNc/edit#gid=0&range=A2:J9) - criteria # 1)  
  - In-person visits (`visit_admitting_source_concept_id`):
    - Ambulatory visit (`44814672`)
    - Emergency Room - Hospital (`8870`)
    - Hospitals, General Acute Care Hospital (`38004279`)
    - Skilled Nursing Facility (`8863`)
    - Hospice (`8546`)  
_AND_  
- **rx_case_inclusion_criteria_1:** Presence of >=1 prescriptions of ADHD-related medications ([drug strings](https://docs.google.com/spreadsheets/d/1ufcJQc5D6Gs9i9kuPbavRUYxM2h0hDT1aW0RxHkNLNc/edit#gid=0&range=A10:J140) - criteria # 2)  
_AND_  
- **dx_case_exclusion_criteria_1:** NOT presence of ANY exclusionary diagnosis codes ([ICD9 codes](https://docs.google.com/spreadsheets/d/1ufcJQc5D6Gs9i9kuPbavRUYxM2h0hDT1aW0RxHkNLNc/edit#gid=0&range=A141:J640) - criteria # 3)

_CASE TYPE 2_
- **age_criteria_1:** Patient is 1460 days or older (age at earliest diagnosis of ADHD)  
_AND_  
- **dx_case_inclusion_criteria_2:** Presence of at least 1 relevant code >2 in-person visits, on separate calendar days ([ICD9 codes](https://docs.google.com/spreadsheets/d/1ufcJQc5D6Gs9i9kuPbavRUYxM2h0hDT1aW0RxHkNLNc/edit#gid=0&range=A2:J9) - criteria # 1)
  - In-person visits (`visit_admitting_source_concept_id`):
    - Ambulatory visit (`44814672`)
    - Emergency Room - Hospital (`8870`)
    - Hospitals, General Acute Care Hospital (`38004279`)
    - Skilled Nursing Facility (`8863`)
    - Hospice (`8546`)  
_AND_  
- **dx_case_exclusion_criteria_1:** NOT presence of ANY exclusionary diagnosis codes ([ICD9 codes](https://docs.google.com/spreadsheets/d/1ufcJQc5D6Gs9i9kuPbavRUYxM2h0hDT1aW0RxHkNLNc/edit#gid=0&range=A141:J640) - criteria # 3)

<br>
                                                  	
**Control Criteria:**
- **age_criteria_2:** Patient is 1460 days or older (age at earliest diagnosis)  
_AND_  
- **visit_criteria_1:** Presence of ANY visits in the last five years (of last day in record -- latest `visit_end_date` in EHR)  
_AND_  
- **rx_control_exclusion_criteria_1:** NOT presence of ANY medication addressing psychiatric, neurological or related disorders ([drug strings](https://docs.google.com/spreadsheets/d/1ufcJQc5D6Gs9i9kuPbavRUYxM2h0hDT1aW0RxHkNLNc/edit#gid=0&range=A2034:J2151) - criteria # 4)  
_AND/OR_
- **dx_control_exclusion_criteria_1:** NOT presence of ANY codes addressing psychiatric, neurological or related disorders ([ICD9 codes](https://docs.google.com/spreadsheets/d/1ufcJQc5D6Gs9i9kuPbavRUYxM2h0hDT1aW0RxHkNLNc/edit#gid=0&range=A641:J2025) - criteria # 5)  
_AND_  
- **dx_control_exclusion_criteria_2:** NOT presence of ANY ADHD or hyperkinesias codes ([ICD9 codes](https://docs.google.com/spreadsheets/d/1ufcJQc5D6Gs9i9kuPbavRUYxM2h0hDT1aW0RxHkNLNc/edit#gid=0&range=2026:2033) - criteria # 6)

______
### Covariates  
- Demographics
  - Age at each medication and visit
  - Gender
  - Ethnicity
  - Race
  - Birth month
- Subject age in days at date associated with diagnosis code for ADHD
- Subject age in days at date associated with ADHD prescription
- Subject age in days at date associated with diagnosis code for any other psychiatric condition
- Subject age in days at date of ANY in-person visit

______

### SQL Query
```sql
-- QUERY 1: CODES + ALL CLINICAL DOMAINS vs. CONDITIONS ONLY

WITH dx_case_inclusion_criteria_1 AS (
SELECT co.person_id, cohort.standard_code_set AS code_set 
FROM 
  {database}.condition_occurrence co, 
  {database}.ADHD_COHORT_VARS cohort 
WHERE 
  co.condition_concept_id = CAST(cohort.standard_concept_id AS int64) 
  AND cohort.phenotype_definition_number = 1 
  AND cohort.standard_code_set = {code_set_group}
GROUP BY 
  co.person_id, cohort.standard_code_set
HAVING 
  COUNT(DISTINCT co.condition_concept_id) >= 1 
),

rx_case_inclusion_criteria_1 AS (
SELECT de.person_id, cohort.standard_code_set AS code_set 
FROM 
  {database}.drug_exposure de, 
  {database}.ADHD_COHORT_VARS cohort 
WHERE 
  de.drug_concept_id = CAST(cohort.standard_concept_id AS int64) 
  AND cohort.phenotype_definition_number = 2 
  AND cohort.standard_code_set = {code_set_group}
GROUP BY 
  de.person_id, cohort.standard_code_set
HAVING 
  COUNT(DISTINCT de.drug_concept_id) >= 1
),

dx_case_exclusion_criteria_1 AS (
SELECT co.person_id, cohort.standard_code_set AS code_set
FROM 
  {database}.condition_occurrence co,
  {database}.ADHD_COHORT_VARS cohort
WHERE 
  co.condition_concept_id = CAST(cohort.standard_concept_id AS int64)
  AND cohort.phenotype_definition_number = 3
  AND cohort.standard_code_set = {code_set_group}
GROUP BY co.person_id, cohort.standard_code_set
),

dx_case_inclusion_criteria_2 AS (
SELECT co.person_id, cohort.standard_code_set AS code_set 
FROM 
  {database}.condition_occurrence co, 
  {database}.ADHD_COHORT_VARS cohort 
WHERE 
  co.condition_concept_id = CAST(cohort.standard_concept_id AS int64) 
  AND cohort.phenotype_definition_number = 1 
  AND cohort.standard_code_set = {code_set_group}
GROUP BY 
  co.person_id, cohort.standard_code_set
HAVING 
  COUNT(DISTINCT co.condition_concept_id) >= 1 
),

rx_control_exclusion_criteria_1 AS (
SELECT de.person_id, cohort.standard_code_set AS code_set
FROM 
  {database}.drug_exposure de,
  {database}.ADHD_COHORT_VARS cohort
WHERE 
  de.drug_concept_id = CAST(cohort.standard_concept_id AS int64)
  AND cohort.phenotype_definition_number = 4
  AND cohort.standard_code_set = {code_set_group}
GROUP BY de.person_id, cohort.standard_code_set
),

dx_control_exclusion_criteria_1 AS (
SELECT co.person_id, cohort.standard_code_set AS code_set
FROM 
  {database}.condition_occurrence co,
  {database}.ADHD_COHORT_VARS cohort
WHERE 
  co.condition_concept_id = CAST(cohort.standard_concept_id AS int64)
  AND cohort.phenotype_definition_number = 5
  AND cohort.standard_code_set = {code_set_group}
GROUP BY co.person_id, cohort.standard_code_set
),

dx_control_exclusion_criteria_2 AS (
SELECT co.person_id, cohort.standard_code_set AS code_set
FROM 
  {database}.condition_occurrence co,
  {database}.ADHD_COHORT_VARS cohort
WHERE 
  co.condition_concept_id = CAST(cohort.standard_concept_id AS int64)
  AND cohort.phenotype_definition_number = 6
  AND cohort.standard_code_set = {code_set_group}
GROUP BY co.person_id, cohort.standard_code_set
)

# all clinical domains + codes
SELECT * FROM
  (SELECT person_id, code_set, 'ADHD_CASE_TYPE1' AS cohort_type, 'ALL DOMAINS' AS clinical_data_type, 'CODES' AS cohort_assignment
    FROM (
    (SELECT person_id, code_set FROM dx_case_inclusion_criteria_1
      INTERSECT DISTINCT 
     SELECT person_id, code_set FROM rx_case_inclusion_criteria_1)
      EXCEPT DISTINCT
     SELECT person_id, code_set FROM dx_case_exclusion_criteria_1)
   GROUP BY person_id, code_set, cohort_type, clinical_data_type, cohort_assignment)

  UNION ALL

  (SELECT person_id, code_set, 'ADHD_CASE_TYPE2' AS cohort_type, 'ALL DOMAINS' AS clinical_data_type, 'CODES' AS cohort_assignment
    FROM (
     SELECT person_id, code_set FROM dx_case_inclusion_criteria_2
      EXCEPT DISTINCT
    SELECT person_id, code_set FROM dx_case_exclusion_criteria_1)
  GROUP BY person_id, code_set, cohort_type, clinical_data_type, cohort_assignment)
  
  UNION ALL

  (SELECT person_id, code_set, 'ADHD_CONTROL' AS cohort_type, 'ALL DOMAINS' AS clinical_data_type, 'CODES' AS cohort_assignment
    FROM (
    SELECT person_id, code_set
    FROM
      ((SELECT person_id, code_set FROM rx_control_exclusion_criteria_1
          UNION DISTINCT
        SELECT person_id, code_set FROM dx_control_exclusion_criteria_1)
          INTERSECT DISTINCT
        SELECT person_id, code_set FROM dx_control_exclusion_criteria_2))
  GROUP BY person_id, code_set, cohort_type, clinical_data_type, cohort_assignment)

UNION ALL

# only conditions + codes
  (SELECT person_id, code_set, 'ADHD_CASE_TYPE1' AS cohort_type, 'CONDITIONS ONLY' AS clinical_data_type, 'CODES' AS cohort_assignment
    FROM (
    (SELECT person_id, code_set FROM dx_case_inclusion_criteria_1)
      EXCEPT DISTINCT
     SELECT person_id, code_set FROM dx_case_exclusion_criteria_1)
   GROUP BY person_id, code_set, cohort_type, clinical_data_type, cohort_assignment)

  UNION ALL

  (SELECT person_id, code_set, 'ADHD_CASE_TYPE2' AS cohort_type, 'CONDITIONS ONLY' AS clinical_data_type, 'CODES' AS cohort_assignment
    FROM (
    (SELECT person_id, code_set FROM dx_case_inclusion_criteria_2)
      EXCEPT DISTINCT
    SELECT person_id, code_set FROM dx_case_exclusion_criteria_1)
  GROUP BY person_id, code_set, cohort_type, clinical_data_type, cohort_assignment)
  
  UNION ALL

  (SELECT person_id, code_set, 'ADHD_CONTROL' AS cohort_type, 'CONDITIONS ONLY' AS clinical_data_type, 'CODES' AS cohort_assignment
    FROM (
    SELECT person_id, code_set
    FROM
      ((SELECT person_id, code_set FROM dx_control_exclusion_criteria_1)
          INTERSECT DISTINCT
        SELECT person_id, code_set FROM dx_control_exclusion_criteria_2))
  GROUP BY person_id, code_set, cohort_type, clinical_data_type, cohort_assignment); 

-- QUERY 2: DEFINITIONS + ALL CLINICAL DOMAINS vs. CONDITIONS ONLY

WITH age_criteria_1 AS (
SELECT co.person_id, cohort.standard_code_set AS code_set 
FROM 
  {database}.person p, 
  {database}.condition_occurrence co, 
  {database}.ADHD_COHORT_VARS cohort 
WHERE p.person_id = co.person_id 
  AND co.condition_concept_id = CAST(cohort.standard_concept_id AS int64) 
  AND cohort.phenotype_definition_number = 1
  AND cohort.standard_code_set = {code_set_group}
GROUP BY
  co.person_id, p.birth_datetime, cohort.standard_code_set
HAVING
  DATETIME_DIFF(DATETIME(MIN(co.condition_start_datetime)), DATETIME(p.birth_datetime), DAY) >= 1460
),

dx_case_inclusion_criteria_1 AS (
SELECT co.person_id, cohort.standard_code_set AS code_set 
FROM 
  {database}.condition_occurrence co, 
  {database}.ADHD_COHORT_VARS cohort, 
  {database}.visit_occurrence v 
WHERE 
  co.visit_occurrence_id = v.visit_occurrence_id 
  AND co.condition_concept_id = CAST(cohort.standard_concept_id AS int64) 
  AND v.admitting_source_concept_id IN (44814672, 8870, 38004279, 8863, 8546) 
  AND cohort.phenotype_definition_number = 1 
  AND cohort.standard_code_set = {code_set_group}
GROUP BY 
  co.person_id, cohort.standard_code_set
HAVING 
  COUNT(DISTINCT co.condition_concept_id) >= 1 
  AND COUNT(DISTINCT v.visit_start_date) > 1
),

rx_case_inclusion_criteria_1 AS (
SELECT de.person_id, cohort.standard_code_set AS code_set 
FROM 
  {database}.drug_exposure de, 
  {database}.ADHD_COHORT_VARS cohort 
WHERE 
  de.drug_concept_id = CAST(cohort.standard_concept_id AS int64) 
  AND cohort.phenotype_definition_number = 2 
  AND cohort.standard_code_set = {code_set_group}
GROUP BY 
  de.person_id, cohort.standard_code_set
HAVING 
  COUNT(DISTINCT de.drug_concept_id) >= 1
),

dx_case_exclusion_criteria_1 AS (
SELECT co.person_id, cohort.standard_code_set AS code_set
FROM 
  {database}.condition_occurrence co,
  {database}.ADHD_COHORT_VARS cohort
WHERE 
  co.condition_concept_id = CAST(cohort.standard_concept_id AS int64)
  AND cohort.phenotype_definition_number = 3
  AND cohort.standard_code_set = {code_set_group}
GROUP BY co.person_id, cohort.standard_code_set
),

dx_case_inclusion_criteria_2 AS (
SELECT co.person_id, cohort.standard_code_set AS code_set 
FROM 
  {database}.condition_occurrence co, 
  {database}.ADHD_COHORT_VARS cohort, 
  {database}.visit_occurrence v 
WHERE 
  co.visit_occurrence_id = v.visit_occurrence_id 
  AND co.condition_concept_id = CAST(cohort.standard_concept_id AS int64) 
  AND v.admitting_source_concept_id IN (44814672, 8870, 38004279, 8863, 8546) 
  AND cohort.phenotype_definition_number = 1 
  AND cohort.standard_code_set = {code_set_group}
GROUP BY 
  co.person_id, cohort.standard_code_set
HAVING 
  COUNT(DISTINCT co.condition_concept_id) >= 1 
  AND COUNT(DISTINCT v.visit_start_date) > 2
),

age_criteria_2 AS (
SELECT co.person_id, {code_set_group} AS code_set 
FROM 
  {database}.person p,
  {database}.condition_occurrence co
WHERE p.person_id = co.person_id 
GROUP BY
  co.person_id, p.birth_datetime
HAVING
  DATETIME_DIFF(DATETIME(MIN(co.condition_start_datetime)), DATETIME(p.birth_datetime), DAY) >= 1460
),

visit_criteria_1 AS (
SELECT v.person_id, {code_set_group} AS code_set 
FROM 
  {database}.visit_occurrence v
GROUP BY 
  v.person_id, v.visit_end_datetime 
HAVING
  DATETIME(visit_end_datetime) >= DATETIME_ADD((SELECT DATETIME(MAX(visit_end_datetime)) FROM {database}.visit_occurrence), INTERVAL -5 YEAR)
),

rx_control_exclusion_criteria_1 AS (
SELECT de.person_id, cohort.standard_code_set AS code_set
FROM 
  {database}.drug_exposure de,
  {database}.ADHD_COHORT_VARS cohort
WHERE 
  de.drug_concept_id = CAST(cohort.standard_concept_id AS int64)
  AND cohort.phenotype_definition_number = 4
  AND cohort.standard_code_set = {code_set_group}
GROUP BY de.person_id, cohort.standard_code_set
),

dx_control_exclusion_criteria_1 AS (
SELECT co.person_id, cohort.standard_code_set AS code_set
FROM 
  {database}.condition_occurrence co,
  {database}.ADHD_COHORT_VARS cohort
WHERE 
  co.condition_concept_id = CAST(cohort.standard_concept_id AS int64)
  AND cohort.phenotype_definition_number = 5
  AND cohort.standard_code_set = {code_set_group}
GROUP BY co.person_id, cohort.standard_code_set
),

dx_control_exclusion_criteria_2 AS (
SELECT co.person_id, cohort.standard_code_set AS code_set
FROM 
  {database}.condition_occurrence co,
  {database}.ADHD_COHORT_VARS cohort
WHERE 
  co.condition_concept_id = CAST(cohort.standard_concept_id AS int64)
  AND cohort.phenotype_definition_number = 6
  AND cohort.standard_code_set = {code_set_group}
GROUP BY co.person_id, cohort.standard_code_set
)

# all clinical domains + definitions
SELECT * FROM
  (SELECT person_id, code_set, 'ADHD_CASE_TYPE1' AS cohort_type, 'ALL DOMAINS' AS clinical_data_type, 'DEFINITIONS' AS cohort_assignment
    FROM (
    (SELECT person_id, code_set FROM age_criteria_1
      INTERSECT DISTINCT 
     SELECT person_id, code_set FROM dx_case_inclusion_criteria_1
      INTERSECT DISTINCT 
     SELECT person_id, code_set FROM rx_case_inclusion_criteria_1)
      EXCEPT DISTINCT
     SELECT person_id, code_set FROM dx_case_exclusion_criteria_1)
   GROUP BY person_id, code_set, cohort_type, clinical_data_type, cohort_assignment)

  UNION ALL

  (SELECT person_id, code_set, 'ADHD_CASE_TYPE2' AS cohort_type, 'ALL DOMAINS' AS clinical_data_type, 'DEFINITIONS' AS cohort_assignment
    FROM (
    (SELECT person_id, code_set FROM age_criteria_1
      INTERSECT DISTINCT 
    SELECT person_id, code_set FROM dx_case_inclusion_criteria_2)
      EXCEPT DISTINCT
    SELECT person_id, code_set FROM dx_case_exclusion_criteria_1)
  GROUP BY person_id, code_set, cohort_type, clinical_data_type, cohort_assignment)
  
  UNION ALL

  (SELECT person_id, code_set, 'ADHD_CONTROL' AS cohort_type, 'ALL DOMAINS' AS clinical_data_type, 'DEFINITIONS' AS cohort_assignment
    FROM (
    SELECT person_id, code_set
    FROM
      ((SELECT person_id, code_set FROM rx_control_exclusion_criteria_1
          UNION DISTINCT
        SELECT person_id, code_set FROM dx_control_exclusion_criteria_1)
          INTERSECT DISTINCT
        SELECT person_id, code_set FROM dx_control_exclusion_criteria_2)
  WHERE
    person_id NOT IN (
      SELECT person_id FROM age_criteria_2
        INTERSECT DISTINCT
      SELECT person_id FROM visit_criteria_1))
  GROUP BY person_id, code_set, cohort_type, clinical_data_type, cohort_assignment)

UNION ALL

# only conditions + definitions
  (SELECT person_id, code_set, 'ADHD_CASE_TYPE1' AS cohort_type, 'CONDITIONS ONLY' AS clinical_data_type, 'DEFINITIONS' AS cohort_assignment
    FROM (
    (SELECT person_id, code_set FROM age_criteria_1
      INTERSECT DISTINCT 
     SELECT person_id, code_set FROM dx_case_inclusion_criteria_1)
      EXCEPT DISTINCT
     SELECT person_id, code_set FROM dx_case_exclusion_criteria_1)
   GROUP BY person_id, code_set, cohort_type, clinical_data_type, cohort_assignment)

  UNION ALL

  (SELECT person_id, code_set, 'ADHD_CASE_TYPE2' AS cohort_type, 'CONDITIONS ONLY' AS clinical_data_type, 'DEFINITIONS' AS cohort_assignment
    FROM (
    (SELECT person_id, code_set FROM age_criteria_1
      INTERSECT DISTINCT 
    SELECT person_id, code_set FROM dx_case_inclusion_criteria_2)
      EXCEPT DISTINCT
    SELECT person_id, code_set FROM dx_case_exclusion_criteria_1)
  GROUP BY person_id, code_set, cohort_type, clinical_data_type, cohort_assignment)
  
  UNION ALL

  (SELECT person_id, code_set, 'ADHD_CONTROL' AS cohort_type, 'CONDITIONS ONLY' AS clinical_data_type, 'DEFINITIONS' AS cohort_assignment
    FROM (
    SELECT person_id, code_set
    FROM
      ((SELECT person_id, code_set FROM dx_control_exclusion_criteria_1)
          INTERSECT DISTINCT
        SELECT person_id, code_set FROM dx_control_exclusion_criteria_2)
  WHERE
    person_id NOT IN (
      SELECT person_id FROM age_criteria_2
        INTERSECT DISTINCT
      SELECT person_id FROM visit_criteria_1))
  GROUP BY person_id, code_set, cohort_type, clinical_data_type, cohort_assignment) 
;
```
This query can can also be accessed via a GitHub Gist [here](https://gist.github.com/callahantiff/9d72379f932dd4b534d05ed4acad5faf)