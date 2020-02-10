## What is the difference between the MBSF and Denominator files?

**MBS (Master Beneficiary Summary) Files**

* Created at the end of the calendar year Address variables, age, and death dates (and cause of death recorded through 2007) recorded as of the end of the calendar year.

* Also includes monthly state and county level addresses from the SSA.

* Example: 2008 MBSF file has addresses as of 12/31/2008, deaths between 1/1/2008-12/31/2008, and age calculated as of 12/31/2008.

**Denominator Files:**

* Created in March of the following calendar year.

* Address variables and death dates(and cause of death recored through 2007) recorded as of March 31 of the following year

* Age calculated at the beginning of the calendar year

* Example: 2008 denominator file has addresses as of 3/31/2009, deaths between 1/1/2008-3/31/2009, and age calculated as of 1/1/2008.

Once additional years are added to the data, an easy way to check whether a file bsfYYYY.dta is an MBSF or denominator file is by looking at the death dates; if the file contains death dates through March of the following year, it is a denominator file.

We currently have MBSF and denominator files for the following years:

**100% sample:**

Denominator: 1998, 2000-2006, 2008
MBSF: 1999, 2007, 2009-2014

**20% sample:**

Denominator: 1998-2008
MBSF: 2009-2104 

## How can we link the pre- and post-2007 physician identifiers (UPINs and NPIs)?

Claims have two types of identifier codes per doctor:

* Unique physician identification number (UPIN): a 6-digit alpha-numeric National Provider Identifier

* (NPI): a 10-digit number, introduced in 2007 to replace the UPIN identifier

