# Overview
If your site is participating in the AI-READI participant EHR data contribution, you will be asked to submit your site's EHR data for AI-READI participants. We have prepared the following overview to guide you through the submission process:

* [Please read Instructions for AI-READI site EHR data upload](https://docs.google.com/document/d/1hflYI3GxM5d1Ms-U-i8_qDhoyKfhgSUwpC6xvv5lSMk/edit?tab=t.0)

_**Please note that any new data upload will replace your prior submission. To ensure the completeness of each participant’s EHR, include all available and up-to-date participant data in your upload**_. 


## Overall process
* Ai-readi participant ID at the local site is collected
* The AI-READI participant ID is matched with local patient ID to prepare local patient EHR query
* Local EHR data for the ai-readi participants are extracted and submitted
![image](https://github.com/user-attachments/assets/6a972a54-49b8-40f7-8001-6469c3a499f5)

* **IMPORTANT **- When submitting data to the sFTP folder, please follow the ZIP file naming and structure as outlined in the [format guide provided here](https://github.com/AI-READI/ai-readi_cohort_ehr_data_acquisition/wiki/zip-export-output-format). 

## Research Ready EHR dataset - specific instructions prior to submitting OMOP-fied EHR datasets, applying safe Harbor rules
### OMOP person.person_id

Person_id value in the OMOP Person table should be AI-READI participant ID provided from the HUB. 
Please use the AI-READI participant ID as the OMOP.person.person_id. This will allow linkage between the survey and EHR datasets and facilitate participant-level concordance analyses across data sources.


* Audit and Document

Maintain an internal log or data dictionary explaining how the person_id was linked and tracked. Should there be an error this documentation should provide the audit trail. Document who has access to the mapping and where it is maintained, along with the matching AI-READI participant IDS.
 

### Date shift per person

* Perform date shift OMOP CDM person-related date fields across all OMOP domain tables, per the HIPAA Safe Harbor de-identification method

* Shift Date fields per person by a consistent date shift value: To preserve temporal relationships (e.g., duration between visits or prescriptions), date shifting is commonly used. 

1. Create a table of person_id and date shift value:  per person, generate a random number that is a within a range of -180 to 180. 

2. Apply shift to all dates fields in OMOP domain table: shift all dates per person by a consistent, randomly assigned offset number gerated above. This ensures that no real date is exposed. Shifting all dates per person by a consistent offset preserves the intervals and the sequences between events in the OMOP tables.


| OMOP Table               | Date Field(s)                                        | Apply Shift |                                                
|--------------------------|------------------------------------------------------|--------------|
| person                   | birth_datetime                                       | ✅           |
| death                    | death_date, death_datetime                           | ✅           | 
| visit_occurrence         | visit_start_date, visit_end_date                     | ✅           | 
| condition_occurrence     | condition_start_date, condition_end_date             | ✅           |                                                        
| drug_exposure            | drug_exposure_start_date, drug_exposure_end_date     | ✅           |                                                        
| procedure_occurrence     | procedure_date                                       | ✅           |                                                        
| measurement              | measurement_date                                     | ✅           |                                                        
| observation              | observation_date                                     | ✅           |                                                        
| device_exposure          | device_exposure_start_date, device_exposure_end_date | ✅           |   
| care_site           | | |
| provider | | |   
| location | | |     
                               

3. Cap age of a person to 89 or greater to 90: If you have a person whoes age is 89 or greater, set the age value to 90 by setting the birth year value. Individuals over 89 years old must have their age capped.

4. Five digit zip codes: zip can be left at 5 digits. After generating the location ids, it will be clipped to 3 digits prior to releasing the dataset. 










