## Overall File Structure

We use Medicare data from as early as 1998 to as recently as 2016, though specific files often span only a subset of this time period.

All of the Medicare claims data we use are stored on the NBER servers and accessed under DUA #22559. Although the data are first provided to NBER in a “raw” version, staff at the NBER clean and “harmonize” the variables so that the same variables have the same name across all years. The harmonized data are stored in /disk/aging/medicare/data/. (Note that older versions of our code may reference other harmonized versions stored in other places, for example /disk/agebulk3/medicare.work/wise-DUA16702/daltonm/medicode/benchmark/v6.00/raw_harmonized. This is because the same files are sometimes harmonized twice by different people. For consistency and to help NBER maintain and manage file access more easily, we should always use the central /disk/aging/medicare/data location.)

Different samples of the Medicare claims data have been created so that researchers have access to different sized files. For example, you might want to test your code on the 1% sample before moving to the 20% sample to save time. Or, if you interested in a very rare type of claims, you might want to use the 100% sample to make sure you have enough observations.

In the folder for each sample size (e.g. 20pct), you will see folders for each of the different types of claims files. For example, /op/ holds outpatient claims, and /ip/ holds inpatient claims. Within each of these folders are separate directories for each available year.

We observe each beneficiary starting on either (a) the first year of the data (for those patients who already have Medicare in that year) or (b) the beneficiary's first year with Medicare. Beneficiaries remain in the denominator files until they die; beneficiaries may disappear and / or reappear in the claims data depending on (a) their entry into or exit from Medicare Advantage and (b) whether or not they received any medical care in a given year.

## Summary of most commonly used files

• /bsf/ - These are the primary denominator files. They hold information about beneficiary demographics, addresses, etc. for the universe of Medicare beneficiaries.

• /bsfcc/ - These files describe the chronic conditions (CCs) of the universe of Medicare beneficiaries.

• /bsfcu/ - These “cost and use” (CU) denominator files describe the total dollars and days spent at each type of facility over the course of each year for the universe of beneficiaries.

• /car/ - These carrier files are claims submitted by non-institutional providers, such as ambulance providers and nurse practitioners.

• /ip/ - These inpatient claims come from hospitals.

• /op/ - These outpatient claims also come from hospitals, as well as other institutional facilities such as rural health clinics.

• /med/ - These MedPAR files contain information about inpatient and skilled nursing facility stays covered by Medicare, and consolidate information from single stays.

• /pos/ - Each POS file contains data on characteristics of hospitals and other types of healthcare facilities, including the name and address of the facility and the type of Medicare services the facility provides, among other information.

Within the claims folders, data are typically divided into multiple files: a “claims” file and either a “revenue” or “line item” file. The “claims” file has one line per claim, and the “revenue” or “line items” files give more details for claims that involve multiple line items or procedures. You can tell these files apart based on the suffix at the end of the file name. For example, the “ipc” file is the inpatient claims file and the “ipr” file is the inpatient revenue file.

In addition to these frequently used files, there are also others datasets that we use less regularly. These include bsfbase, bsfo, den [denominator], dme [durable medical equipment], hha [Home Health Agency], hos [hospice], inst, snf [skilled nursing facility]. See the documentation on the repository for more information regarding this data.

## Denominator files

Years available: 1998-2016.

The denominator files contain information about beneficiary demographics and addresses for the universe of Medicare beneficiaries. Demographic information includes each beneficiary's age, race, sex, HMO status, and Medicaid status. A beneficiary's address is his or her address on file for Social Security payments.

