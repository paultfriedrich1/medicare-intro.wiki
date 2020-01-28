## Overall File Structure

All of the Medicare claims data we use are stored on the NBER servers. Although the data are first provided to NBER in a “raw” version, staff at the NBER (primarily Jean Roth) clean and “harmonize” the variables so that the same variables have the same name across all years. The harmonized data are stored in /disk/aging/medicare/data/. (Note that older versions of our code may reference other harmonized versions stored in other places, for example /disk/agebulk3/medicare.work/wise-DUA16702/daltonm/medicode/benchmark/v6.00/raw_harmonized. This is because the same files are sometimes harmonized twice by different people. For consistency and to help Mohan maintain and manage file access more easily, we should always use the central /disk/aging/medicare/data location.)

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

## Claims files (inpatient, outpatient, and carrier)

## MedPAR data

## Chronic Conditions files

## Medicare Part D data

## Risk Scores

## Post-Acute Care data

## MDS data