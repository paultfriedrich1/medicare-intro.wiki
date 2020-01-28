## Risk scores

CMS has used a risk adjustment model to reimburse private insurers for Medicare Advantage beneficiaries since 2004. CMS first specifies hierarchical condition categories (HCCs) that are conditions of different diagnoses (i.e., ICD codes). If a beneficiary has a diagnosis in a given HCC in a year, then they have a value of 1 for the HCC for that year.

CMS then calibrates their risk adjustment model by regressing linearly all of the HCCs they specify, along with demographic attributes (age, gender, location, original reason for entitlement) on spending in the next year to produce a relative risk score. For instance, a beneficiary predicted to spend the average spending amount would receive a risk score of 1, while a beneficiary predicted to spend four times the average will have a risk score of 4 (the policy is revenue neutral so on net, the risk scores should average to 1 and insurance companies are reimbursed on the expected relative costs for a given beneficiary).

The Medicare Advantage risk adjust model maps 15,000 ICD9 codes into 178 disease groups and uses the most predictive 70 disease groups to predict costs in the next year.