Note that the CMS publishes two types of patient summary files, which are both called the “denominator” file by the NBER: the master beneficiary summary file (MBSF) and the denominator file. We have access to the MBSF file for some years and the denominator file for the other years. The files contain the same information, but have a few important differences, summarized [here](https://github.com/paultfriedrich1/medicare-intro/wiki/(3)-Common-Questions-&-Problems#what-is-the-difference-between-the-mbsf-and-denominator-files).

[ResDAC Reference for MBSF File.](https://www.resdac.org/cms-data/files/mbsf-base)

[ResDAC Reference for Denominator.](https://www.resdac.org/cms-data/files/denominator-rif/data-documentation)

## Claims files (inpatient, outpatient, and carrier)

Years available: 1998-2016.

Claims from Medicare Parts A and B are primarily found in three files:

• Inpatient files: inpatient claims from hospitals. Note that this does not include claims from skilled nursing facilities, which are found in the MedPAR or SNF files. [ResDAC link](https://www.resdac.org/cms-data/files/ip-ffs/data-documentation)

• Outpatient files: outpatient claims from hospitals, as well as other institutional facilities such as rural health clinics. [ResDAC link](https://www.resdac.org/cms-data/files/op-ffs/data-documentation)

• Carrier files: claims submitted by non-institutional providers, such as physicians, ambulance providers and nurse practitioners. [ResDAC link](https://www.resdac.org/videos/using-carrier-file)

There is a known, minor caveat to working with the 1998 and 1999 carrier files, described in more detail [here](https://github.com/paultfriedrich1/medicare-intro/wiki/(3)-Common-Questions-&-Problems#how-does-one-work-with-the-different-carrier-claims-files-from-1998-2000).

## MedPAR data

Years available: 1998-2016.

[ResDAC link](https://www.resdac.org/cms-data/files/medpar)

MedPAR contains information about inpatient hospital and skilled nursing facility stays that were covered by Medicare. This consolidates information for a single stay from individual inpatient and skilled nursing facility claims.

The following files are included in the MedPAR data:

• Med[year].dta - the main MedPAR file with core variables

• Dgnscd[year].dta - ICD codes for diagnosis

• Dgns_vrsn_cd[year].dta - version of ICD codes for diagnosis

• Prcdr[year].dta - ICD codes for procedures

**MedPAR vs. Inpatient and SNF:**

The primary difference between the MedPAR data and the IP/SNF data files is that MedPAR includes a single record for each hospital or SNF stay. For most of our analyses, this is easier to work with than the disaggregated charges.

Because Medicare only pays for the first 100 days of a SNF stay, MedPAR spending and discharge measures are only reliable up to 100 days for each patient. See [here](https://github.com/paultfriedrich1/medicare-intro/wiki/(3)-Common-Questions-&-Problems#do-we-still-accurately-observe-spending-and-discharges-after-100-days-in-the-medpar-data) for more information.

## Chronic Conditions files

Years available: 1999-2016.

The Chronic Conditions files report for each beneficiary information about twenty-seven different chronic conditions. (Examples of these chronic conditions include Alzheimer's Disease, Depression, Lung Cancer, and Glaucoma.) For each year, the data contain three flags for each chronic condition:

* First occurrence date

* Mid year indicator

* End of year indicator

The algorithms used to assign the flags are available from the Chronic Conditions Warehouse [website](https://www2.ccwdata.org/web/guest/condition-categories).

These algorithms search data from Medicare Fee-For-Service (FFS) claims, sometimes with a look-back period of several years. Therefore, the flags are only reliable for those patients with Medicare Parts A & B because these are the only patients for whom we see all claims.

Because chronic condition flags are assigned by an algorithm that uses each beneficiary's claims data, the conditions we observe in the data are subject to biases in medical coding and care practices across areas. A 2010 [paper](https://www.nejm.org/doi/full/10.1056/NEJMsa0910881) by Song et al. titled Regional Variations in Diagnostic Practices shows that patients who move from low-intensity care and coding regions to high-intensity regions see a bigger increase in their HCC risk scores relative to patients moving to another low-intensity region. Similarly, a 2018 [paper](https://www.nber.org/papers/w21222) titled Upcoding: Evidence from Medicare on Squishy Risk Adjustment shows that providers who receive “risk-adjusted” payments will “generate 6% to 16% higher diagnosis-based risk scores than they would under fee-for-service Medicare, where diagnoses do not affect most provider payments.” These two papers show that it is important to remember that many of the derived health status variables, including the chronic conditions, are subject to a provider's or area's biases in coding and care provided.

## Medicare Part D data

[ResDAC link](https://www.resdac.org/cms-data/files/pde)

Years available: 2006-2016.

The Medicare Part D Event Files include information on the prescription drug claims for Part D beneficiaries for years 2006-2016. We currently have Part D event files for the 20% sample. Each line includes the following information (in addition to more detailed information from the Medicare link):

* Beneficiary ID

* National Drug Code (NDC) to identify the drug

    * /svn/raw/FDA NDC/ includes more detailed information about these drug codes that can be linked to the Part D data. 

* Drug name and quantity 

* Prescriber ID 

    * The Prescriber ID varies depending on what was submitted to CMS and may be any of the following: a National Provider Identifier (NPI), a unique physician identification number (UPIN), a DEA identification number, or a state license number. In early years, the Prescriber ID is most frequently a DEA identification number, but by 2009, it is most frequently an NPI. NPIs are required by 2013.

    * Note that there is no location information for Prescriber IDs, but in OPC, we infer prescriber locations based on the addresses of beneficiaries associated with each prescriber (see OPC-95 for more information).

* Service date and days supply 

In addition, the Part D Denominator files include all individuals enrolled in Medicare (regardless of Part D coverage); compared to the centralized denominator files, they also include indicators for the type of Part D plan that the individual is enrolled in.

## Minimum Data Set (MDS)

Years available: 1999-2015.

The Minimum Data Set (MDS) is part of the federally mandated process for clinical assessment of all residents in Medicare and Medicaid certified nursing homes. This process provides a comprehensive assessment of each resident's functional capabilities and helps nursing home staff identify health problems.

We have MDS 3.0 data spanning from 2010-2015 and MDS 2.0 data spanning from 1999-2010. In 2010, the structure of the dataset as well as some of the questions asked on the survey form changed. Thus, it is not trivial to combine certain measures across MDS 2.0 and MDS 3.0 data.  For most of our analyses, we collapse all relevant assessments of a patient together into a SNF “stay” or an “episode”.

The MDS data also provides crosswalks between the internal resident ID used in all the MDS data and Medicare beneficiary IDs. This makes it easy to link information on the Medicare patients in MDS to any Medicare file.    

## Oasis data

Years available: 2006-2015.

**Yunan is writing up something for this section.**