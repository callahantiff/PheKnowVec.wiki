### Documentation  
- [eMERGE Documentation](https://phekb.org/phenotype/1058)  
  - 📄 [Barnado et al 2017 Arthritis Care and Research.pdf](https://phekb.org/sites/phenotype/files/Barnado%20et%20al%202017%20Arthritis%20Care%20and%20Research.pdf) _(Downloaded: 03/21/19)_
- [Code Set](https://docs.google.com/spreadsheets/d/1ufcJQc5D6Gs9i9kuPbavRUYxM2h0hDT1aW0RxHkNLNc/edit#gid=101545429)
- [GitHub Issue #11](https://github.com/callahantiff/PheKnowVec/issues/11)
______

_See the [SQL query](https://github.com/callahantiff/PheKnowVec/wiki/Systemic-Lupus-Erythematosus#sql-query) to identify the cohort below and note that the mapping between the bolded words at the beginning of each of the case and control criteria and the named query chunks_

### Cohort Criteria
> "The algorithm with the highest PPV at 95% in the training set and 91% in the validation set was 3 or more
> counts of the SLE ICD-9 code, ANA positive (‡1:40), and ever use of both disease-modifying antirheumatic drugs and steroids, while excluding individuals with systemic sclerosis and dermatomyositis ICD-9 codes" [PMID:27390187](https://www.ncbi.nlm.nih.gov/pmc/articles/PMC5219863/).

**Case Criteria:**  
- Presence of at least 3 ICD-9CM codes for systemic lupus erythematosus ([ICD9 codes](https://docs.google.com/spreadsheets/d/1ufcJQc5D6Gs9i9kuPbavRUYxM2h0hDT1aW0RxHkNLNc/edit#gid=101545429&range=2:2) - criteria # 1)
- Presence of positive antinuclear antibody (‡1:40) ([measurement strings](https://docs.google.com/spreadsheets/d/1ufcJQc5D6Gs9i9kuPbavRUYxM2h0hDT1aW0RxHkNLNc/edit#gid=101545429&range=47:52) - criteria # 2)
- Presence of antimalarials, systemic corticosteroids, or disease-modifying antirheumatic drugs ([drug strings](https://docs.google.com/spreadsheets/d/1ufcJQc5D6Gs9i9kuPbavRUYxM2h0hDT1aW0RxHkNLNc/edit#gid=101545429&range=3:46) - criteria # 3)
- NOT presence of diagnosis of certain codes ([ICD9 codes](https://docs.google.com/spreadsheets/d/1ufcJQc5D6Gs9i9kuPbavRUYxM2h0hDT1aW0RxHkNLNc/edit#gid=101545429&range=53:54) - criteria # 4)

<br>

**Control Criteria:**   
- No control group will be defined
______

### Covariates  
- No covariates provided 

______

### SQL Query
```sql

```
This query can can also be accessed via a GitHub Gist [here](https://gist.github.com/callahantiff/b9e79c52bd449bb2b26441e8f9af64b6) 