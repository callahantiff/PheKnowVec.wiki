## PheKnowVec: A Novel Approach to Computational Phenotyping

### Manuscript Milestones
- [Project Completion Milestone](https://github.com/callahantiff/PheKnowVec/milestone/1)
- [String to Source Code Mapping Verification Milestone](https://github.com/callahantiff/PheKnowVec/milestone/2)

### Proposed Journal:  
- [JAMIA](https://academic.oup.com/jamia)  
- [Lancet Digital Medicine](http://sci.scientific-direct.net/c/1565166/35ab82841a3d4de1/2)
- [Nature Digital Medicine](https://www.nature.com/npjdigitalmed)

### Documents Linked to Outline  
- [Manuscript Outline](https://docs.google.com/document/d/176aeEbi8oXIXYg0993qV1DG-oJDhYgfkzxJSbrWXg2U/edit)
- [eMERGE phenotype definition rules](https://github.com/callahantiff/PheKnowVec/wiki/Phenotypes)  
- [eMERGE phenotype code sets](https://docs.google.com/spreadsheets/d/1ufcJQc5D6Gs9i9kuPbavRUYxM2h0hDT1aW0RxHkNLNc/edit#gid=0)

***

## Overview
  * [Motivation](#motivation)  
  * [Approach](#approach)
    - [Data Sources](#data-sources) 
    - [Phenotype Definitions](#phenotype-definitions)
    - [Code Sets](#code-sets) 
    - [Code Set Mapping](#code-set-mapping) 
    - [Experiments](#experiments)
    
<br>

### Motivation
Computational phenotyping (CP) leverages predefined sets of clinical concepts (e.g., diagnoses, medications, procedures, and laboratory test codes) to identify patients with and without a condition. CP approaches have great potential to aid in diagnosis, prognosis, therapeutic decision-making, and identification of mechanisms or novel biomarkers.  

**Existing methods face three unsolved barriers:**  
1. CP definitions may have limited generalizability because they are tailored to specific source vocabularies or hospital systems.  
2. CP definitions may lack translational relevance because they primarily rely on clinical data requiring additional mapping to incorporate, for example, molecular or physiologic data.  
3. CP definitions may lack scalability because the current process for creating definitions is a time-consuming, iterative process requiring both domain expertise and external validation.  

**How can we solve these problems?**  
PheKnowVec is a novel method for deriving, implementing, and validating CPs that addresses these barriers by:
- The mapping of source vocabularies to standardized clinical terminology concepts, like those in the Observational Medical Outcomes Partnership (OMOP) common data model.  
- The mapping of standardized clinical terminology concepts to linked open data, such as biomedical ontologies, has been shown to significantly improve the process of integrating and incorporating sources of non-clinical data.  
- Embedding methods, which convert large complex heterogeneous data into scalable compressed vectors without semantic information loss, have successfully solved a wide range of problems in the biomedical domain. 

<br>

### Approach  
We define the following terms, which will be used throughout this section:
- **Phenotype Definition Rules:** the logic that underlies the definitions of a clinical phenotype (e.g., must have two occurrences of abnormally elevated eosinophil counts within 1 month).  
- **Phenotype Code Sets:** the clinical concepts (i.e., diagnoses, medications, and laboratory tests, and procedure codes) that are used in the definition rules of each phenotype. There are two types of code sets (see the [Code Sets](#code-sets) section for more information):
  - **Clinical code set:** derived by mapping the source vocabulary (SV) codes defined in an eMERGE phenotype to codes in a OMOP common data model standardized terminology (ST).  
  - **Ontology code set:** derived by mapping codes from the OMOP standardized terminologies to codes in a Open Biomedical Ontology (OBO).

<br>

#### Data Sources  
The experiments described below will be evaluated using two independent datasets:
1. The first dataset contains pediatric data and was extracted from a de-identified database built using data from the Children’s Hospital Colorado (CHCO). The CHCO De-ID data conforms to the structure defined by the Pediatric Learning Health System OMOP common data model version 5.
2. The second dataset contains adult intensive care data built using data from the MIMIC III database that has also been standardized to the OMOP common data model version 5.3 (MIMICIII-OMOP).

All diagnoses, medications, laboratory tests, and procedures in the current build of each dataset will be considered for analysis. All patients whose record contained at least 1 code in at least 1 of the defined code sets will be included in the analysis. Use of this data was approved by the Colorado Multiple Institutional Review Board (protocol # 15-0445).

<br>

### Phenotype Definitions  
We will use all phenotypes appropriate for implementation in pediatric and adult populations from the eMERGE network's [Phenotype KnowledgeBase](https://phekb.org/) (n=9). [Table 1](https://github.com/callahantiff/PheKnowVec/wiki/Initial-Manuscript%3A-Analysis-and-Evaluation-Plan/_edit#phenotype-definitions) provides an overview of the clinical domains and source vocabularies that are used in each of the phenotypes.  

Additional information on the phenotypes listed below can be found within these documents:
- [eMERGE Phenotype Definitions](https://github.com/callahantiff/PheKnowVec/wiki/Phenotypes)  
- [eMERGE Phenotype Code Sets](https://docs.google.com/spreadsheets/d/1ufcJQc5D6Gs9i9kuPbavRUYxM2h0hDT1aW0RxHkNLNc/edit#gid=0)   

<br> 

**TABLE 1.** The eMERGE phenotypes selected for use in the PheKnowVec experiments.   

Phenotypes | Diagnoses | Medications | Lab Tests | Procedures | Problem Lists | Diagnoses Vocab | Medications Vocab | Lab Tests Vocab | Procedures Vocab | Problem List Vocab | NLP Required | Phenotype Definition | Case Definition | Control Definition
-- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | --
ADHD | TRUE | TRUE | FALSE | FALSE | FALSE | ICD9-CM | String | --- | --- | --- | FALSE | FALSE | TRUE | TRUE
Appendicitis | TRUE | TRUE | FALSE | TRUE | FALSE | ICD9-CM | String | --- | CPT | --- | FALSE | TRUE | TRUE | TRUE
Crohn's Disease | TRUE | TRUE | FALSE | FALSE | FALSE | ICD9-CM | String | --- | --- | --- | FALSE | FALSE | TRUE | TRUE
Hypothyroidism | TRUE | TRUE | TRUE | TRUE | FALSE | ICD9-CM | String | String | CPT | --- | FALSE | TRUE | TRUE | TRUE
Peanut allergy | TRUE | FALSE | TRUE | TRUE | FALSE | String | --- | String | String | --- | FALSE | FALSE | TRUE | FALSE
Sickle Cell Disease | TRUE | FALSE | FALSE | FALSE | FALSE | ICD9-CM | --- | --- | --- | --- | FALSE | TRUE | TRUE | FALSE
Sleep Apnea | TRUE | FALSE | FALSE | FALSE | FALSE | ICD9-CM | --- | --- | --- | --- | FALSE | FALSE | TRUE | FALSE
Steroid-Induced Osteonecrosis | TRUE | TRUE | FALSE | TRUE | FALSE | ICD9-CM | String | --- | CPT | --- | FALSE | TRUE | TRUE | TRUE
Systemic Lupus Erythematosus | TRUE | TRUE | TRUE | FALSE | FALSE | ICD9-CM | String | String | --- | --- | FALSE | FALSE | TRUE | TRUE  

<br><br> 

### Code Sets
Code sets will be created for condition, medication, laboratory, and procedure concepts using a similar approach as [Hripcsak et al., 2018](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC6289550/). Queries to generate code sets can be found [here](https://gist.github.com/callahantiff/523cb25f5e5c72a3361f4498a4fabb9b). There are several important definitions to keep in mind when interpreting the table below: 
- <u>Knowledge Engineered (KE)</u>: The set of vocabulary codes were vetted by a domain expert 
- <u>Self</u>: The vocabulary code without any child or descendant codes
- <u>Children</u>: The vocabulary code with its immediate children only
- <u>Descendants</u>: The vocabulary code with all of its descendants

For example, the code for "Anomaly of chromosome pair 21" has the following 9 children and 18 descendants:

Codes | Child | Descendant
-- | :--: | :--:
Partial trisomy of chromosome 21 | X | X
Anomaly of chromosome pair 21 |   | X
Fetus with complete trisomy 21 syndrome |   | X
Transient abnormal myelopoiesis co-occurrent with Down syndrome |   | X
Trisomy 21- meiotic nondisjunction |   | X
Partial trisomy 21 in Down's syndrome | X | X
Ring chromosome 21 syndrome | X | X
Deletion of part of chromosome 21 | X | X
Myeloid leukaemia co-occurrent with Down syndrome |   | X
21q partial trisomy syndrome | X | X
Complete monosomy 21 syndrome | X | X
Translocation Down syndrome | X | X
Periodontitis co-occurrent with Down syndrome |   | X
Dementia co-occurrent and due to Down syndrome |   | X
Trisomy 21- mitotic nondisjunction mosaicism | X | X
21q partial monosomy syndrome |   | X
Complete trisomy 21 syndrome | X | X
21q partial distal trisomy syndrome |   | X

<br> 

**TABLE 2.** Code sets used in PheKnowVec experiments.  
 
<!DOCTYPE html>
<html>
<head>
</head>
<body>
<table>
  <tr>
    <th>Code Set</th>
    <th>Match Type</th>
    <th>Knowledge</th>
    <th>Count</th>
    <th>Description</th>
    <th>Self</th>
    <th>Child</th>
    <th>Descendants</th>
  </tr>
  <tr>
    <td align="center" rowspan="6">Source Vocabularies</td>
    <td align="center" rowspan="3">Exact</td>
    <td align="center">None</td>
    <td align="center">3</td>
    <td align="left", rowspan="3">These code sets are comprised of all codes and strings provided by the eMERGE phenotype authors. When a string is provided, each single-word string is exact matched to concepts in the OMOP concept table.</td>
    <td align="center">X</td>
    <td align="center">X</td>
    <td align="center">X</td>
  </tr>
  <tr>
    <td align="center">Synonyms</td>
    <td align="center">3</td>
    <td align="center">X</td>
    <td align="center">X</td>
    <td align="center">X</td>
  </tr>
    <tr>
    <td align="center">Domain Expert</td>
    <td align="center">3</td>
    <td align="center">X</td>
    <td align="center">X</td>
    <td align="center">X</td>
  </tr>
   <tr>
    <td align="center" rowspan="3">Fuzzy</td>
    <td align="center">None</td>
    <td align="center">3</td>
    <td align="left". rowspan="3">These code sets are comprised of all codes and strings provided by the eMERGE phenotype authors. When a string is provided, each single-word string is wildcard matched to concepts in the OMOP concept table.</td>
    <td align="center">X</td>
    <td align="center">X</td>
    <td align="center">X</td>
  </tr>
  <tr>
    <td align="center">Synonyms</td>
    <td align="center">3</td>
    <td align="center">X</td>
    <td align="center">X</td>
    <td align="center">X</td>
  </tr>
    <tr>
    <td align="center">Domain Expert</td>
    <td align="center">3</td>
    <td align="center">X</td>
    <td align="center">X</td>
    <td align="center">X</td>
  </tr>  
  <tr>
    <td align="center" rowspan="6">Standard Terminologies</td>
    <td align="center" rowspan="3">Exact</td>
    <td align="center">None</td>
    <td align="center">3</td>
    <td align="left", rowspan="3">These code sets are comprised by using the OMOP <i>concept_relationship</i> table to map source vocabulary codes from the <b>source vocabulary - exact</b> code set to codes in specific standard terminologies.<br>The following standard terminologies will be used:<ul><li>SNOMED CT (conditions)</li><li>RxNorm (drugs)</li><li>LOINC (measurements)</li><li>CPT4, HCPCS, ICD9Proc, CDT, ICD10PCS, OPCS4, and SNOMED (procedures).</li></ul></td>
    <td align="center">X</td>
    <td align="center">X</td>
    <td align="center">X</td>
  </tr>
  <tr>
    <td align="center">Synonyms</td>
    <td align="center">3</td>
    <td align="center">X</td>
    <td align="center">X</td>
    <td align="center">X</td>
  </tr>
    <tr>
    <td align="center">Domain Expert</td>
    <td align="center">3</td>
    <td align="center">X</td>
    <td align="center">X</td>
    <td align="center">X</td>
  </tr>
   <tr>
    <td align="left" rowspan="3">Fuzzy</td>
    <td align="center">None</td>
    <td align="center">3</td>
    <td align="left", rowspan="3">These code sets are comprised by using the OMOP <i>concept_relationship</i> table to map source vocabulary codes from the <b>source vocabulary - fuzzy</b> code set to codes in specific standard terminologies.<br>The following standard terminologies will be used:<ul><li>SNOMED CT (conditions)</li><li>RxNorm (drugs)</li><li>LOINC (measurements)</li><li>CPT4, HCPCS, ICD9Proc, CDT, ICD10PCS, OPCS4, and SNOMED (procedures).</li></ul></td>
    <td align="center">X</td>
    <td align="center">X</td>
    <td align="center">X</td>
  </tr>
  <tr>
    <td align="center">Synonyms</td>
    <td align="center">3</td>
    <td align="center">X</td>
    <td align="center">X</td>
    <td align="center">X</td>
  </tr>
    <tr>
    <td align="center">Domain Expert</td>
    <td align="center">3</td>
    <td align="center">X</td>
    <td align="center">X</td>
    <td align="center">X</td>
  </tr>
    <tr>
    <td align="center", rowspan="4">Open Biomedical Ontologies</td>
    <td align="center", rowspan="2">Exact</td>
    <td align="center">None</td>
    <td align="center">3</td>
    <td align="left" rowspan="2">These code sets are comprised by automatically mapping (i.e., using exact string matches and database cross-references) standard terminology codes to codes in an OBO.<br>The following OBOs will be used:<ul><li>Human Phenotype Ontology and Human Disease Ontology (conditions)</li><li>ChEBI, NCITaxon, Vaccine Ontology, and Protein Ontology (drugs)</li><li>Human Phenotype Ontology (measurements)</li><li>NCI Thesaurus (procedures).</li></ul></td>
    <td align="center">X</td>
    <td align="center">X</td>
    <td align="center">X</td>
  </tr>
    <tr>
    <td align="center">Domain Expert</td>
    <td align="center">3</td>
    <td align="center">X</td>
    <td align="center">X</td>
    <td align="center">X</td>
  </tr>  
    <tr>
    <td align="center", rowspan="2">Manual</td>
    <td align="center">None</td>
    <td align="center">3</td>
    <td align="left" rowspan="2">These code sets are comprised by manually mapping (i.e., using a <i>_intersection_of()_</i>, <i>_union_of()_</i>, or <i>_disjoint_from()_</i> constructors) standard terminology codes to codes in an OBO.<br>The following OBOs will be used:<ul><li>Human Phenotype Ontology and Human Disease Ontology (conditions)</li><li>ChEBI, NCITaxon, Vaccine Ontology, and Protein Ontology (drugs)</li><li>Human Phenotype Ontology (measurements)</li><li>NCI Thesaurus (procedures).</li></ul></td>
    <td align="center">X</td>
    <td align="center">X</td>
    <td align="center">X</td>
  </tr>
    <tr>
    <td align="center">Domain Expert</td>
    <td align="center">3</td>
    <td align="center">X</td>
    <td align="center">X</td>
    <td align="center">X</td>
  </tr>  
</table>
</body>
</html>

<br><br> 

### Code Set Mapping
To generate the clinical and ontology code sets described in [Table 2](https://github.com/callahantiff/PheKnowVec/wiki/Initial-Manuscript%3A-Analysis-and-Evaluation-Plan/_edit#code-sets), two types of mappings will be created:
1. <u>Clinical Code Sets</u>: Mapping SV codes and strings to ST codes in OMOP
2. <u>Ontology Code Sets</u>:Mapping Clinical Code Sets to Ontology Code Sets

<br>  

**Clinical Code Sets**  
As described above, most phenotype definitions include lists of codes that can be used to identify relevant patients. In the absence of a specific code, a string or descriptive phrase is usually provided (i.e. "adderall", "history of appendicitis"). In these situations, the input or source string must then be automatically or manually mapped to a ST code (e.g.  SNOMED CT, RxNorm, LOINC). While this may seem like a trivial task, the amount of potential matches between a source string and an existing concept in a clinical terminology or vocabulary can be immense. For example, the table below provides two different ways that one could map the source strings "adderall" and “appendicitis” to a SV code.

| Source String | Results | Mapped Result Examples                                                                                                                                                                                                                                                                                                                                               |
| ------------- | ------- | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| adderall      | 356     | - `SPL: 2ea20fcc-3a59-4b9b-9b90-9da0d2bf219d` - Adderall<br>- `RxNorm: 84815` - Adderall<br>- `SNOMED: 15846811000001101` - Adderall XR 30mg capsules (Imported (United States))<br>- `NDC: 54868367402` - Amphetamine aspartate 2.5 MG / Amphetamine Sulfate 2.5 MG / Dextroamphetamine saccharate 2.5 MG / Dextroamphetamine Sulfate 2.5 MG Oral Tablet [Adderall] |
| appendicitis  | 154     | - `CIEL: 121518` - Appendicitis<br>- `CIEL: 145490` - Chronic Appendicitis<br>- `SNOMED: 74400008` - Appendicitis<br>- `SNOMED: 286967008` - Acute perforated appendicitis<br>- `MeDRA: 10003011` - Appendicitis<br>- `MedDRA: 10066023` - Necrotising appendicitis                                                                                                  |

As you can see from the table above, there are many different ways that a source string can be mapped to a SV code. The potential downstream impact of these different mappings on clinical diagnostics is not fully understood. To choose the best approach, we must first understand what all of the different options are and how/why they differ. This is the goal of the current verification task. For more information on how we have mapped and verified phenotype source strings to SV codes, please see the [Code Sets](https://github.com/callahantiff/PheKnowVec/wiki/Code-Sets) tab of the Wiki.  

**Ontology Code Sets**  
The following mappings between ST clinical code sets and OBO ontology code sets (see the [BioLater project](https://github.com/callahantiff/BioLater) for more information) were developed, by clinical domain:

- <u>Diagnoses and Problem Lists</u>: Over 29,000 unique ST clinical codes (SNOMED CT) were mapped to codes in the [Human Phenotype Ontology](https://hpo.jax.org/) and the [Human Disease Ontology](http://disease-ontology.org/). We verified 1,000 manually mapped or constructed mappings with a clinician who had over 5 years of professional medical coding experience.  
- <u>Medications</u>: Over 8,000 unique ST clinical codes (RxNORM) were mapped to codes in the [Chemical Entities of Biological Interest Ontology](https://www.ebi.ac.uk/chebi/), the [Vaccine Ontology](http://www.violinet.org/vaccineontology/), the [Protein Ontology](https://pir.georgetown.edu/pro/), and the [NCBITaxon](http://www.obofoundry.org/ontology/ncbitaxon.html). We verified 25% of the ingredients that were manually mapped or constructed with a professional pharmacist.
- <u>Laboratory Tests</u>: Over 2,500 unique ST clinical codes (LOINC) were manually mapped to codes in the [Human Phenotype Ontology](https://hpo.jax.org/). We verified 1,500 of the mappings with a professional ontologist in addition, a subset of 270 mappings were manually verified by three clinicians.
- <u>Procedures</u>: Over 14,000 ST clinical codes (CPT4, HCPCS, ICD9Proc, CDT, ICD10PCS, OPCS4, and SNOMED) were mapped to codes in the [National Cancer Institute Thesaurus](https://ncit.nci.nih.gov/).

<br><br>

### Experiments  
To demonstrate the generalizability, translatability, and scalability of PheKnowVec, we will perform several experiments drawing from the following four categories:
 
- <u>Phenotype Cohort Assignment</u>: patients will be assigned to cohorts in two ways:  
    1. If they have at least one occurrence of one or more codes specified by the phenotype definition (_Phenotype Codes_) 
    2. if they meet the criteria specified in the phenotype definition (_Phenotype Definitions_)
- <u>Cohort Group</u>: cases vs. controls 
- <u>Code Sets</u>: each of the code sets defined in [Table 2](https://github.com/callahantiff/PheKnowVec/wiki/Initial-Manuscript%3A-Analysis-and-Evaluation-Plan/_edit#code-sets)
- <u>Clinical Data Types</u>: Only Conditions vs. All Clinical Domains (conditions, medications, laboratory tests, and procedures)  

The generalizability and translatability experiments will be performed using the CHCO OMOP DeID and the MIMICIII-OMOP data. The MIMICIII-OMOP data will only be used in the scalability task to validate the representations built from CHCO OMOP DeID.  

<br>  

**Generalizability**  
For each phenotype, we will examine what information is gained and/or lost when deriving pediatric and adult patient cohorts using different the clinical code sets defined in [Table 2](https://github.com/callahantiff/PheKnowVec/wiki/Initial-Manuscript%3A-Analysis-and-Evaluation-Plan/_edit#code-sets). For all comparisons, the SV clinical code set will be used as the _gold standard_.  

For each phenotype, the comparisons listed in **Table 3** (shown below) will be performed and evaluated using:
1. <u>False Negative and False Positive Error Rate</u>: the number of incorrectly included (false positive or FP) or missed (false negative or FN) patients using each ST clinical code set versus the SV clinical code set (i.e. gold standard patient cohort) for cases and controls.  
2. <u>Cohort Verification</u>: randomly select a small subset of FP and FN patients assigned to one or two phenotypes for review by a clinician.

<br> 

<img src="https://github.com/callahantiff/PheKnowVec/blob/master/resources/documentation/images/exp1_generalizability.tif" width="700">

<br><br>

**TABLE 3.** Comparisons to evaluate the generalizability of mapping clinical code sets.

Phenotype Cohort Assignment | Cases | Controls | Code Sets | Clinical Data Types
:--:| :--: | :--: | :--: | :--:
Phenotype Codes       | X | X | SV          | Only Condition
Phenotype Definitions | X | X | SV          | All Clinical Domains
Phenotype Codes       | X | X | SV          | Only Condition
Phenotype Definitions | X | X | SV          | All Clinical Domains
 | | | | 
Phenotype Codes       | X | X | ST          | Only Condition
Phenotype Definitions | X | X | ST          | All Clinical Domains
Phenotype Codes       | X | X | ST          | Only Condition
Phenotype Definitions | X | X | ST          | All Clinical Domains
 | | | |
Phenotype Codes       | X | X | ST Children | Only Condition
Phenotype Definitions | X | X | ST Children | All Clinical Domains
Phenotype Codes       | X | X | ST Children | Only Condition
Phenotype Definitions | X | X | ST Children | All Clinical Domains
 
<br> 

**Translatability**  
For each phenotype, we will examine what information is gained and/or lost when deriving pediatric and adult patient cohorts when ST clinical code sets are mapped to ontology code sets (Figure). For all comparisons, the ST clinical code set will be used as the _gold standard_.  

For each phenotype, the comparisons listed in Table 4 (shown below) will be performed and evaluated using:
1. <u>False Negative and False Positive Error Rate</u>: the number of incorrectly included (false positive or FP) or missed (false negative or FN) patients using each ST clinical code set versus the SV clinical code set (i.e. gold standard patient cohort) for cases and controls.  
2. <u>Cohort Verification</u>: randomly select a small subset of FP and FN patients assigned to one or two phenotypes for review by a clinician.

To illustrate the translational ability of this approach, we will take 1 or 2 of the phenotypes and extend their ontology code sets to include additional open data sources that are already manually annotated to the ontologies (e.g. DOID and HPO contain hand-annotated gene list mappings).
    - We will perform basic clustering within each phenotype to derive sub-groups. Identify the most important codes within each cluster and get a domain expert to help with interpreting the results. 

<br> 

<img src="https://github.com/callahantiff/PheKnowVec/blob/master/resources/documentation/images/exp2_translatability.tif" width="700">

<br><br>

**TABLE 4.** Comparisons to evaluate the translatability of mapping clinical code sets to ontology code sets.

Phenotype Cohort Assignment | Cases | Controls | Code Sets | Clinical Data Types
:--:| :--: | :--: | :--: | :--:
Phenotype Codes       | X | X | ST                 | All Clinical Domains
Phenotype Definitions | X | X | ST                 | All Clinical Domains
 | | | |
Phenotype Codes       | X | X | ST Children        | All Clinical Domains
Phenotype Definitions | X | X | ST Children        | All Clinical Domains
 | | | | 
Phenotype Codes       | X | X | OBO-EM             | All Clinical Domains
Phenotype Definitions | X | X | OBO-EM             | All Clinical Domains
 | | | |
Phenotype Codes       | X | X | OBO-EM Children    | All Clinical Domains
Phenotype Definitions | X | X | OBO-EM Children    | All Clinical Domains
 | | | | 
Phenotype Codes       | X | X | OBO-EM+MM          | All Clinical Domains
Phenotype Definitions | X | X | OBO-EM+MM          | All Clinical Domains
 | | | |
Phenotype Codes       | X | X | OBO-EM+MM Children | All Clinical Domains
Phenotype Definitions | X | X | OBO-EM+MM Children | All Clinical Domains
 
<br> 

**Scalability**  
For each phenotype, we will create patient-level embeddings for each of the cohorts that were derived using the clinical and ontology code sets from the translatability experiments (Figure). Two types of patient-level embeddings will be built. The first type of embedding will include only the clinical codes explicitly outlined by the phenotype definition. The second type of embedding will be built using all available data. For all comparisons, the clinical and ontology code sets (without descendants) from the translatability experiments will be used as _gold standards_.  

For each pediatric phenotype, the comparisons listed in Table 5 (shown below) will be performed and evaluated using the approaches described below:
1. <u>Leave-One-Patient-Out (LOPO) Cross Validation with Logistic Regression and Youden Index Thresholding</u>: within each phenotype, the cosine similarity between each patient and all other patient’s vectors will be calculated. The Youden Index is then used to convert the continuous cosine similarity score for each pairwise patient comparison into a cut-off that can be used for binary classification. This task will be performed for cases and controls, within each phenotype, as well as pooled so that we can determine how well the definition vectors identify the correct patients within each case and control group, across all phenotypes.
    - Performance metrics for each case and control group by phenotype: accuracy, precision, recall, ROC curves and counts of TP for most similar 1, 5, 10, 25, 50, 75, and 100 patients.
2. <u>Aggregated Case and Control Phenotype Definition Vectors</u>: We will apply the same approach described above, but will compare all patients within each case and control group for each phenotype to the aggregated case and control phenotype definition vectors. The best performing code set phenotype definition vectors (1 clinical and 1 ontology code set) will be applied to the OMOP MIMIC data.
    - Performance will be evaluated through domain expert-review of patient groups returned for each aggregated cohort group within each phenotype.  

<br> 

<img src="https://github.com/callahantiff/PheKnowVec/blob/master/resources/documentation/images/exp3_scalability.tif" width="700">  

<br><br>

**TABLE 5.** Comparisons to evaluate the scalability of embedded clinical and ontology code sets.

Phenotype Cohort Assignment | Cases | Controls | Code Sets | Clinical Data Types | Embedded Data
:--:| :--: | :--: | :--: | :--:| :--:
Phenotype Definitions | X | X | ST                 | All Clinical Domains | Only phenotype codes
Phenotype Definitions | X | X | ST                 | All Clinical Domains | All available data
 | | | | 
Phenotype Definitions | X | X | ST Children        | All Clinical Domains | Only phenotype codes
Phenotype Definitions | X | X | ST Children        | All Clinical Domains | All available data
 | | | |
Phenotype Definitions | X | X | OBO-EM             | All Clinical Domains | Only phenotype codes
Phenotype Definitions | X | X | OBO-EM             | All Clinical Domains | All available data
 | | | |
Phenotype Definitions | X | X | OBO-EM Children    | All Clinical Domains | Only phenotype codes
Phenotype Definitions | X | X | OBO-EM Children    | All Clinical Domains | All available data
 | | | | 
Phenotype Definitions | X | X | OBO-EM+MM          | All Clinical Domains | Only phenotype codes
Phenotype Definitions | X | X | OBO-EM+MM          | All Clinical Domains | All available data
 | | | |
Phenotype Definitions | X | X | OBO-EM+MM Children | All Clinical Domains | Only phenotype codes
Phenotype Definitions | X | X | OBO-EM+MM Children | All Clinical Domains | All available data
 
<br>

______
