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

* **ADHD** ([Dashboard](https://docs.google.com/spreadsheets/d/1yF-sXVIY5Bzsq9fIR765e4xPcQmmsWn7nXrDZu46uMg/edit#gid=0); [Code Sets](https://drive.google.com/open?id=1jD7hnGGYDuCnh1Fu7dN29xizgwlQIX3z))
   * [x] Drug

 * **Appendicitis** ([Dashboard](https://docs.google.com/spreadsheets/d/107L3S9WCmhAyHBTf0757ZYvjOoLckIf0yCj4WblEVk8/edit#gid=0); [Code Sets](https://drive.google.com/open?id=1Em3Zf7HeHGs8hkclmf3xTtwKcITDfB-w))
   * [x] Condition
   * [x] Drug
   * [x] Observation (no standard codes) 

 * **Crohn's Disease** ([Dashboard](https://docs.google.com/spreadsheets/d/1iA7GrCp4mKEqaLkZpS8JovYDn0djhBjPr4Ri1RRyDhY/edit#gid=0); [Code Sets](https://drive.google.com/open?id=1BEcRczWN2EqlojfSVkSs5LHUPVxo0C08))
   * [ ] Condition (cswm and csem -- GBQ timing out; working on solution)
   * [x] Drug

 * **Hypothyroidism** ([Dashboard](https://docs.google.com/spreadsheets/d/1TVDeDvh1lsDm_ZB_EMa_XUMOQE5oNtOM_NgKA1W6kW0/edit#gid=0); [Code Sets](https://drive.google.com/open?id=1Nrc-36MwJ_vZj1JiRBiPGrhPvhc6kDKm))
   * [X] Condition
   * [x] Drug
   * [x] Measurement
   * [x] Observation (no standard codes) 
   * [x] Procedure

 * **Peanut Allergy** ([Dashboard](https://docs.google.com/spreadsheets/d/1KkCWi_KEjvKKvtnJixjgDlTQkv8vm-ljzPG-9oy9cJc/edit#gid=0); [Code Sets](https://drive.google.com/open?id=1v71bgKnKNVZOeJ1x8jIhwq-jtP_4RXrn))
   * [ ] Condition
   * [ ] Measurement
   * [ ] Observation
   * [ ] Procedure

 * **Steroid-Induced Osteonecrosis** ([Dashboard](https://docs.google.com/spreadsheets/d/1ULgyePGZD1AVcef89XYPvdhjs21QqT3nR4c9jX_egwg/edit#gid=0); [Code Sets](https://drive.google.com/open?id=17nJx18n_JIc-zP0VD1CuVxyyhiMv4cXZ))
   * [ ] Condition
   * [ ] Drug
   * [ ] Measurement
   * [ ] Observation
   * [ ] Procedure

 * **Systemic Lupus Erythematosus** ([Dashboard](https://docs.google.com/spreadsheets/d/19CogiNlkHPjUcD6M-oUiw0kmEdO3hLlLzSeV2O2GWZ4/edit#gid=0); [Code Sets](https://drive.google.com/open?id=1GCbK5tMxFMX7XesMHmdHi1zvyi50AaWe))
    * [ ] Condition
    * [ ] Drug
    * [ ] Measurement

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