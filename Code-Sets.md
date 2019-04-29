## Code Sets
This page will be used to document the different types of code sets which will be explored in this analysis. Currently, there are 6 different clinical code sets and 8 different ontology code sets. These code sets are shown in the first table below. Several different approaches to generate the code sets described in Table 1 were explored. These approaches are described in Table 2.

### Code Set Information   
* [Descriptions](#code-set-descriptions)
* [Data](#code-set-data)
* [Verification Task](#code-set-verification-task)
____

## Code Set Descriptions
**Table 1.** Clinical and Ontological Code Sets.

Code Set | Description
:--: | --
Original | These code sets are comprised of all codes and strings provided by the eMERGE phenotype authors. <br><br><ul><li>Codes (e.g. ICD9CM 314.00; CPT 76003)</li><li>Strings (e.g. "levaquin", "dermatitis")</li></ul>When a string is provided, each single-word string and all reasonable permutations of multi-word strings are wildcard pattern matched using OHDSI vocabulary mappings against all OMOP vocabularies. [Strings Query](https://gist.github.com/callahantiff/2e9558064f62c29cbad5a75b684ae175)
Original - KE | These code sets were created from manual domain expert review of all of the codes in the <b>Original code sets</b>.
OMOP SV: No Descendants | These code sets were created from the <b>Original code sets</b> by using the OHDSI mappings to map source codes to standard OMOP vocabularies within each clinical domain. [Source Codes to SV Query](https://gist.github.com/callahantiff/1c2a36c2b62c4a38bc0be762413a0417)
OMOP SV - KE: No Descendants | These code sets were created from the <b>Original - KE code sets</b> by using the OHDSI mappings to map source codes to standard OMOP vocabularies within each clinical domain. [Source Codes to SV - KE Query](https://gist.github.com/callahantiff/1c2a36c2b62c4a38bc0be762413a0417)
OMOP SV: All Descendants | These code sets are like the <b>SV: No Descendants code sets</b>, but also include all descendants of the mapped codes. [Source Codes to SV Query + Descendants Query](https://gist.github.com/callahantiff/f6fc3a798ac102893d40e2313dc9226f)
OMOP SV - KE: All Descendants | These code sets are like the <b>SV - KE: No Descendants code sets</b>, but also include all descendants of the mapped codes. [Source Codes to SV Query + Descendants Query](https://gist.github.com/callahantiff/f6fc3a798ac102893d40e2313dc9226f)
**ONTOLOGY CODE SETS** ||
OBO-EM: No Descendants | These code sets were created from all ontology terms with an exact match between a database cross-reference ([DbXRef](https://owlcollab.github.io/oboformat/doc/GO.format.obo-1_4.html#S.2.2.3)) and clinical code or between a clinical code's label and synonym and an ontology term's label, definition, or synonym to codes in the <b>OMOP SV: No Descendants code sets</b>.
OBO-EM - KE: No Descendants | These code sets were created from all ontology terms with an exact match between a [DbXRef](https://owlcollab.github.io/oboformat/doc/GO.format.obo-1_4.html#S.2.2.3) and clinical code or between a clinical code's label and synonym and an ontology term's label, definition, or synonym to codes in the <b>OMOP SV - KE: No Descendants code sets</b>.
OBO-EM: All Descendants | These code sets were created from all ontology terms with an exact match between a [DbXRef](https://owlcollab.github.io/oboformat/doc/GO.format.obo-1_4.html#S.2.2.3) and clinical code or between a clinical code's label and synonym and an ontology terms's label, definition, or synonym to codes in the <b>OMOP SV: All Descendants code sets</b>.
OBO-EM - KE: All Descendants | These code sets were created from all ontology terms with an exact match between a [DbXRef](https://owlcollab.github.io/oboformat/doc/GO.format.obo-1_4.html#S.2.2.3)  and clinical code or between a clinical term's label and synonym and an ontology term's label, definition, or synonym to codes in the <b>OMOP SV - KE: All Descendants code sets</b>.
OBO-EM+MM: No Descendants | These code sets are like <b>OBO-EM: No Descendants code sets</b>, but also include all manually generated mappings between ontology terms and clinical codes.
OBO-EM+MM - KE: No Descendants | These code sets are like <b>OBO-EM - KE: No Descendants code sets</b>, but also include all manually generated mappings between ontology terms and clinical codes.
OBO-EM+MM: All Descendants | These code sets are like <b>OBO-EM: All Descendants code sets</b>, but also include all manually generated mappings between ontology terms and clinical codes.
OBO-EM+MM - KE: All Descendants | These code sets are like <b>OBO-EM - KE: All Descendants code sets</b>, but also include all manually generated mappings between ontology terms and clinical codes.

**Acronyms**: **SV** (standard vocabulary); **KE** (knowledge engineered); **OBO** (open biomedical ontology); **EM** (exact match); **MM** (manually mapped; includes clinical codes mapped to a single ontology term and manually constructed mappings (i.e. a manual mapping created between one ST clinical code and two or more ontology terms using a _intersection_of()_, _union_of()_, or _disjoint_from()_ constructors).  

____


Approach | Description
-- | --
**APPROACH 1** ||
Wildcard Match | **DEF:** Wildcard match input strings to concept_names in the OMOP CONCEPT table. <br><br><ul><li>**EXAMPLE:** the input string "%adderall%" matches concept_names like: "Adderall"; "Adderall Pill"; "Adderall Oral Product"; "Amphetamine 3.75 MG/ML / Dextroamphetamine 3.75 MG/ML [Adderall]".</li></ul> <br> [Query](https://gist.github.com/callahantiff/523cb25f5e5c72a3361f4498a4fabb9b/raw/wildcard.sql)
Concept Synonym Wildcard Match (CSWM) | **DEF:** Wildcard match input strings to synonym_concept_names in the OMOP CONCEPT_SYNONYM table and then retrieve wildcard matches between the input string and all synonyms to concept_names in the OMOP CONCEPT table. <br><br><ul><li>**EXAMPLE:** the input string "%adderall%" matches concept_names like: "Adderall 10mg tablets (Imported (United States))" and "Amphetamine 2.5 MG / Dextroamphetamine 2.5 MG [Adderall XR]".</li></ul> <br> [Query](https://gist.github.com/callahantiff/523cb25f5e5c72a3361f4498a4fabb9b/raw/concept_synonym.sql)
Concept Synonym Wildcard Match + Children (CSWM_Child) | **DEF:** Wildcard match input strings to synonym_concept_names in the OMOP CONCEPT_SYNONYM table and then retrieve wildcard matches between the input string and all synonyms to concept_names in the OMOP CONCEPT table. The immediate children of the matched synonym_concept_names are then retrieved from the OMOP CONCEPT_ANCESTOR table. <br><br><ul><li>**EXAMPLE:** the input string "%adderall%" matches concept_names like: "Dextroamphetamine 10 MG Oral Tablet [Adderall]" and "Amphetamine / Dextroamphetamine Oral Tablet [Adderall]"</li></ul> <br> [Query](https://gist.github.com/callahantiff/523cb25f5e5c72a3361f4498a4fabb9b/raw/concept_synonym_child.sql)
Concept Synonym Wildcard Match + All Descendants (CSWM_Desc) | **DEF:** Wildcard match input strings to synonym_concept_names in the OMOP CONCEPT_SYNONYM table and then retrieve wildcard matches between the input string and all synonyms to concept_names in the OMOP CONCEPT table. All descendants of the matched synonym_concept_names are then retrieved from the OMOP CONCEPT_ANCESTOR table. <br><br><ul><li>**EXAMPLE:** the input string "%adderall%" matches concept_names like: "Amphetamine 2.5 MG / Dextroamphetamine 2.5 MG Extended Release Oral Capsule [Adderall XR] Box of 100"</li></ul> <br> [Query](https://gist.github.com/callahantiff/523cb25f5e5c72a3361f4498a4fabb9b/raw/concept_synonym_desc.sql)
**APPROACH 2** ||
Exact Match | **DEF:** Exact match input strings to concept_names in the OMOP CONCEPT table. <br><br><ul><li>**EXAMPLE** the input string "adderall" matches concept_names like: "adderall"; "Adderall"; and "ADDERALL".</li></ul> <br> [Query](https://gist.github.com/callahantiff/523cb25f5e5c72a3361f4498a4fabb9b/raw/exact_match.sql)
Concept Synonym Exact Match (CSEM) | **DEF:** Exact match input strings to synonym_concept_names in the OMOP CONCEPT_SYNONYM table and then retrieve exact matches between the input string and all synonyms to concept_names in the OMOP CONCEPT table. <br><br><ul><li>**EXAMPLE:** the input string "adderall" matches concept_names like: "adderall"; "Adderall"; and "ADDERALL".</li></ul> <br> [Query](https://gist.github.com/callahantiff/523cb25f5e5c72a3361f4498a4fabb9b/raw/concept_synonym.sql)
Concept Synonym Exact Match + Children (CSEM_Child) | **DEF:** Exact match input strings to synonym_concept_names in the OMOP CONCEPT_SYNONYM table and then retrieve exact matches between the input string and all synonyms to concept_names in the OMOP CONCEPT table. The immediate children of the matched synonym_concept_names are then retrieved from the OMOP CONCEPT_ANCESTOR table. <br><br><ul><li>**EXAMPLE:** the input string "adderall" matches concept_names like: "adderall"; "Adderall"; and "ADDERALL".</li></ul> <br> [Query](https://gist.github.com/callahantiff/523cb25f5e5c72a3361f4498a4fabb9b/raw/concept_synonym_child.sql)
Concept Synonym Exact Match + All Descendants (CSEM_Desc) | **DEF:** Exact match input strings to synonym_concept_names in the OMOP CONCEPT_SYNONYM table and then retrieve exact matches between the input string and all synonyms to concept_names in the OMOP CONCEPT table. All descendants of the matched synonym_concept_names are then retrieved from the OMOP CONCEPT_ANCESTOR table. <br><br><ul><li>**EXAMPLE:** the input string "adderall" matches concept_names like:  "adderall"; "Adderall"; and "ADDERALL".</li></ul> <br> [Query](https://gist.github.com/callahantiff/523cb25f5e5c72a3361f4498a4fabb9b/raw/concept_synonym_desc.sql)
Standard Terms (2) | **DEF:** concept_codes that were retrieved from exact or wildcard matches are mapped to an RxNorm concept_id via the "Maps to" relationship in the OMOP CONCEPT_RELATIONSHIP table.<br><br>  [Query](https://gist.github.com/callahantiff/523cb25f5e5c72a3361f4498a4fabb9b/raw/standard_terms.sql)
Standard Terms Children (3) | **DEF:** concept_codes that were retrieved from exact or wildcard matches are mapped to an RxNorm concept_id via the "Maps to" relationship in the OMOP CONCEPT_RELATIONSHIP table. The immediate children of the mapped RxNorm concept_codes are retrieved from the CONCEPT_ANCESTOR table. <br><br> [Query](https://gist.github.com/callahantiff/523cb25f5e5c72a3361f4498a4fabb9b/raw/standard_terms_child.sql)
Standard Terms Desc (4) | **DEF:** concept_codes that were retrieved from exact or wildcard matches are mapped to an RxNorm concept_id via the "Maps to" relationship in the OMOP CONCEPT_RELATIONSHIP table. All descendants of the mapped RxNorm concept_codes are retrieved from the CONCEPT_ANCESTOR table. <br><br> [Query](https://gist.github.com/callahantiff/523cb25f5e5c72a3361f4498a4fabb9b/raw/standard_terms_desc.sql)
____

## Code Set Data
Data for all code sets by phenotype can be found [here](https://drive.google.com/drive/folders/157bvdZkm70ppKc20vQKI4gwJwIJ8CYGc?usp=sharing).

This directory contains a sub-directory for each phenotype and within it are separate spreadsheets for each of the 24 code sets described above. A code set is only generated for those phenotypes and clinical domains included in the list below that have at least 1 valid occurrence in either database.

- **ADHD**
  - [x] Drug
- **Appendicitis**
  - [ ] Drug
  - [ ] Observation
- **Crohn's Disease**
  - [ ] Condition
  - [ ] Drug
- **Hypothyroidism**
  - [ ] Condition
  - [ ] Drug
  - [ ] Measurement
  - [ ] Observation
- **Peanut Allergy**
  - [ ] Condition
  - [ ] Measurement
  - [ ] Observation
- **Steroid-Induced Osteonecrosis**
  - [ ] Condition
  - [ ] Drug
  - [ ] Measurement
  - [ ] Observation
  - [ ] Procedure
- **Systemic Lupus Erythematosus**
  - [ ] Condition
  - [ ] Drug
  - [ ] Measurement

____

## Code Set Verification Task
Here, we will provide additional information regarding the verification task.

- [ ] Number and type of pharmacy students ([plan draft](https://paper.dropbox.com/doc/PheKnowVec-Code-Set-Verification-Medications--AcIn9GXxgH0lhU4jh21C54E_AQ-9mN6J3C89LRrZxt1RVeGy) -- note that this document is under construction)
- [ ] Number and type of medical students ([plan draft](https://paper.dropbox.com/doc/PheKnowVec-Code-Set-Verification-Conditions-Observations-Measurements-and-Procedures--AcJJjTf65JJDj87j1KUFKpzMAQ-9PCoXwAU8LsY7xvgebofb) -- note that this document is under construction)

______

_Return to [Menu](#code-set-information)_