When we are trying to identify a single physician over time, this introduces issues, since NPIs do not show up for any claims pre-2007. The NBER provides a [crosswalk](http://www.nber.org/data/npi-upin-crosswalk.html) that can be used to determine unique UPIN-NPI pairs.

This crosswalk takes every UPIN-NPI pair from 1998 to 2014 and uses an algorithm to determine which UPINs correspond to which NPIs. The examples below show how this algorithm works.

**Example 1:**

| UPIN | NPI | Year |
|------|-----|------|
| 1    | .   | 2006 |
| 1    | 1   | 2007 |

These two observations would be treated as the same doctor across all years.

**Example 2:**

| UPIN | NPI | Year |
|------|-----|------|
| 1    | .   | 2006 |
| 1    | 1   | 2007 |
| 1    | 2   | 2007 |

These three observations would be treated as three separate doctors across years.

## How does one work with the different carrier claims files from 1998-2000?

In 1998-2000, there are two versions of the Carrier files from CMS, called Version H and Version I. For 1998 and 1999, both of these versions are required in order to construct a full 20% sample of claims. For other years, using the standard files (Version I) is sufficient.

## What are the differences between the different Provider of Service files?

There are two versions of the raw POS files – a master version for all years and smaller files separated out by year. The version of the POS data that is separated by year, contains an error in 2012, specifically that the 2012 data is merely a duplication of the 2011 data. For this reason, we should use the master file version of the raw POS data.

## Where can we see Medicare Advantage patients?

Within the denominator files, the “HMO indicator” variables show the months during which an individual is enrolled in a Medicare Advantage (MA) plan, rather than traditional Medicare. See the documents referenced in Section 1 for more institutional details about MA plans.

There are a few key differences between variables that we observe in the claims for MA enrollees compared to traditional Medicare enrollees:

* We do not observe most inpatient, carrier, or outpatient claims for MA beneficiaries. Therefore, healthcare use and spending in inpatient and outpatient settings are not observed.

* We still observe Part D claims for MA beneficiaries. Furthermore, MA beneficiaries appear in the denominator files, so we still observe their demographics (age, race, sex, Medicaid status, location, etc.) and mortality.

* We do not observe chronic conditions for MA beneficiaries (because these are derived from each beneficiary's claims, and for MA beneficiaries we do not observe all their claims).

* Although the MedPAR files include some stays covered by MA, these claims are not comprehensive, so ResDAC advises removing these claims.

See this [page](https://www.resdac.org/articles/identifying-medicare-managed-care-beneficiaries-master-beneficiary-summary-or-denominator) from ResDAC for more details.

As a result of these differences, most of our analyses typically exclude individuals during years that they are enrolled in Medicare Advantage. However, there are several exceptions when we do not need to look directly at claims from Parts A and B (such as OPC, which uses Part D claims, and DIE, which uses mortality information from the denominator file). 

## How are diagnoses and procedures recorded?

* ICD-9-CM: short for International Classification of Diseases, Ninth Revision, Clinical Modification, are the standard codes used among physicians and practitioners to record diagnoses and medical procedures in the US. The list of ICD does are maintained and updated yearly by the CMS. These are alphanumeric codes and are highly specific. For example, in version 32 of ICD-9-CM, 4701 is the procedure code for “laparoscopic appendectomy”, 8301 is the diagnosis code for “Open dislocation of jaw”, V1501 is “Allergy to peanuts”, and E8832 “Accidental fall into storm drain or manhole”. A newer version of the ICD codes (ICD-10) replaced the ICD-9 codes in October 1, 2015. 

* DRGs: short of diagnosis-related groups, “a manageable, clinically coherent set of patient classes that relate a hospital case mix to the resource demands and associated costs experienced by the hospital.” DRGs are determined by age, sex, diagnosis, procedures, present on admission (POA) value, and discharge status. Medicare uses DRGs as basis for reimbursement. You can read more about DRG codes [here](https://www.cms.gov/Medicare/Medicare-Fee-for-Service-Payment/AcuteInpatientPPS/MS-DRG-Classifications-and-Software).

* CPT: “Current Procedural Terminology. Published, copyrighted, and maintained by the American Medical Association, CPT is a large set of codes that describe what procedure or service was performed on a patient. This code is divided into three Categories, with the first Category being the most important and widely used. [...] These codes are five characters long and may be numeric or alphanumeric. More information on CPT codes can be found [here](https://www.medicalbillingandcoding.org/intro-to-cpt/).

* HCPCS: “Healthcare Common Procedure Coding System. This is the main procedural code set for reporting procedures to Medicare, Medicaid, and a large number of other third-party payers. Maintained by CMS, HCPCS is divided into two levels. Level I is identical to CPT, and is used in the same way. Level II describes the equipment, medication, and out-patient services not included in CPT.” More information on HCPCS codes can be found [here](https://www.medicalbillingandcoding.org/hcpcs-codes/).

In the claims data, procedure and diagnosis codes are ICD-9 or ICD-10 codes. When many codes are listed, the order of the codes indicates their importance; for example, ICD_DGNS_CD1 indicates the primary diagnosis. The icd9 program in Stata is often helpful when working with ICD-9 codes, and can convert between codes numbers and descriptions. Due to the large number of codes - over 14,000 diagnosis codes and 3,900 procedure codes - it is sometimes helpful to classify codes into discrete groups based on broader categories. One possibility is to use the [Clinical Classifications Software (CCS) categories](https://www.hcup-us.ahrq.gov/toolssoftware/ccs/ccs.jsp) to collapse these into a smaller number of groups. A crosswalk between CCS-ICD codes can be found in “/raw/ICD CCS Crosswalk.”

## How do we map one level of geography to another?

One common unit of analysis with the Medicare data is Hospital Referral Regions (HRRs). HRRs are defined by the [Dartmouth Atlas research group](https://atlasdata.dartmouth.edu/) using the following definition: "Hospital referral regions (HRRs) represent regional health care markets for tertiary medical care. Each HRR contains at least one hospital that performs major cardiovascular procedures and neurosurgery." There are 306 HRRs, and crosswalks from ZIP codes to HRRs (or HSAs, which are a finer grouping of healthcare markets) are available on the repository.

Another common unit of analysis with the Medicare data is Commuting Zones, each of which is made up of aggregated, contiguous counties. Each Commuting Zone is created to represent a distinct labor market area. There are crosswalks that map counties to commuting zones (709 CZs, as of 2000) on the repository as well.

It is important to keep in mind that definitions of ZIP codes, counties, and Commuting Zones may change over time. For example, in 1990 there were 741 CZs, but as of 2000 there are only 709.

Another example is the case of mapping ZIP codes to HRRs. If you're using data from 1998-2016, and use a crosswalk from, say, 2000 to map ZIP codes to HRRs, you may find observations from after 2000 that do not map to HRRs. Usually, this will be because these ZIP codes did not exist in 2000. In this case, you will need to build a crosswalk that adds and incorporates these new ZIP codes. There are examples of how to do this on the repository.


## Do we still accurately observe spending and discharges after 100 days in the MedPAR data?

MedPAR does not seem to have good spending measures after 100 days. The non-Medicare payment variable ([primary payer amount](https://www.resdac.org/cms-data/variables/medpar-beneficiary-primary-payer-amount)) includes only "amount of payment (rounded to whole dollars) made on behalf of the beneficiary by a primary payer other than Medicare, which has been applied to the covered Medicare charges for the stay." Given that Medicare does not cover anything after 100 days, one would expect that this variable would not be very meaningful either after 100 days.

If you plot Medicare-covered length of stay (util_day) you should see a spike at 100 days. If you then tabulate the discharge destination for patients whose Medicare-covered length of stay is 100, you will find that over 60% of them are coded "still a patient". These patients also do not seem to show up in the next year's MedPAR file. This seems to suggest that MedPAR just stopped tracking these patients after util_day = 100 (and we have no information on where they were discharged eventually).