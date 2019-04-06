### Documentation  
- [eMERGE Documentation](https://phekb.org/phenotype/179)   
  - 📄 [ADHD algorithm.docx](https://phekb.org/sites/phenotype/files/ADHD%20algorithm.docx) _(Downloaded: 03/14/19)_
- [Code Set](https://docs.google.com/spreadsheets/d/1ufcJQc5D6Gs9i9kuPbavRUYxM2h0hDT1aW0RxHkNLNc/edit#gid=0)
- [GitHub Issue #21](https://github.com/callahantiff/PheKnowVec/issues/21)
______

### Cohort Criteria
**Case Criteria:**  
_CASE TYPE 1_
- Patient is 1460 days or older (age at earliest diagnosis of ADHD)
- Presence of at least 1 relevant code in >1 in-person visits, on separate calendar days ([ICD9 codes](#table-1-adhd-cases-inclusionary-icd-codes))  
  - In-person visits (visit_admitting_source):
    - Ambulatory visit
    - Emergency Room - Hospital
    - Hospitals, General Acute Care Hospital
    - Skilled Nursing Facility
    - Hospice
- Presence of >1 prescriptions of ADHD-related medications ([medication string](#table-2-adhd-cases-inclusionary-medications-by-sub-type))
- NOT presence of ANY exclusionary diagnosis codes ([ICD9 code](#table-3-adhd-cases-exclusionary-icd9-codes))

_CASE TYPE 2_
- Patient is 1460 days or older (age at earliest diagnosis of ADHD)
- Presence of at least 1 relevant code >2 in-person visits, on separate calendar days ([ICD9 codes](#table-1-adhd-cases-inclusionary-icd-codes))
  - In-person visits (visit_admitting_source):
    - Ambulatory visit
    - Emergency Room - Hospital
    - Hospitals, General Acute Care Hospital
    - Skilled Nursing Facility
    - Hospice
- NOT presence of ANY exclusionary diagnosis codes ([ICD9 code](#table-3-adhd-cases-exclusionary-icd9-codes))

<br>
                                                  	
**Control Criteria:**
- Patient is 1460 days or older (age at earliest diagnosis of ADHD)
- Presence of >2 visits in the last five years (of last day in record)
- NOT presence of >1 medication addressing psychiatric, neurological or related disorders ([medication string](#table-4-adhd-cases-exclusionary-medications-by-sub-type))  
_and/or_
- NOT presence of ANY codes addressing psychiatric, neurological or related disorders ([ICD9 code](#table-5-adhd-control-exclusionary-icd9-codes))
- NOT presence of ANY ADHD or hyperkinesias codes ([ICD9 code](#table-1-adhd-cases-inclusionary-icd-codes))

______

#### Table 1. ADHD Cases: Inclusionary ICD Codes 

ICD-9 Code | Diagnosis
-- | --
314 | Hyperkinetic syndrome of childhood
314.0 | Attention deficit disorder
314.01 | With hyperactivity
314.1 | Hyperkinesis with developmental delay, Developmental disorder of hyperkinesis
314.2 | Hyperkinetic conduct disorder
314.8 | Other specified manifestations of hyperkinetic syndrome
314.9 | Unspecified hyperkinetic syndrome

<br>

#### Table 2. ADHD Cases: Inclusionary medications by sub-type 

Stimulants | Non-Stimulants | Other Drugs | Other Drugs
-- | -- | -- | --
Methylphenidate | Norepinephrine reuptake inhibitor | NDRI | Imipramine
Attenta | NRI | Amfebutamone | Melipramine
Concerta | Atomoxetine | Aplenzin | Tofranil
Daytrana | Attentin | Buproprion | Lithium
Desoxyn | Strattera | Elontril | Eskalith
Hynidate | Tomoxetin | Prexaton | Lithobid
Metadate |   | Voxra | Olanzapine
Methylin |   | Wellbutrin | Zyprexa
Methyllin | Alpha-2   Agonists | Zyban | Paroxetine
Rilatine | Clonidine | SNRI's (Tricyclics) | Aropax
Ritalin | Guanfacine | Imipramine | Brisdelle
Dexmethylphenidate |   | Melipramine | Paxil
Attenade |   | Tofranil | Pexeva
Celgene |   | Carbamazepine | Sereupin
Focalin |   | Equetro | Seroxat
Amphetamine |   | Tegretol | Pemoline
Adderall |   | Clonazepam | Betanamin
Dexedrine |   | Clonex | Ceractiv
DextroStat |   | Klonopin | Cylert
Prodrug Amphetamines |   | Kriadex | Tradon
Lisdexamfetamine (Vyvanse) |   | Linotril | Risperidone
  |   | Paxam | Risperdal
  |   | Petril | Sertraline
  |   | Ravotril | Altruline
  |   | Rivatril | Besitran
  |   | Rivotril | Daxid
  |   | Divalproex | Deprax
  |   | Depakote | Eleval
  |   | Epilim | Emergen
  |   | Fluoxetine | Gladem
  |   | Fontex | Implicane
  |   | Prozac | Lowfin
  |   | Sarafem | Lustral
  |   | Hydroxyzine | Sealdin
  |   | Alamon | Sedoran
  |   | Atarax | Serivo
  |   | Aterax | Sertralin
  |   | Durrax | Stimuloton
  |   | Equipose | Tresleen
  |   | Orgatrax | Zoloft
  |   | Masmoran | Trazodone
  |   | Paxistil | Beneficat
  |   | Quiess | Deprax
  |   | Tran-Q | Desirel
  |   | Tranquizine | Desyrel
  |   | Vistaril | Mesyrel
  |   |   | Molipaxin
  |   |   | Oleptro
  |   |   | Thombran
  |   |   | Trazorel
  |   |   | Trialodine
  |   |   | Trittico

<br>

#### Table 3. ADHD Cases: Inclusionary medications by sub-type 

ICD-9 Codes | Diagnosis
-- | --
**Psychiatric and Related** | 
290 | Dementias
294 | Persistent mental disorders due to conditions classified elsewhere-
300.8x | Somatoform disorders
301.51 | Chronic factitious illness with physical symptoms
307.3x | Stereotypic movement disorder
317-317.x | Mild mental retardation
318-318.x | Other specified mental retardation
319-319.x | Unspecified mental retardation
**General** | 
006.5 | Amebic brain abscess
013.2 | Tuberculoma of brain
191-191.x | Malignant neoplasm of brain
192-192.x | Malignant neoplasm of other and unspecified parts of nervous system
237.7x | Neurofibromatosis
290.1 | Presenile dementia
348.1 | Anoxic brain damage
348.2 | Benign intracranial hypertension
348.3 | Encephalopathy, not elsewhere classified
348.4 | Compression of brain
348.5 | Cerebral edema
348.8 | Other conditions of brain
348.9 | Unspecified condition of brain
437.2 | Hypertensive encephalopathy
742-742.x | Other congenital anomalies of nervous system
764-764.x | Slow fetal growth and fetal malnutrition
767.0 | Subdural and cerebral hemorrhage
767.9 | Birth trauma, unspecified
800-804 | Fracture of skull
959.01 | Head injury, unspecified

<br>

#### Table 4. ADHD Controls: Exclusionary medications by sub-type 

Stimulants | Non-Stimulants | Other Drugs | Other Drugs
-- | -- | -- | --
Methylphenidate | Norepinephrine reuptake inhibitor | SNRI's (Tricyclics) | Imipramine
Attenta | NRI | Imipramine | Melipramine
Concerta | Atomoxetine | Melipramine | Tofranil
Daytrana | Attentin | Tofranil | Lithium
Desoxyn | Strattera | Carbamazepine | Eskalith
Hynidate | Tomoxetin | Equetro | Lithobid
Metadate |   | Tegretol | Olanzapine
Methylin |   | Clonazepam | Zyprexa
Methyllin |   | Clonex | Paroxetine
Rilatine |   | Klonopin | Aropax
Ritalin |   | Kriadex | Brisdelle
Dexmethylphenidate |   | Linotril | Paxil
Attenade |   | Paxam | Pexeva
Celgene |   | Petril | Sereupin
Focalin |   | Ravotril | Seroxat
Amphetamine |   | Rivatril | Pemoline
Adderall |   | Rivotril | Betanamin
Dexedrine |   | Divalproex | Ceractiv
DextroStat |   | Depakote | Cylert
Prodrug Amphetamines |   | Epilim | Tradon
Lisdexamfetamine (Vyvanse) |   | Fluoxetine | Risperidone
  |   | Fontex | Risperdal
  |   | Prozac | Sertraline
  |   | Sarafem | Altruline
  |   | Hydroxyzine | Besitran
  |   | Alamon | Daxid
  |   | Atarax | Deprax
  |   | Aterax | Eleval
  |   | Durrax | Emergen
  |   | Equipose | Gladem
  |   | Orgatrax | Implicane
  |   | Masmoran | Lowfin
  |   | Paxistil | Lustral
  |   | Quiess | Sealdin
  |   | Tran-Q | Sedoran
  |   | Tranquizine | Serivo
  |   | Vistaril | Sertralin
  |   |   | Stimuloton
  |   |   | Tresleen
  |   |   | Zoloft
  |   |   | Trazodone
  |   |   | Beneficat
  |   |   | Deprax
  |   |   | Desirel
  |   |   | Desyrel
  |   |   | Mesyrel
  |   |   | Molipaxin
  |   |   | Oleptro
  |   |   | Thombran
  |   |   | Trazorel
  |   |   | Trialodine
  |   |   | Trittico

<br>

#### Table 5. ADHD Control Exclusionary ICD9 Codes 

ICD-9 Codes | Diagnosis
-- | --
006.5 | Amebic brain abscess
013.2 | Tuberculoma of brain
191-191.x | Malignant neoplasm of brain
192-192.x | Malignant neoplasm of other and unspecified parts of nervous system
237.7x | Neurofibromatosis
290-319.x | Mental disorders
327-327.x | Organic sleep disorders
330-337.x | Hereditary and degenerative diseases of the central nervous system
342-342.x | Hemiplegia and hemiparesis
343-343.x | Infantile cerebral palsy
344-344.x | Other paralytic syndromes
345-345.x | Epilepsy and recurrent seizures
347-347.x | Cataplexy and narcolepsy
348-348.x | Other conditions of brain
349-349.x | Other and unspecified disorders of the nervous system
437.2 | Hypertensive encephalopathy
742-742.x | Other congenital anomalies of nervous system
758.x | Chromosomal anomalies
764-764.x | Slow fetal growth and fetal malnutrition
765-765.x | Disorders relating to short gestation   and low birthweight
767.0 | Subdural and cerebral hemorrhage
767.9 | Birth trauma, unspecified
779.4 | Drug reactions and intoxications specific to newborn
779.5 | Drug withdrawal syndrome in newborn
781-781.x | Symptoms involving nervous and musculoskeletal systems
800-804 | Fracture of skull
959.01 | Head injury, unspecified
996.2 | Mechanical complication of nervous system device, implant, and graft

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