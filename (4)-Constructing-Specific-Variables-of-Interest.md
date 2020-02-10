## Risk scores

CMS has used a risk adjustment model to reimburse private insurers for Medicare Advantage beneficiaries since 2004. CMS first specifies hierarchical condition categories (HCCs) that are conditions of different diagnoses (i.e., ICD codes). If a beneficiary has a diagnosis in a given HCC in a year, then they have a value of 1 for the HCC for that year.

CMS then calibrates their risk adjustment model by regressing linearly all of the HCCs they specify, along with demographic attributes (age, gender, location, original reason for entitlement) on spending in the next year to produce a relative risk score. For instance, a beneficiary predicted to spend the average spending amount would receive a risk score of 1, while a beneficiary predicted to spend four times the average will have a risk score of 4 (the policy is revenue neutral so on net, the risk scores should average to 1 and insurance companies are reimbursed on the expected relative costs for a given beneficiary).

The Medicare Advantage risk adjust model maps 15,000 ICD9 codes into 178 disease groups and uses the most predictive 70 disease groups to predict costs in the next year.

## ED visits (inpatient and outpatient)

We identify ED visits based on their revenue center codes. [This](https://www.resdac.org/articles/how-identify-hospital-claims-emergency-room-visits-medicare-claims-data) ResDAC page identifies revenue center codes 0400-0459 and 0981 as indicating ER services. We define ED visits as the sum of outpatient ED visits and inpatient ED visits. We allow a maximum of one outpatient ED visit per patient-day and a maximum of one inpatient ED visit per patient-admission date. We identify an outpatient ED visit by an outpatient claim line with the relevant revenue code and identify an inpatient ED visit by a (non-SNF) inpatient claim line with the relevant revenue code.

This definition is used in a 2019 Curto et al. paper titled _Healthcare Spending and Utilization in Public and Private Medicare_, and more details can be found in the paper's online appendix [here](https://economics.mit.edu/files/15251).

## Hospital Admission

A hospital admission is a set of inpatient claims with the same admission and discharge date. We measure the days of a given admission as the difference between discharge date and admission date, plus 1. This definition is used in a 2019 Curto et al. paper titled _Healthcare Spending and Utilization in Public and Private Medicare_, and more details can be found in the paper's online appendix [here](https://economics.mit.edu/files/15251).

## Defining movers and true movers

In some projects, we use Medicare beneficiaries who change locations while we observe them as a source of identification. In [Sources of Geographic Variation in Health Care: Evidence from Patient Migration](https://economics.mit.edu/files/11526), for example, we study patients who move across HRRs. This paper provides the following definitions:

"We define patients to be "nonmovers" if their HRR of residence is the same throughout our sample period. We define patients to be "movers" if their HRR of residence changes exactly once. Our baseline analysis excludes patients whose HRR of residence changes more than once."

When we study movers, it is important that these beneficiaries are, in fact, changing locations rather than, for example, a change of their address on file. For this reason, we usually exclude apparent movers "whose share of claims in their destination HRR, among claims in either their origin or destination HRR is not higher by at least 0.75 in the postmove years relative to the premove years."

## Physician visits (PCPs vs. Specialists)

Physician visits are measured based on claims in the carrier file. We usually define physician visits as the sum of primary care visits and specialty care visits, and allow a maximum of one primary care visit per patient-day, and one specialist visit per patient-day. Our definition of primary care physicians and specialists follows the Dartmouth Atlas. Specifically, we crosswalk the primary care and specialist definitions in the Dartmouth Atlas to the list of specialty codes in the CMS data. These definitions of physician visits follows a 2016 Finkelstein et al. paper titled [Sources of Geographic Variation in Health Care: Evidence from Patient Migration](https://economics.mit.edu/files/11526).