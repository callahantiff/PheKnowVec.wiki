# Converting Phenotype Definitions to Computable Code Sets

An eMERGE phenotype usually includes a word document or a PDF that describes the clinical logic utilized when identifying patients that a specific disease. In most cases, the author of the phenotype provides a list of clinical codes (i.e. ICD9, SNOMED, RxNorm) and some logic or rules that are used to identify specific sets of patients. In the absence of a code, a string or descriptive phrase is usually provided (i.e. "adderall", "history of appendicitis"). In these situations, the string must then be mapped onto a code in a clinical terminology. While this may initially seem like a trivial task, the lack of specificity requires several important decisions be made.

For example, see the table below for two simple ways that one could try and map "adderall" to a `concept_code` in one of the vocabularies recognized by the [OMOP common data model](https://www.ohdsi.org/data-standardization/the-common-data-model/).

Input String | Query Approach | Results | Example Results
:--: | -- | :--: | -- 
adderall | Wildcard match:<br><br> `WHEN lower(c.concept_name) LIKE "%adderall%" THEN "adderall"` | 352 | <br><ul><li> `SNOMED:15846811000001101` - Adderall XR 30mg capsules (Imported (United States)) </li><li> `NDC:54868367402` - Amphetamine aspartate 2.5 MG / Amphetamine Sulfate 2.5 MG / Dextroamphetamine saccharate 2.5 MG / Dextroamphetamine Sulfate 2.5 MG Oral Tablet [Adderall] </li></ul>
adderall | Exact match:<br><br> `WHEN lower(c.concept_name) LIKE "adderall" THEN "adderall"` | 4 | <br><ul><li> `SPL:2ea20fcc-3a59-4b9b-9b90-9da0d2bf219d` - Adderall  </li><li> `RxNorm:84815` - Adderall </li></ul>

To choose the best approach when mapping input source strings, we must understand what all of the different approaches are and how/why they differ. This page will document our results when exploring these different representations. The different methods for mapping strings to codes are shown in [Table 1](#code-set-descriptions). The phenotypes that contain input strings, organized by clinical domain, are shown below.

**Code Set Data**  
Data for all code sets by phenotype can be found [here](https://drive.google.com/drive/folders/157bvdZkm70ppKc20vQKI4gwJwIJ8CYGc?usp=sharing). This directory contains a sub-directory for each phenotype and within it are separate spreadsheets for each of the 24 code sets described above. A code set is only generated for those phenotypes and clinical domains included in the table below that have at least 1 valid occurrence in either database.

Phenotype | Clinical Domains with Input Strings
:--: |-- 
ADHD | <br><ul><li> Drug </ul></li>
Appendicitis | <br><ul><li> Drug </li><li> Observation </ul></li>
Crohn's Disease | <br><ul><li> Condition </li><li> Drug </ul></li> 
Hypothyroidism | <br><ul><li> Condition </li><li> Drug </li><li> Measurement </li><li> Observation </ul></li> 
Peanut Allergy | <br><ul><li> Condition </li><li> Measurement </li><li> Observation </ul></li> 
Steroid-Induced Osteonecrosis | <br><ul><li> Condition </li><li> Drug </li><li> Measurement </li><li> Observation </ul></li> 
Systemic Lupus Erythematosus | <br><ul><li> Condition </li><li> Drug </li><li> Measurement </ul></li> 

______
### Code Set Information   
* [Mapping Source Strings to Concept Codes](#mapping-source-strings-to-concept-codes)
* [Verification Task](#mapping-verification-task)
* [Descriptions](#code-set-descriptions)
____

## Mapping Source Strings to Concept Codes


**Table 1.** Methods for deriving code sets from input source strings.

Approach | Description
-- | --
**APPROACH 1** | **Näive wildcard matching input strings to OMOP CDM concept_codes** |
[Wildcard Match](https://gist.github.com/callahantiff/523cb25f5e5c72a3361f4498a4fabb9b/raw/wildcard.sql) | **DEF:** Wildcard match input strings to concept_names in the OMOP CONCEPT table. <br><br><ul><li>**EXAMPLE:** the input string "%adderall%" matches concept_names like: "Adderall"; "Adderall Pill"; "Adderall Oral Product"; "Amphetamine 3.75 MG/ML / Dextroamphetamine 3.75 MG/ML [Adderall]".</li></ul>
[Wildcard Match + Children](https://gist.github.com/callahantiff/523cb25f5e5c72a3361f4498a4fabb9b/raw/source_code_child.sql) | **DEF:** Wildcard match input strings to concept_names in the OMOP CONCEPT table. The immediate children of the matched concept_names are then retrieved from the OMOP CONCEPT_ANCESTOR table.
[Wildcard Match + All Descendants](https://gist.github.com/callahantiff/523cb25f5e5c72a3361f4498a4fabb9b/raw/source_code_desc.sql) | **DEF:** Wildcard match input strings to concept_names in the OMOP CONCEPT table. All descendants of the matched synonym_concept_names are then retrieved from the OMOP CONCEPT_ANCESTOR table.
[Concept Synonym Wildcard Match (CSWM)](https://gist.github.com/callahantiff/523cb25f5e5c72a3361f4498a4fabb9b/raw/concept_synonym_wild.sql) | **DEF:** Wildcard match input strings to synonym_concept_names in the OMOP CONCEPT_SYNONYM table and then retrieve wildcard matches between the input string and all synonyms to concept_names in the OMOP CONCEPT table. <br><br><ul><li>**EXAMPLE:** the input string "%adderall%" matches concept_names like: "Adderall 10mg tablets (Imported (United States))" and "Amphetamine 2.5 MG / Dextroamphetamine 2.5 MG [Adderall XR]".</li></ul>
[Concept Synonym Wildcard Match + Children (CSWM_Child)](https://gist.github.com/callahantiff/523cb25f5e5c72a3361f4498a4fabb9b/raw/concept_synonym_child_wild.sql) | **DEF:** Wildcard match input strings to synonym_concept_names in the OMOP CONCEPT_SYNONYM table and then retrieve wildcard matches between the input string and all synonyms to concept_names in the OMOP CONCEPT table. The immediate children of the matched synonym_concept_names are then retrieved from the OMOP CONCEPT_ANCESTOR table. <br><br><ul><li>**EXAMPLE:** the input string "%adderall%" matches concept_names like: "Dextroamphetamine 10 MG Oral Tablet [Adderall]" and "Amphetamine / Dextroamphetamine Oral Tablet [Adderall]"</li></ul>
[Concept Synonym Wildcard Match + All Descendants (CSWM_Desc)](https://gist.github.com/callahantiff/523cb25f5e5c72a3361f4498a4fabb9b/raw/concept_synonym_desc_wild.sql) | **DEF:** Wildcard match input strings to synonym_concept_names in the OMOP CONCEPT_SYNONYM table and then retrieve wildcard matches between the input string and all synonyms to concept_names in the OMOP CONCEPT table. All descendants of the matched synonym_concept_names are then retrieved from the OMOP CONCEPT_ANCESTOR table. <br><br><ul><li>**EXAMPLE:** the input string "%adderall%" matches concept_names like: "Amphetamine 2.5 MG / Dextroamphetamine 2.5 MG Extended Release Oral Capsule [Adderall XR] Box of 100"</li></ul>
**APPROACH 2** | **Exact matching input strings to OMOP CDM concept_codes** |
[Exact Match](https://gist.github.com/callahantiff/523cb25f5e5c72a3361f4498a4fabb9b/raw/exact_match.sql) | **DEF:** Exact match input strings to concept_names in the OMOP CONCEPT table. <br><br><ul><li>**EXAMPLE** the input string "adderall" matches concept_names like: "adderall"; "Adderall"; and "ADDERALL".</li></ul>
[Exact Match + Children](https://gist.github.com/callahantiff/523cb25f5e5c72a3361f4498a4fabb9b/raw/source_code_child.sql) | **DEF:** Exact match input strings to concept_names in the OMOP CONCEPT table. The immediate children of the matched concept_names are then retrieved from the OMOP CONCEPT_ANCESTOR table.
[Exact Match + All Descendants](https://gist.github.com/callahantiff/523cb25f5e5c72a3361f4498a4fabb9b/raw/source_code_desc.sql) | **DEF:** Exact match input strings to concept_names in the OMOP CONCEPT table. All descendants of the matched synonym_concept_names are then retrieved from the OMOP CONCEPT_ANCESTOR table.
[Concept Synonym Exact Match (CSEM)](https://gist.github.com/callahantiff/523cb25f5e5c72a3361f4498a4fabb9b/raw/concept_synonym_exact.sql) | **DEF:** Exact match input strings to synonym_concept_names in the OMOP CONCEPT_SYNONYM table and then retrieve exact matches between the input string and all synonyms to concept_names in the OMOP CONCEPT table. <br><br><ul><li>**EXAMPLE:** the input string "adderall" matches concept_names like: "adderall"; "Adderall"; and "ADDERALL".</li></ul>
[Concept Synonym Exact Match + Children (CSEM_Child)](https://gist.github.com/callahantiff/523cb25f5e5c72a3361f4498a4fabb9b/raw/concept_synonym_child_exact.sql) | **DEF:** Exact match input strings to synonym_concept_names in the OMOP CONCEPT_SYNONYM table and then retrieve exact matches between the input string and all synonyms to concept_names in the OMOP CONCEPT table. The immediate children of the matched synonym_concept_names are then retrieved from the OMOP CONCEPT_ANCESTOR table. <br><br><ul><li>**EXAMPLE:** the input string "adderall" matches concept_names like: "adderall"; "Adderall"; and "ADDERALL".</li></ul>
[Concept Synonym Exact Match + All Descendants (CSEM_Desc)](https://gist.github.com/callahantiff/523cb25f5e5c72a3361f4498a4fabb9b/raw/concept_synonym_desc_exact.sql) | **DEF:** Exact match input strings to synonym_concept_names in the OMOP CONCEPT_SYNONYM table and then retrieve exact matches between the input string and all synonyms to concept_names in the OMOP CONCEPT table. All descendants of the matched synonym_concept_names are then retrieved from the OMOP CONCEPT_ANCESTOR table. <br><br><ul><li>**EXAMPLE:** the input string "adderall" matches concept_names like:  "adderall"; "Adderall"; and "ADDERALL".</li></ul>
**APPROACH 3** | **Mapping OMOP CDM concept_codes to a Standardized vocabulary code** |
[Standard Terms (2)](https://gist.github.com/callahantiff/523cb25f5e5c72a3361f4498a4fabb9b/raw/standard_terms.sql) | **DEF:** concept_codes that were retrieved from exact or wildcard matches are mapped to an RxNorm concept_id via the "Maps to" relationship in the OMOP CONCEPT_RELATIONSHIP table.
[Standard Terms Children (3)](https://gist.github.com/callahantiff/523cb25f5e5c72a3361f4498a4fabb9b/raw/standard_terms_child.sql) | **DEF:** concept_codes that were retrieved from exact or wildcard matches are mapped to an RxNorm concept_id via the "Maps to" relationship in the OMOP CONCEPT_RELATIONSHIP table. The immediate children of the mapped RxNorm concept_codes are retrieved from the CONCEPT_ANCESTOR table.
[Standard Terms Desc (4)](https://gist.github.com/callahantiff/523cb25f5e5c72a3361f4498a4fabb9b/raw/standard_terms_desc.sql) | **DEF:** concept_codes that were retrieved from exact or wildcard matches are mapped to an RxNorm concept_id via the "Maps to" relationship in the OMOP CONCEPT_RELATIONSHIP table. All descendants of the mapped RxNorm concept_codes are retrieved from the CONCEPT_ANCESTOR table. 
____

## Mapping Verification Task
____

As you might expect, some of the approaches described in **Table 1** above, yield false positive positives that we'd like to not carry forward to the code set generation task. 

- [ ] Number and type of pharmacy students ([plan draft](https://paper.dropbox.com/doc/PheKnowVec-Code-Set-Verification-Medications--AcIn9GXxgH0lhU4jh21C54E_AQ-9mN6J3C89LRrZxt1RVeGy) -- note that this document is under construction)
- [ ] Number and type of medical students ([plan draft](https://paper.dropbox.com/doc/PheKnowVec-Code-Set-Verification-Conditions-Observations-Measurements-and-Procedures--AcJJjTf65JJDj87j1KUFKpzMAQ-9PCoXwAU8LsY7xvgebofb) -- note that this document is under construction)

____
## Code Set Descriptions
____

Once the approaches to mapping source strings have been vetted, we can code sets for each phenotype. There are several approaches that can be taken when completing this task (see [Table 2](#code-set-descriptions)). Currently, there are 6 different clinical code sets and 8 different ontology code sets. These code sets are shown in Table 2.

**Table 2.** Clinical and Ontological Code Sets.

Code Set | Description
:--: | --
**SET 1** | **CLINICAL CODE SETS** |
Original | These code sets are comprised of all codes and strings provided in the original eMERGE phenotypes. <br><br><ul><li>Codes (e.g. ICD9CM 314.00; CPT 76003)</li><li>Strings (e.g. "levaquin", "dermatitis")</li></ul>When a string is provided, each single-word string and all reasonable permutations of multi-word strings are wildcard pattern matched using OHDSI vocabulary mappings against all OMOP vocabularies. Additional vetting is needed to map strings to OMOP concepts (see Table 1 above for details).
Original - KE | These code sets were created from manual domain expert review of all of the codes in the <b>Original code sets</b>.
OMOP SV: No Descendants | These code sets were created from the <b>Original code sets</b> by using the OHDSI mappings to map source codes to standard OMOP vocabularies within each clinical domain.
OMOP SV - KE: No Descendants | These code sets were created from the <b>Original - KE code sets</b> by using the OHDSI mappings to map source codes to standard OMOP vocabularies within each clinical domain.
OMOP SV: All Descendants | These code sets are like the <b>SV: No Descendants code sets</b>, but also include all descendants of the mapped codes.
OMOP SV - KE: All Descendants | These code sets are like the <b>SV - KE: No Descendants code sets</b>, but also include all descendants of the mapped codes.
**SET 2** | **ONTOLOGY CODE SETS** |
OBO-EM: No Descendants | These code sets were created from all ontology terms with an exact match between a database cross-reference ([DbXRef](https://owlcollab.github.io/oboformat/doc/GO.format.obo-1_4.html#S.2.2.3)) and clinical code or between a clinical code's label and synonym and an ontology term's label, definition, or synonym to codes in the <b>OMOP SV: No Descendants code sets</b>.
OBO-EM - KE: No Descendants | These code sets were created from all ontology terms with an exact match between a [DbXRef](https://owlcollab.github.io/oboformat/doc/GO.format.obo-1_4.html#S.2.2.3) and clinical code or between a clinical code's label and synonym and an ontology term's label, definition, or synonym to codes in the <b>OMOP SV - KE: No Descendants code sets</b>.
OBO-EM: All Descendants | These code sets were created from all ontology terms with an exact match between a [DbXRef](https://owlcollab.github.io/oboformat/doc/GO.format.obo-1_4.html#S.2.2.3) and clinical code or between a clinical code's label and synonym and an ontology terms's label, definition, or synonym to codes in the <b>OMOP SV: All Descendants code sets</b>.
OBO-EM - KE: All Descendants | These code sets were created from all ontology terms with an exact match between a [DbXRef](https://owlcollab.github.io/oboformat/doc/GO.format.obo-1_4.html#S.2.2.3)  and clinical code or between a clinical term's label and synonym and an ontology term's label, definition, or synonym to codes in the <b>OMOP SV - KE: All Descendants code sets</b>.
OBO-EM+MM: No Descendants | These code sets are like <b>OBO-EM: No Descendants code sets</b>, but also include all manually generated mappings between ontology terms and clinical codes.
OBO-EM+MM - KE: No Descendants | These code sets are like <b>OBO-EM - KE: No Descendants code sets</b>, but also include all manually generated mappings between ontology terms and clinical codes.
OBO-EM+MM: All Descendants | These code sets are like <b>OBO-EM: All Descendants code sets</b>, but also include all manually generated mappings between ontology terms and clinical codes.
OBO-EM+MM - KE: All Descendants | These code sets are like <b>OBO-EM - KE: All Descendants code sets</b>, but also include all manually generated mappings between ontology terms and clinical codes.

**Acronyms**: **SV** (standard vocabulary); **KE** (knowledge engineered); **OBO** (open biomedical ontology); **EM** (exact match); **MM** (manually mapped; includes clinical codes mapped to a single ontology term and manually constructed mappings (i.e. a manual mapping created between one ST clinical code and two or more ontology terms using a _intersection_of()_, _union_of()_, or _disjoint_from()_ constructors).  
______

_Return to [Menu](#code-set-information)_