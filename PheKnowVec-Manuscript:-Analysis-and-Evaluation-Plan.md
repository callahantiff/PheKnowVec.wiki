## PheKnowVec: A Novel Approach to Computational Phenotyping

### Proposed Journal:  
- [JAMIA](https://academic.oup.com/jamia)  
- [Lancet Digital Medicine](http://sci.scientific-direct.net/c/1565166/35ab82841a3d4de1/2)
- [Nature Digital Medicine](https://www.nature.com/npjdigitalmed)

### Documents Linked to Outline  
- [Manuscript Outline](https://docs.google.com/document/d/176aeEbi8oXIXYg0993qV1DG-oJDhYgfkzxJSbrWXg2U/edit)
- [eMERGE phenotype definition rules](https://docs.google.com/document/d/149YB8GXt1Vro6Nm_2hrAfaDVQ9KQ-Lv644FKNEdzDAA/edit#heading=h.ak3fjyt5k4lu)  
- [eMERGE phenotype code sets](https://docs.google.com/spreadsheets/d/1ufcJQc5D6Gs9i9kuPbavRUYxM2h0hDT1aW0RxHkNLNc/edit#gid=0)

***

## Overview
  * [Motivation](#motivation)  
  * [Approach](#approach)
    - [Phenotype Definitions](#phenotype-definitions)
    - [Code Sets](#code-sets) 
    - [Code Set Mapping](#code-set-mapping) 
    - [Experiments](#experiments)
    - [Data Sources](#data-sources) 
    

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

### Approach  
The following important terms will be used throughout this section:
- **Phenotype Definition Rules:** the logic that underlies the definitions of a clinical phenotype (e.g., must have two occurrences of abnormally elevated eosinophil counts within 1 month).  
- **Phenotype Code Sets:** the clinical concepts (i.e., diagnoses, medications, and laboratory tests, and procedure codes) that are used in the definition rules of each phenotype. There are two types of code sets (see the [Code Sets](#code-sets) section for more information):
  - **Clinical code sets:** derived by mapping the source vocabulary (SV) codes defined in an eMERGE phenotype to a OMOP common data model standardized terminology (ST).  
  - **Ontology code sets:** derived by mapping codes from the OMOP standardized terminologies to an Open Biomedical Ontology (OBO).


#### Phenotype Definitions  
We will use all phenotypes appropriate for implementation in pediatric and adult populations from the eMERGE network's [Phenotype KnowledgeBase](https://phekb.org/) (n=12). Table 1 provides an overview of the clinical domains and source vocabularies that are used in each of the phenotypes.  

Additional information on the phenotypes listed below can be found within these documents:
- [eMERGE Phenotype Definitions](https://docs.google.com/document/d/149YB8GXt1Vro6Nm_2hrAfaDVQ9KQ-Lv644FKNEdzDAA/edit#heading=h.ak3fjyt5k4lu)  
- [eMERGE Phenotype Code Sets](https://docs.google.com/spreadsheets/d/1ufcJQc5D6Gs9i9kuPbavRUYxM2h0hDT1aW0RxHkNLNc/edit#gid=0)   


**TABLE 1.** The eMERGE phenotypes selected for use in the PheKnowVec experiments.   

Phenotypes | Diagnoses | Medications | Lab Tests | Procedures | Problem Lists | Diagnoses Vocab | Medications Vocab | Lab Tests Vocab | Procedures Vocab | Problem List Vocab | NLP Required | Phenotype Definition | Case Definition | Control Definition
-- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | -- | --
ADHD | TRUE | TRUE | FALSE | FALSE | FALSE | ICD9-CM | String | --- | --- | --- | FALSE | FALSE | TRUE | TRUE
Appendicitis | TRUE | TRUE | FALSE | TRUE | FALSE | ICD9-CM | String | --- | CPT | --- | FALSE | TRUE | TRUE | TRUE
Crohn's Disease | TRUE | TRUE | FALSE | FALSE | FALSE | ICD9-CM | String | --- | --- | --- | FALSE | FALSE | TRUE | TRUE
Heart Failure | TRUE | FALSE | FALSE | FALSE | TRUE | ICD9-CM | --- | --- | --- | SNOMED-CT | FALSE | TRUE | TRUE | TRUE
Hypothyroidism | TRUE | TRUE | TRUE | TRUE | FALSE | ICD9-CM | String | String | CPT | --- | FALSE | TRUE | TRUE | TRUE
Non-alcoholic fatty liver disease | TRUE | TRUE | TRUE | FALSE | FALSE | ICD9-CM | String | String | --- | --- | TRUE | TRUE | TRUE | TRUE
Peanut allergy | TRUE | FALSE | TRUE | TRUE | FALSE | String | --- | String | String | --- | FALSE | FALSE | TRUE | FALSE
Severe Obesity | TRUE | TRUE | FALSE | TRUE | FALSE | ICD9-CM | String | --- | String | --- | FALSE | TRUE | TRUE | TRUE
Sickle Cell Disease | TRUE | FALSE | FALSE | FALSE | FALSE | ICD9-CM | --- | --- | --- | --- | FALSE | TRUE | TRUE | FALSE
Sleep Apnea | TRUE | FALSE | FALSE | FALSE | FALSE | ICD9-CM | --- | --- | --- | --- | FALSE | FALSE | TRUE | FALSE
Steroid-Induced Osteonecrosis | TRUE | TRUE | FALSE | TRUE | FALSE | ICD9-CM | String | --- | CPT | --- | FALSE | TRUE | TRUE | TRUE
Systemic lupus erythematosus | TRUE | TRUE | TRUE | FALSE | FALSE | ICD9-CM | String | String | --- | --- | FALSE | FALSE | TRUE | TRUE  
_____



#### Code Sets
Code sets will be created for condition, medication, laboratory, and procedure concepts (defined by a phenotype and whenever possible). The SV, ST, and OBO code sets that will be used in the PheKnowVec definitions are described in Table 2.

The SV clinical code set will be used as a gold standard for all experiments designed to examine generalizability. The ST clinical code set will be used as a gold standard for all experiments designed to examine translatability. The proposed experiments are described in the [Experiments](#experiments) section.

**TABLE 2.** The SV, ST, and OBO Code sets use in PheKnowVec experiments.  
 
Method | Description
-- | --
SV | Clinical code sets comprised from the original codes used in the eMERGE phenotypes.
ST | Clinical code sets comprised from mapping SV clinical concepts to OMOP common data model ST clinical concepts.
ST Children | Clinical code sets comprised from mapping SV clinical concepts to OMOP common data model ST clinical concepts and the children of those clinical concepts.
OBO-EM | Ontology code sets comprised from all OBO terms with an exact match (EM) by database cross-reference ([DbXRef](https://owlcollab.github.io/oboformat/doc/GO.format.obo-1_4.html#S.2.2.3)) or exact string match between a clinical concept's label and an ontology concept's label, definition, or synonym. 
OBO-EM Children | Ontology code sets comprised from all OBO terms with an exact match by database cross-reference ([DbXRef](https://owlcollab.github.io/oboformat/doc/GO.format.obo-1_4.html#S.2.2.3)) or exact string match between a clinical concept's label and an ontology concept's label, definition, or synonym. This ontology code set will also include each ontology concept's children.
OBO-EM+MM | Ontology code sets comprised from all OBO-Exact Match concepts and all ontology concepts that were manually mapped (i.e. a manual mapping created between one ST clinical concept and one ontology concept) or manually constructed (i.e. a manual mapping created between one ST clinical concept and two or more ontology concepts using a "AND", "OR", or "NOT" constructor).
OBO-EM+MM Children | Ontology code sets comprised from all OBO-Exact Match concepts and all ontology concepts that were manually mapped (i.e. a manual mapping created between one ST clinical concept and one ontology concept) or manually constructed (i.e. a manual mapping created between one ST clinical concept and two or more ontology concepts using a "AND", "OR", or "NOT" constructor). This ontology code set will also include each EM and MM ontology concept's children.

_**Acronyms used in the table:** SV (source vocabulary); ST (standardized terminology); OBO (open biomedical ontology); EM (exact match); MM (manually mapped)._  
_____

#### Code Set Mapping
To generate the clinical and ontology code sets described in Table 1, two types of mappings will be created:  
1. **SV to ST Clinical Code Set Mapping:** The OMOP [CONCEPT](http://www.ohdsi.org/web/wiki/doku.php?id=documentation:cdm:concept) table will be used to map the following SV clinical codes to ST clinical codes, by clinical domain:
    - **Diagnoses and Problem Lists:**
      - _When a SV code is provided:_ Map SV clinical code to ST clinical code in SNOMED CT
      - _When a string is provided:_ Find a match between the provided SV clinical concept string and a ST clinical code label (i.e. [condition_source_value](http://www.ohdsi.org/web/wiki/doku.php?id=documentation:cdm:condition_occurrence))
    - **Medications:**
      - _When a SV code is provided:_ Map SV clinical code to ST clinical code in RxNORM 
      - _When a string is provided:_ Find an exact match between the provided SV clinical concept string and a ST clinical code label (i.e. [drug_source_value](http://www.ohdsi.org/web/wiki/doku.php?id=documentation:cdm:drug_exposure))
    - **Laboratory tests:**
      - _When a SV code is provided:_ Map SV clinical code to ST clinical code in LOINC
      - _When a string is provided:_ Find an exact match between the provided SV clinical concept string and a ST clinical code label (i.e. [measurement_source_value](http://www.ohdsi.org/web/wiki/doku.php?id=documentation:cdm:measurement)) or find a reasonable match and have a clinician verify the mapping
    - **Procedures:**
      - _When a SV code is provided:_ Map SV clinical code to ST clinical code in CPT4
      - _When a string is provided:_ Find an exact match between the provided SV clinical concept string and a ST clinical code label (i.e. [procedure_source_value](http://www.ohdsi.org/web/wiki/doku.php?id=documentation:cdm:procedure_occurrence))

2. **ST to OBO:** The following mappings between ST clinical code sets and OBO ontology code sets (visit the [BioLater project](https://github.com/callahantiff/BioLater) for more information on the development of these mappings) were developed and are listed below, by clinical domain:
    - **Diagnoses and Problem Lists:** Map ST clinical codes (SNOMED CT) to the [Human Phenotype Ontology](https://hpo.jax.org/) and the [Human Disease Ontology](http://disease-ontology.org/)  
    - **Medications:** Map ST clinical codes (RxNORM) to the [Chemical Entities of Biological Interest Ontology](https://www.ebi.ac.uk/chebi/), the [Vaccine Ontology](http://www.violinet.org/vaccineontology/), and tthe [NCBITaxon](http://www.obofoundry.org/ontology/ncbitaxon.html)
    - **Laboratory tests:** Map ST clinical codes (LOINC) to the [Human Phenotype Ontology](https://hpo.jax.org/)
    - **Procedures:** Map ST clinical codes (CPT4) to the [National Cancer Institute Thesaurus](https://ncit.nci.nih.gov/)


**Assumptions for the SV-ST and ST-OBO mappings:**
- If an SV concept is not present in the OMOP CONCEPT table, it will be excluded from all mappings and analyses
- Problem lists are treated like diagnoses 
- CPT codes are mapped to a concept in the National Cancer Institute Thesaurus, as there are currently no OBO ontologies that can provide better mappings



#### Experiments  
To demonstrate the generalizability, translatability, and scalability of PheKnowVec, we will perform several experiments.  

_Generalizability_  
The generalizability experiments (see figure below) are designed to determine what information is lost when deriving patient cohorts from the source vocabulary code sets provided in the phenotype definitions versus code sets from the standardized clinical terminologies used in OMOP.  
  - Use codes defined in eMERGE phenotype to construct patient cohorts (without phenotype definition rules)
  - Use codes defined in eMERGE phenotype to construct patient cohorts with respect to phenotype definition rules
- _Performance:_ count the number of patients inappropriately included in (false positive or FP) or missing from (false negative or FN) the gold standard patient cohort  
  - GOAL: show what is lost or gained between the different cohorts derived from the different code sets. Hopefully, there is not significant information loss between the code sets  

<img src="https://github.com/callahantiff/PheKnowVec/blob/master/resources/documentation/images/exp1_generalizability.tif" width="700">

Comparisons:  
- SV + Only Conditions + Phenotype Codes
- SV + Only Conditions + Phenotype Definitions
- SV + All Clinical Domains + Phenotype Codes
- SV + All Clinical Domains + Phenotype Definitions
- ST + Only Conditions + Phenotype Codes
- ST + Only Conditions + Phenotype Definitions
- ST + All Clinical Domains + Phenotype Codes
- ST + All Clinical Domains + Phenotype Definitions

**Translatability** 
- _Task:_ derive and compare patient cohorts using different code sets (OBOs)  
  - Use codes defined in eMERGE phenotype to construct patient cohorts (without phenotype definition rules)
  - Use codes defined in eMERGE phenotype to construct patient cohorts with respect to phenotype definition rules  
  - Consider adding data that is annotated to each ontology as a way to show how easy it is to add external data?
  - _Performance:_ count the number of patients inappropriately included in (false positive or FP) or missing from (false negative or FN) the gold standard patient cohort  
- GOAL: That the OBOs perform similarly well to OMOP code sets 

<img src="https://github.com/callahantiff/PheKnowVec/blob/master/resources/documentation/images/exp2_translatability.tif" width="700">

Comparisons:
- ST + All Clinical Domains + Phenotype Codes
- ST + All Clinical Domains + Phenotype Definitions
- OBO + All Clinical Domains + Phenotype Codes
- OBO + All Clinical Domains + Phenotype Definitions


**Scalability**  
- Task1: derive and compare patient cohorts embeddings 
  - Use codes defined in eMERGE phenotype to construct patient cohorts (without phenotype definition rules)
  - Use codes defined in eMERGE phenotype to construct patient cohorts with respect to phenotype definition   
  - Performance1: perform leave-one-patient-out CV with Youden index thresholding to demonstrate how well the embeddings group the cases/controls within each phenotype  
- Task 2: same as Task 1, but now derive and compare patient cohorts embeddings to an aggregated case/control vector for each phenotype  
- GOAL: The embeddings, especially those derived from phenotype definitions, have good performance. This would support the use of embeddings

<img src="https://github.com/callahantiff/PheKnowVec/blob/master/resources/documentation/images/exp3_scalability.tif" width="700">  

Comparisons:
- ST + All Clinical Domains + Phenotype Definitions + Definition Codes
- ST + All Clinical Domains + Phenotype Definitions + All Data
- OBO + All Clinical Domains + Phenotype Definitions + Definition Codes
- OBO + All Clinical Domains + Phenotype Definitions + All Data

The generalizability and translatability tasks will be performed using the CHCO OMOP DeID and the MIMC OMOP data. OMOP MIMIC 3 will only be used in the scalability task to validate the representations built from CHCO OMOP DeID.

**Qualitative Validation:** Take 1 or 2 of the phenotypes and extend the ontology code sets to include additional open data sources that are already manually annotated to the ontologies (e.g. DOID and HPO contain hand-annotated gene list mappings). Perform basic clustering within each phenotype to derive sub-groups. Identify the most important codes within each cluster and get a domain expert to help with interpreting the results. This will hopefully provide enough interesting findings to get people excited, providing a nice foundation for the Med2Mech paper.

#### Data Sources  
We will evaluate the experiments described above using two independent datasets:
1. The first dataset contains pediatric data and was extracted from a de-identified database built using data from the Children’s Hospital Colorado (CHCO). The CHCO De-ID data conforms to the structure defined by the Pediatric Learning Health System (PEDSnet) OMOP common data model version 5.
2. The second dataset contains adult intensive care data built using data from the MIMIC III database that has also been standardized to the OMOP common data model version 5.3.

All diagnosis, medication, and laboratory test data in the current build of each dataset were considered for analysis. All patients whose record contained at least 1 code in the defined code sets were included in the analysis. Use of this data was approved by the Colorado Multiple Institutional Review Board (protocol # 15-0445).


**Challenges here include:**
- When a string and not a code are provided in phenotype definition (RxNORM + LOINC). How do we evaluate mapping to OMOP? What procedure should we use?
- How should problem sets be treated?  
- How do we account for procedure codes that are CPT with our set-up?
- When to use pediatric vs. adult data?
- Do we need to include non-eMERGE phenotypes, perhaps provide an example of a phenotype that is not well-defined? As a way to show the power of this method? Show that a clinician defined set of clinical concepts can return relevant patients of a given phenotype?