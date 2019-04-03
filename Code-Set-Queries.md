This page is meant to document the process for mapping the codes (e.g. '314.01') or strings (e.g. 'adderall') provided in each phenotype definition to a [standard OMOP vocabulary](https://www.ohdsi.org/analytic-tools/athena-standardized-vocabularies/). A different procedure will be implemented depending on whether a string or vocabulary codes is provided. This process is described in detail below.
______

## Query Procedures  
- [Input Code](#input-code) 
- [Input String](#input-string) 
  - [New Concepts](#new-concepts) 
______

### Input Code
When the source provided in a phenotype definition is a code, we can run a single query in order to obtain mappings. Shown below, is an example of query that aimed to map two ICD codes to SNOMED.

```SQL
SELECT DISTINCT
c.concept_code AS source_code,
c.concept_name AS source_name,
c.domain_id AS source_domain_id,
c.vocabulary_id AS source_vocabulary,
c1.concept_code AS standard_code,
c1.concept_name AS standard_name,
c1.domain_id AS standard_domain_id,
c1.vocabulary_id AS standard_vocabulary

FROM CHCO_DeID_Oct2018.concept c
JOIN CHCO_DeID_Oct2018.concept_relationship r
ON r.concept_id_1 = c.concept_id
JOIN CHCO_DeID_Oct2018.concept c1
ON r.concept_id_2 = c1.concept_id

WHERE 
r.relationship_id = "Maps to"
AND c1.standard_concept = "S"
AND c.concept_code IN ("314.01", "296")
AND c.vocabulary_id = "ICD9CM" 
AND c1.vocabulary_id = "SNOMED";
```   

Running the query shown above yields the following results:  

source_code | source_name | source_domain_id | source_vocabulary | standard_code | standard_name | standard_domain_id | standard_vocabulary
:--:| -- |:--:|:--:|:--:| -- |:--:|:--:
296 | Episodic mood disorders | Condition | ICD9CM | 13746004 | Bipolar disorder | Condition | SNOMED
314.01 | Attention deficit disorder with hyperactivity | Condition | ICD9CM | 406506008 | Attention deficit hyperactivity disorder | Condition | SNOMED

In this example we can see that both ICD9CM codes mapped to SNOMED codes. 

_____

### Input String
When the source provided is a string, we must run two different queries in order to retrieve the  


#### New Concepts

_____