### Documentation  
- [eMERGE Documentation](https://phekb.org/phenotype/609)  
  - 📄 [Peanut_Allergy_algorithm_0.pdf](https://phekb.org/sites/phenotype/files/Peanut_Allergy_algorithm_0.pdf) _(Downloaded: 03/21/19)_
- [Code Set](https://docs.google.com/spreadsheets/d/1ufcJQc5D6Gs9i9kuPbavRUYxM2h0hDT1aW0RxHkNLNc/edit#gid=1069535750)
- [GitHub Issue #16](https://github.com/callahantiff/PheKnowVec/issues/16)
______

_See the [SQL query](https://github.com/callahantiff/PheKnowVec/wiki/eanut-Allergy#sql-query) to identify the cohort below and note that the mapping between the bolded words at the beginning of each of the case criteria and the named query chunks_

### Cohort Criteria
**Case Criteria:**  
_CASE TYPE 1_
- Presence of ANY mention of "peanut" ([condition strings](https://docs.google.com/spreadsheets/d/1ufcJQc5D6Gs9i9kuPbavRUYxM2h0hDT1aW0RxHkNLNc/edit#gid=1069535750&range=2:2); [drug strings](https://docs.google.com/spreadsheets/d/1ufcJQc5D6Gs9i9kuPbavRUYxM2h0hDT1aW0RxHkNLNc/edit#gid=1069535750&range=3:3); [measurement strings](https://docs.google.com/spreadsheets/d/1ufcJQc5D6Gs9i9kuPbavRUYxM2h0hDT1aW0RxHkNLNc/edit#gid=1069535750&range=4:4); [observation strings](https://docs.google.com/spreadsheets/d/1ufcJQc5D6Gs9i9kuPbavRUYxM2h0hDT1aW0RxHkNLNc/edit#gid=1069535750&range=7:7); [procedure strings](https://docs.google.com/spreadsheets/d/1ufcJQc5D6Gs9i9kuPbavRUYxM2h0hDT1aW0RxHkNLNc/edit#gid=1069535750&range=16:16) - criteria # 1)
- Presence of quantitative immunoassay testing performed (RAST) ([measurement strings](https://docs.google.com/spreadsheets/d/1ufcJQc5D6Gs9i9kuPbavRUYxM2h0hDT1aW0RxHkNLNc/edit#gid=1069535750&range=5:6) - criteria # 2)  
_OR_  
- Presence of Allergen specific IgE, quantitative ([CPT codes](https://docs.google.com/spreadsheets/d/1ufcJQc5D6Gs9i9kuPbavRUYxM2h0hDT1aW0RxHkNLNc/edit#gid=1069535750&range=15:15) - criteria # 3)

_CASE TYPE 2_
- Presence of ANY mention of "peanut" ([condition strings](https://docs.google.com/spreadsheets/d/1ufcJQc5D6Gs9i9kuPbavRUYxM2h0hDT1aW0RxHkNLNc/edit#gid=1069535750&range=2:2); [drug strings](https://docs.google.com/spreadsheets/d/1ufcJQc5D6Gs9i9kuPbavRUYxM2h0hDT1aW0RxHkNLNc/edit#gid=1069535750&range=3:3); [measurement strings](https://docs.google.com/spreadsheets/d/1ufcJQc5D6Gs9i9kuPbavRUYxM2h0hDT1aW0RxHkNLNc/edit#gid=1069535750&range=4:4); [observation strings](https://docs.google.com/spreadsheets/d/1ufcJQc5D6Gs9i9kuPbavRUYxM2h0hDT1aW0RxHkNLNc/edit#gid=1069535750&range=7:7); [procedure strings](https://docs.google.com/spreadsheets/d/1ufcJQc5D6Gs9i9kuPbavRUYxM2h0hDT1aW0RxHkNLNc/edit#gid=1069535750&range=16:16) - criteria # 1)
- Presence of >1 of various allergy testing procedures
  - Percutaneous (scratch, prick, or puncture test) ([CPT codes](https://docs.google.com/spreadsheets/d/1ufcJQc5D6Gs9i9kuPbavRUYxM2h0hDT1aW0RxHkNLNc/edit#gid=1069535750&range=13:14) - criteria # 4)
  - Intracutaneous or intradermal test ([CPT codes](https://docs.google.com/spreadsheets/d/1ufcJQc5D6Gs9i9kuPbavRUYxM2h0hDT1aW0RxHkNLNc/edit#gid=1069535750&range=9:12) - criteria # 5)
  - Food ingestion challenge ([CPT codes](https://docs.google.com/spreadsheets/d/1ufcJQc5D6Gs9i9kuPbavRUYxM2h0hDT1aW0RxHkNLNc/edit#gid=1069535750&range=8:8) - criteria # 6)

<br>

**Control Criteria:**   
- No control group defined
______

### Covariates  
- No covariates specified

______

### SQL Query
```sql

```
This query can can also be accessed via a GitHub Gist [here](https://gist.github.com/callahantiff/)