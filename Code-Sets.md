# Converting Phenotype Definitions to Computable Code Sets

An eMERGE phenotype usually includes a word document or a PDF that describes the clinical logic utilized when identifying patients that a specific disease. In most cases, the author of the phenotype provides a list of clinical codes (i.e. ICD9, SNOMED, RxNorm) and some logic or rules that are used to identify specific sets of patients. In the absence of a code, a string or descriptive phrase is usually provided (i.e. "adderall", "history of appendicitis"). In these situations, the string must then be mapped onto a code in a clinical terminology. While this may initially seem like a trivial task, the lack of specificity requires several important decisions be made.

For example, see the table below for two simple ways that one could try and map "adderall" to a `concept_code` in one of the vocabularies recognized by the [OMOP common data model](https://www.ohdsi.org/data-standardization/the-common-data-model/).

Input String | Query Approach | Results | Example Results
:--: | -- | :--: | -- 
adderall | Wildcard match:<br><br> `WHEN lower(c.concept_name) LIKE "%adderall%" THEN "adderall"` | 352 | <br><ul><li> `SNOMED:15846811000001101` - Adderall XR 30mg capsules (Imported (United States)) </li><li> `NDC:54868367402` - Amphetamine aspartate 2.5 MG / Amphetamine Sulfate 2.5 MG / Dextroamphetamine saccharate 2.5 MG / Dextroamphetamine Sulfate 2.5 MG Oral Tablet [Adderall] </li></ul>
adderall | Exact match:<br><br> `WHEN lower(c.concept_name) LIKE "adderall" THEN "adderall"` | 4 | <br><ul><li> `SPL:2ea20fcc-3a59-4b9b-9b90-9da0d2bf219d` - Adderall  </li><li> `RxNorm:84815` - Adderall </li></ul>

To choose the best approach when mapping input source strings, we must understand what all of the different approaches are and how/why they differ. This page will document our results when exploring these different representations. The different methods for mapping strings to codes are shown in [Table 1](https://github.com/callahantiff/PheKnowVec/wiki/Code-Sets#mapping-source-strings-to-concept-codes). The phenotypes that contain input strings, organized by clinical domain, are shown below.

**Code Set Queries**  
The queries used to generate the code sets described below can be found [here](https://gist.github.com/callahantiff/523cb25f5e5c72a3361f4498a4fabb9b).

**Code Set Data**  
Data for all code sets by phenotype can be found [here](https://drive.google.com/drive/folders/157bvdZkm70ppKc20vQKI4gwJwIJ8CYGc?usp=sharing). This directory contains a sub-directory for each phenotype and within it are separate spreadsheets for each of the 24 code sets described above. A code set is only generated for those phenotypes and clinical domains included in the table below that have at least 1 valid occurrence in either database.

* **ADHD** ([Dashboard](https://docs.google.com/spreadsheets/d/1yF-sXVIY5Bzsq9fIR765e4xPcQmmsWn7nXrDZu46uMg/edit#gid=0); [Code Sets](https://drive.google.com/open?id=1jD7hnGGYDuCnh1Fu7dN29xizgwlQIX3z))
 * **Appendicitis** ([Dashboard](https://docs.google.com/spreadsheets/d/107L3S9WCmhAyHBTf0757ZYvjOoLckIf0yCj4WblEVk8/edit#gid=0); [Code Sets](https://drive.google.com/open?id=1Em3Zf7HeHGs8hkclmf3xTtwKcITDfB-w))
 * **Crohn's Disease** ([Dashboard](https://docs.google.com/spreadsheets/d/1iA7GrCp4mKEqaLkZpS8JovYDn0djhBjPr4Ri1RRyDhY/edit#gid=0); [Code Sets](https://drive.google.com/open?id=1BEcRczWN2EqlojfSVkSs5LHUPVxo0C08))
 * **Hypothyroidism** ([Dashboard](https://docs.google.com/spreadsheets/d/1TVDeDvh1lsDm_ZB_EMa_XUMOQE5oNtOM_NgKA1W6kW0/edit#gid=0); [Code Sets](https://drive.google.com/open?id=1Nrc-36MwJ_vZj1JiRBiPGrhPvhc6kDKm))
 * **Peanut Allergy** ([Dashboard](https://docs.google.com/spreadsheets/d/1KkCWi_KEjvKKvtnJixjgDlTQkv8vm-ljzPG-9oy9cJc/edit#gid=0); [Code Sets](https://drive.google.com/open?id=1v71bgKnKNVZOeJ1x8jIhwq-jtP_4RXrn))
 * **Steroid-Induced Osteonecrosis** ([Dashboard](https://docs.google.com/spreadsheets/d/1ULgyePGZD1AVcef89XYPvdhjs21QqT3nR4c9jX_egwg/edit#gid=0); [Code Sets](https://drive.google.com/open?id=17nJx18n_JIc-zP0VD1CuVxyyhiMv4cXZ))
 * **Systemic Lupus Erythematosus** ([Dashboard](https://docs.google.com/spreadsheets/d/19CogiNlkHPjUcD6M-oUiw0kmEdO3hLlLzSeV2O2GWZ4/edit#gid=0); [Code Sets](https://drive.google.com/open?id=1GCbK5tMxFMX7XesMHmdHi1zvyi50AaWe))

______
### Code Set Information   
* [Mapping Source Strings to Concept Codes](#mapping-source-strings-to-concept-codes)
* [Verification Task](#mapping-verification-task)
____

## Mapping Source Strings to Concept Codes

**Table 1.** Methods for deriving code sets from input source strings.

Approach | Description
-- | --
**APPROACH 1** | **Näive wildcard matching input strings to OMOP CDM concept_codes** |
[Wildcard Match](https://gist.github.com/callahantiff/523cb25f5e5c72a3361f4498a4fabb9b/raw/source_string_match.sql) | **DEF:** Wildcard match input strings to concept_names in the OMOP CONCEPT table. <br><br><ul><li>**EXAMPLE:** the input string "%adderall%" matches concept_names like: "Adderall"; "Adderall Pill"; "Adderall Oral Product"; "Amphetamine 3.75 MG/ML / Dextroamphetamine 3.75 MG/ML [Adderall]".</li></ul>
[Wildcard Match + Children](https://gist.github.com/callahantiff/523cb25f5e5c72a3361f4498a4fabb9b/raw/source_code_child.sql) | **DEF:** Wildcard match input strings to concept_names in the OMOP CONCEPT table. The immediate children of the matched concept_names are then retrieved from the OMOP CONCEPT_ANCESTOR table.
[Wildcard Match + All Descendants](https://gist.github.com/callahantiff/523cb25f5e5c72a3361f4498a4fabb9b/raw/source_code_desc.sql) | **DEF:** Wildcard match input strings to concept_names in the OMOP CONCEPT table. All descendants of the matched synonym_concept_names are then retrieved from the OMOP CONCEPT_ANCESTOR table.
[Concept Synonym Wildcard Match (CSWM)](https://gist.github.com/callahantiff/523cb25f5e5c72a3361f4498a4fabb9b/raw/concept_synonym.sql) | **DEF:** Wildcard match input strings to synonym_concept_names in the OMOP CONCEPT_SYNONYM table and then retrieve wildcard matches between the input string and all synonyms to concept_names in the OMOP CONCEPT table. <br><br><ul><li>**EXAMPLE:** the input string "%adderall%" matches concept_names like: "Adderall 10mg tablets (Imported (United States))" and "Amphetamine 2.5 MG / Dextroamphetamine 2.5 MG [Adderall XR]".</li></ul>
[Concept Synonym Wildcard Match + Children (CSWM_Child)](https://gist.github.com/callahantiff/523cb25f5e5c72a3361f4498a4fabb9b/raw/concept_synonym_child.sql) | **DEF:** Wildcard match input strings to synonym_concept_names in the OMOP CONCEPT_SYNONYM table and then retrieve wildcard matches between the input string and all synonyms to concept_names in the OMOP CONCEPT table. The immediate children of the matched synonym_concept_names are then retrieved from the OMOP CONCEPT_ANCESTOR table. <br><br><ul><li>**EXAMPLE:** the input string "%adderall%" matches concept_names like: "Dextroamphetamine 10 MG Oral Tablet [Adderall]" and "Amphetamine / Dextroamphetamine Oral Tablet [Adderall]"</li></ul>
[Concept Synonym Wildcard Match + All Descendants (CSWM_Desc)](https://gist.github.com/callahantiff/523cb25f5e5c72a3361f4498a4fabb9b/raw/concept_synonym_desc.sql) | **DEF:** Wildcard match input strings to synonym_concept_names in the OMOP CONCEPT_SYNONYM table and then retrieve wildcard matches between the input string and all synonyms to concept_names in the OMOP CONCEPT table. All descendants of the matched synonym_concept_names are then retrieved from the OMOP CONCEPT_ANCESTOR table. <br><br><ul><li>**EXAMPLE:** the input string "%adderall%" matches concept_names like: "Amphetamine 2.5 MG / Dextroamphetamine 2.5 MG Extended Release Oral Capsule [Adderall XR] Box of 100"</li></ul>
**APPROACH 2** | **Exact matching input strings to OMOP CDM concept_codes** |
[Exact Match](https://gist.github.com/callahantiff/523cb25f5e5c72a3361f4498a4fabb9b/raw/source_string_match.sql) | **DEF:** Exact match input strings to concept_names in the OMOP CONCEPT table. <br><br><ul><li>**EXAMPLE** the input string "adderall" matches concept_names like: "adderall"; "Adderall"; and "ADDERALL".</li></ul>
[Exact Match + Children](https://gist.github.com/callahantiff/523cb25f5e5c72a3361f4498a4fabb9b/raw/source_code_child.sql) | **DEF:** Exact match input strings to concept_names in the OMOP CONCEPT table. The immediate children of the matched concept_names are then retrieved from the OMOP CONCEPT_ANCESTOR table.
[Exact Match + All Descendants](https://gist.github.com/callahantiff/523cb25f5e5c72a3361f4498a4fabb9b/raw/source_code_desc.sql) | **DEF:** Exact match input strings to concept_names in the OMOP CONCEPT table. All descendants of the matched synonym_concept_names are then retrieved from the OMOP CONCEPT_ANCESTOR table.
[Concept Synonym Exact Match (CSEM)](https://gist.github.com/callahantiff/523cb25f5e5c72a3361f4498a4fabb9b/raw/concept_synonym.sql) | **DEF:** Exact match input strings to synonym_concept_names in the OMOP CONCEPT_SYNONYM table and then retrieve exact matches between the input string and all synonyms to concept_names in the OMOP CONCEPT table. <br><br><ul><li>**EXAMPLE:** the input string "adderall" matches concept_names like: "adderall"; "Adderall"; and "ADDERALL".</li></ul>
[Concept Synonym Exact Match + Children (CSEM_Child)](https://gist.github.com/callahantiff/523cb25f5e5c72a3361f4498a4fabb9b/raw/concept_synonym_child.sql) | **DEF:** Exact match input strings to synonym_concept_names in the OMOP CONCEPT_SYNONYM table and then retrieve exact matches between the input string and all synonyms to concept_names in the OMOP CONCEPT table. The immediate children of the matched synonym_concept_names are then retrieved from the OMOP CONCEPT_ANCESTOR table. <br><br><ul><li>**EXAMPLE:** the input string "adderall" matches concept_names like: "adderall"; "Adderall"; and "ADDERALL".</li></ul>
[Concept Synonym Exact Match + All Descendants (CSEM_Desc)](https://gist.github.com/callahantiff/523cb25f5e5c72a3361f4498a4fabb9b/raw/concept_synonym_desc.sql) | **DEF:** Exact match input strings to synonym_concept_names in the OMOP CONCEPT_SYNONYM table and then retrieve exact matches between the input string and all synonyms to concept_names in the OMOP CONCEPT table. All descendants of the matched synonym_concept_names are then retrieved from the OMOP CONCEPT_ANCESTOR table. <br><br><ul><li>**EXAMPLE:** the input string "adderall" matches concept_names like:  "adderall"; "Adderall"; and "ADDERALL".</li></ul>

____

## Mapping Verification Task
____

As you might expect, some of the approaches described in **Table 1** above, yield false positive positives that we'd like to not carry forward to the code set generation task. 

- [x] Description of drug string to source code mapping task ([here](https://paper.dropbox.com/doc/PheKnowVec-Code-Set-Verification-Medications--AcIn9GXxgH0lhU4jh21C54E_AQ-9mN6J3C89LRrZxt1RVeGy))
- [x] Description of condition, measurement, observation, and procedure strings to source code mapping task ([here](https://paper.dropbox.com/doc/PheKnowVec-Code-Set-Verification-Conditions-Observations-Measurements-and-Procedures--AcJJjTf65JJDj87j1KUFKpzMAQ-9PCoXwAU8LsY7xvgebofb))

______

_Return to [Menu](#code-set-information)_