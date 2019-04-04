This page is meant to document the process for mapping the codes (e.g. '314.01') or strings (e.g. 'adderall') provided in each phenotype definition to a [standard vocabulary](https://www.ohdsi.org/analytic-tools/athena-standardized-vocabularies/) in the [Observational Medical Outcomes Partnership](https://www.ohdsi.org/data-standardization/the-common-data-model/) (OMOP) common data model. A different procedure will be implemented depending on whether a string or vocabulary codes is provided. This process is described in detail below.

### Code Sets

<table id="codesets">
  <tr>
  <tr>
    <th align="center">Code Set</th>
    <th align="center">Description</th>
    <th align="center">Input Variable Type</th>
    <th align="center">Query</th>
  </tr>
  
  <tr>
    <td align="center">Original</td>
	<td align="left">Clinical code sets comprised from the original concepts defined by the eMERGE phenotype authors.</td>
    <td><ul>
		<li>Codes (e.g. ICDCD: 314.00; CPT 76003</li><br>
    	<li>Strings (e.g. "levaquin", "dermatomyositis")</li>
    </ul>    
    </td>
	<td align="center">None</td>
  </tr>
  
  <tr>
    <td align="center">Original - Knowledge Engineered</td>
    <td align="left">Clinical code sets comprised from the original concepts defined by the eMERGE phenotype authors.</td>
    <td><ul>
		<li>Codes (e.g. ICDCD: 314.00; CPT 76003</li><br>
    	<li>Strings (e.g. "levaquin", "dermatomyositis")</li>
    	</ul>    
    </td>
	<td align="center">None</td>
  </tr>
  
  
</table>

______

## Query Procedures  
- [Input Code](#input-code) 
- [Input String](#input-string) 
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
When the source provided in a phenotype definition is a string, we must run a slightly more complicated query in order to retrieve mappings to standard terminologies.

**QUERY 1:**
```SQL
SELECT DISTINCT
source.source_code AS source_code,
source.source_name AS source_name,
source.source_domain_id AS source_domain_id,
source.source_vocabulary AS source_vocabulary,
c1.concept_code AS standard_code,
c1.concept_name AS standard_name,
c1.domain_id AS standard_domain_id,
c1.vocabulary_id AS standard_vocabulary

FROM CHCO_DeID_Oct2018.concept c
JOIN CHCO_DeID_Oct2018.concept_relationship r
ON r.concept_id_1 = c.concept_id
JOIN CHCO_DeID_Oct2018.concept c1
ON r.concept_id_2 = c1.concept_id

INNER JOIN

(SELECT
source_code,
source_vocabulary,
source_name, 
source_domain_id

FROM
(SELECT DISTINCT
concept_code AS source_code,
concept_name AS source_name,
domain_id AS source_domain_id,
vocabulary_id AS source_vocabulary,
CASE
WHEN lower(concept_name) LIKE '%claforan%' THEN REGEXP_EXTRACT(LOWER(concept_name), r'claforan')
ELSE "NOT A MATCH TO SOURCE STRING"
END AS source_string

FROM CHCO_DeID_Oct2018.concept
WHERE domain_id = "Drug")

WHERE source_string != "NOT A MATCH TO SOURCE STRING"
ORDER BY source_vocabulary) AS source
ON c.concept_code = source.source_code AND c.vocabulary_id = source.source_vocabulary

WHERE r.relationship_id = "Maps to" 
AND c1.vocabulary_id = "RxNorm"
AND c1.standard_concept = "S";
```
Running the query shown above yields the following results (first 5 rows shown): 

source_code | source_name | source_domain_id | source_vocabulary | standard_code | standard_name | standard_domain_id | standard_vocabulary
:--:| -- |:--:|:--:|:--:| -- |:--:|:--:
390024 | cefotaxime sodium 2g/1 INTRAMUSCULAR; INTRAVENOUS INJECTION [claforan] | Drug | NDC | 1656320 | Cefotaxime 2000 MG Injection [Claforan] | Drug | RxNorm
543676 | Cefotaxime 330 MG/ML Injectable Solution [Claforan] | Drug | RxNorm | 1656320 | Cefotaxime 2000 MG Injection [Claforan] | Drug | RxNorm
543678 | Cefotaxime 300 MG/ML Injectable Solution [Claforan] | Drug | RxNorm | 1656316 | Cefotaxime 1000 MG Injection [Claforan] | Drug | RxNorm
39001802 | Cefotaxime 300 MG/ML Injectable Solution [Claforan] | Drug | NDC | 1656313 | Cefotaxime 1000 MG Injection | Drug | RxNorm


#### New Concepts
Any input string that is not mapped to a standard terminology must be manually added to the OMOP [CONCEPT_TABLE](https://github.com/OHDSI/CommonDataModel/wiki/CONCEPT) in our instance. The steps to do this are described below using "claforan" as an example:

**CONCEPT table**:
- concept_id = 2000001 (_random number >2 million_)
- domain_id = “Drug”
- concept_name = “adderall”
- concept_code = “adderall”

Create a new entry for our term in the CONCEPT_RELATIONSHIP table, by manually annotating the string to closest matching RxNorm concept, which in this case is _RxNorm_84815 "Adderall"_ , with this we can then:

**CONCEPT_RELATIONSHIP table**:
- concept_id_1 =  2000001 --> relationship_id = “Maps to” --> concept_id_2 = 84815; 
- concept_id_1 = 84815 --> relationship_id = “Mapped from” -->concept_id_2 = 2000001;

Then, when we query we can access patient data by using '84815' as the source_concept_id.

_____