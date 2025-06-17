Welcome to the ai-readi_cohort_ehr_data_acquisition wiki!

1. configure local variables
1. edit the manifest tables specs for your site.
1. run the phenotype script.
1. run extract script one at a time. 
1. extract results to individual files using the directory structure, naming conventions, files format.
1. zip extract
1. sFTP extract to AI-READI EHR incoming folder.

## Manifest.csv
### Manifest.csv – this table contains one row with the following information. 
### Below is the dataSet manifest table structure: 
* 	SITE_ABBREV_NAME– Abbreviation of the site name 
* 	SITE_NAME       – Name of the site
* 	CONTACT_NAME	- Full name of N3C technical contact at your site  
* 	CONTACT_EMAIL	- Email address of N3C technical contact at your site  
* 	CDM_NAME	- Choose one: OMOP | PCORnet | ACT | TriNetX
* 	CDM_VERSION	- Numbered version of your chosen CDM
*       SHIFT_DATE_YN   - Y or N
*       MAX_NUM_SHIFT_DAYS - The maximum number of days that you are shifting dates. Write Unknown if you do not know and NA if you do not shift dates.
* 	RUN_DATE	- Date the current extract was run.
* 	UPDATE_DATE - Date for which the data in this extract is current (i.e., the maximum date present in your dataset)
* 	NEXT_SUBMISSION_Date - Next planned data submission date
*       VOCABULARY_VERSION - Vocabulary version