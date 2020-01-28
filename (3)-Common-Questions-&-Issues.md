## MBSF vs. Denominator files

## Physician Codes

## Different versions of the carrier files

## Different versions of the Provider of Service files

## Where can we see Medicare Advantage patients?

Within the denominator files, the “HMO indicator” variables show the months during which an individual is enrolled in a Medicare Advantage (MA) plan, rather than traditional Medicare. See the documents referenced in Section 1 for more institutional details about MA plans.

There are a few key differences between variables that we observe in the claims for MA enrollees compared to traditional Medicare enrollees:

* We do not observe most inpatient, carrier, or outpatient claims for MA beneficiaries. Therefore, healthcare use and spending in inpatient and outpatient settings are not observed.

* We still observe Part D claims for MA beneficiaries. Furthermore, MA beneficiaries appear in the denominator files, so we still observe their demographics (age, race, sex, Medicaid status, location, etc.) and mortality.

* We do not observe chronic conditions for MA beneficiaries (because these are derived from each beneficiary's claims, and for MA beneficiaries we do not observe all their claims).

* Although the MedPAR files include some stays covered by MA, these claims are not comprehensive, so ResDAC advises removing these claims.

See this [page](https://www.resdac.org/articles/identifying-medicare-managed-care-beneficiaries-master-beneficiary-summary-or-denominator) from ResDAC for more details.

As a result of these differences, most of our analyses typically exclude individuals during years that they are enrolled in Medicare Advantage. However, there are several exceptions when we do not need to look directly at claims from Parts A and B (such as OPC, which uses Part D claims, and DIE, which uses mortality information from the denominator file). 

## Medicare Coding

• ICD-9-CM: short for International Classification of Diseases, Ninth Revision, Clinical Modification, are the standard codes used among physicians and practitioners to record diagnoses and medical procedures in the US. The list of ICD does are maintained and updated yearly by the CMS. These are alphanumeric codes and are highly specific. For example, in version 32 of ICD-9-CM, 4701 is the procedure code for “laparoscopic appendectomy”, 8301 is the diagnosis code for “Open dislocation of jaw”, V1501 is “Allergy to peanuts”, and E8832 “Accidental fall into storm drain or manhole”. A newer version of the ICD codes (ICD-10) replaced the ICD-9 codes in October 1, 2015. 

• DRGs: short of diagnosis-related groups, “a manageable, clinically coherent set of patient classes that relate a hospital case mix to the resource demands and associated costs experienced by the hospital.” DRGs are determined by age, sex, diagnosis, procedures, present on admission (POA) value, and discharge status. Medicare uses DRGs as basis for reimbursement. You can read more about DRG codes [here](https://www.cms.gov/Medicare/Medicare-Fee-for-Service-Payment/AcuteInpatientPPS/MS-DRG-Classifications-and-Software).

• CPT: “Current Procedural Terminology. Published, copyrighted, and maintained by the American Medical Association, CPT is a large set of codes that describe what procedure or service was performed on a patient. This code is divided into three Categories, with the first Category being the most important and widely used. [...] These codes are five characters long and may be numeric or alphanumeric. More information on CPT codes can be found [here](https://www.medicalbillingandcoding.org/intro-to-cpt/).

• HCPCS: “Healthcare Common Procedure Coding System. This is the main procedural code set for reporting procedures to Medicare, Medicaid, and a large number of other third-party payers. Maintained by CMS, HCPCS is divided into two levels. Level I is identical to CPT, and is used in the same way. Level II describes the equipment, medication, and out-patient services not included in CPT.” More information on HCPCS codes can be found [here](https://www.medicalbillingandcoding.org/hcpcs-codes/).

In the claims data, procedure and diagnosis codes are ICD-9 or ICD-10 codes. When many codes are listed, the order of the codes indicates their importance; for example, ICD_DGNS_CD1 indicates the primary diagnosis. The icd9 program in Stata is often helpful when working with ICD-9 codes, and can convert between codes numbers and descriptions. Due to the large number of codes - over 14,000 diagnosis codes and 3,900 procedure codes - it is sometimes helpful to classify codes into discrete groups based on broader categories. One possibility is to use the [Clinical Classifications Software (CCS) categories](https://www.hcup-us.ahrq.gov/toolssoftware/ccs/ccs.jsp) to collapse these into a smaller number of groups. A crosswalk between CCS-ICD codes can be found in “/raw/ICD CCS Crosswalk.” 