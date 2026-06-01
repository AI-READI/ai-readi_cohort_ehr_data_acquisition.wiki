# Instructions for AI-READI site EHR data upload

## Timeline for EHR Data Submission
* June 2025: Submit EHR data for up to 100 participants by June 2025
* December 1, 2025: Submit EHR data for all participants enrolled to date
* July 15, 2026: Submit EHR data for all participants enrolled to date by July 15th, 2026

Resources:
[GitHub - AI-READI EHR Data Submission](https://github.com/AI-READI/ai-readi_cohort_ehr_data_acquisition/wiki/EHR-Data-Submission)

****Please note that the new data you submit will replace your earlier submission. Be sure to include all available data for each participant to ensure each participant’s EHR completeness.
If you had used an person_id for a participant please keep the identifier consistent from payload to payload. 

Identifying which participant should have their EHR data pulled
Jerry McGwin at UAB will send sites the list of participants who have had study visits. If the site provided an MRN number originally to UAB, they will be able to track the participant’s EHR record easily. If the site did not originally provide the MRN number, the site will need to match up the participant name with their internal EHR records.

De-Identify Data Prior to Upload
Before uploading EHR data to SFTP, sites should make their OMOP data de-identified to Safe Harbor level, with a separate linkage table. See [GitHub - AI-READI EHR Data Submission](https://github.com/AI-READI/ai-readi_cohort_ehr_data_acquisition/wiki/EHR-Data-Submission) for instructions on applying Safe Harbor rules. 

Which OMOP tables to upload
For the first EHR pull due in June 2025, sites should pull the following OMOP tables for a subset of up to 100 AI-READI participants going back 10 years from the date the data is pulled. We will accept more or all participant EHR data if sites would like to send it but we are only requiring up to 100 participants for this first pull. The second (in Dec 2025) and third (by Aug 2026) EHR pulls should include all participants enrolled to date at your site. 

Extract script for sites to adapt: Select * from <OMOP>_domains where person_id is in (AI-READI Cohort)

OMOP domain means:
person
visit_occurrence
condition_occurrence
drug_exposure
procedure_occurrence
device_exposure
measurement
observation
death
location
Care_site

The EHR data should contain a 10 year look back period. 
To construct a WHERE clause that filters records from the visit_occurrence table for a lookback period of 10 years, you can use the following SQL query:​

SELECT *
FROM visit_occurrence
WHERE visit_start_date >= DATEADD(YEAR, -10, GETDATE());

This WHERE clause ensures that only records with a visit_start_date within the last 10 years are included in the query results

The syntax for date intervals may vary depending on the database system you're using. The above syntax is compatible with PostgreSQL. For other systems like MySQL or SQL Server, the syntax might differ.

Where to upload EHR data
Users will provide a SSH public key for authentication
Contributing users will have local SFTP accounts created with access permissions to their particular directory
EHR data will be committed to the ehr-export container in the fairhubproduction storage account via SFTP
1)      If you have not already done so, generate a public/private SSH key pair and provide us with the public key. The private key should remain a secret and should be stored in your computer’s home directory under the .ssh directory; this will be used for both testing the connection to the SFTP server and for performing the upload, and will be specified using the “–i" command-line-argument (see screenshots below). We will create your user account on the SFTP server and disseminate necessary connection information to you when the time comes to upload.
2)      Before you attempt transfer of data you should test this by authenticating to the SFTP server using your SSH credentials. From your computer’s command line (Terminal for Linux/MacOS, Powershell for Windows) issue the following command:

 if you connect successfully, you may close the connection by typing “exit”
 if you experience problems connecting to the SFTP server please contact Eamon Dysinger ([dysingee@ohsu.edu](mailto:dysingee@ohsu.edu)) for assistance.
3)      Once you have successfully tested the ssh connection you can log in to the SFTP server by issuing the following command:

4)      Once successfully logged in, issue the following command:

 This process may take some time.Instructions for AI-READI site EHR data upload

Timeline for EHR Data Submission
By June 2025: Submit EHR data for up to 100 participants
December 1, 2025: Submit EHR data for all participants enrolled to date
July 15, 2026: Submit EHR data for all participants enrolled to date

Resources:
[GitHub - AI-READI EHR Data Submission](https://github.com/AI-READI/ai-readi_cohort_ehr_data_acquisition/wiki/EHR-Data-Submission)

****Please note that the new data you submit will replace your earlier submission. Be sure to include all available data for each participant to ensure each participant’s EHR completeness.
If you had used an person_id for a participant please keep the identifier consistent from payload to payload. 

Identifying which participant should have their EHR data pulled
Jerry McGwin at UAB will send sites the list of participants who have had study visits. If the site provided an MRN number originally to UAB, they will be able to track the participant’s EHR record easily. If the site did not originally provide the MRN number, the site will need to match up the participant name with their internal EHR records.

De-Identify Data Prior to Upload
Before uploading EHR data to SFTP, sites should make their OMOP data de-identified to Safe Harbor level, with a separate linkage table. See [GitHub - AI-READI EHR Data Submission](https://github.com/AI-READI/ai-readi_cohort_ehr_data_acquisition/wiki/EHR-Data-Submission) for instructions on applying Safe Harbor rules. 

Which OMOP tables to upload
For the first EHR pull due in June 2025, sites should pull the following OMOP tables for a subset of up to 100 AI-READI participants going back 10 years from the date the data is pulled. We will accept more or all participant EHR data if sites would like to send it but we are only requiring up to 100 participants for this first pull. The second (in Dec 2025) and third (by Aug 2026) EHR pulls should include all participants enrolled to date at your site. 

Extract script for sites to adapt: Select * from <OMOP>_domains where person_id is in (AI-READI Cohort)

OMOP domain means:
person
visit_occurrence
condition_occurrence
drug_exposure
procedure_occurrence
device_exposure
measurement
observation
death
location
Care_site

The EHR data should contain a 10 year look back period. 
To construct a WHERE clause that filters records from the visit_occurrence table for a lookback period of 10 years, you can use the following SQL query:​

SELECT *
FROM visit_occurrence
WHERE visit_start_date >= DATEADD(YEAR, -10, GETDATE());

This WHERE clause ensures that only records with a visit_start_date within the last 10 years are included in the query results

The syntax for date intervals may vary depending on the database system you're using. The above syntax is compatible with PostgreSQL. For other systems like MySQL or SQL Server, the syntax might differ.

Where to upload EHR data
Users will provide a SSH public key for authentication
Contributing users will have local SFTP accounts created with access permissions to their particular directory
EHR data will be committed to the ehr-export container in the fairhubproduction storage account via SFTP
1)      If you have not already done so, generate a public/private SSH key pair and provide us with the public key. The private key should remain a secret and should be stored in your computer’s home directory under the .ssh directory; this will be used for both testing the connection to the SFTP server and for performing the upload, and will be specified using the “–i" command-line-argument (see screenshots below). We will create your user account on the SFTP server and disseminate necessary connection information to you when the time comes to upload.
2)      Before you attempt transfer of data you should test this by authenticating to the SFTP server using your SSH credentials. From your computer’s command line (Terminal for Linux/MacOS, Powershell for Windows) issue the following command:

 if you connect successfully, you may close the connection by typing “exit”
 if you experience problems connecting to the SFTP server please contact Eamon Dysinger ([dysingee@ohsu.edu](mailto:dysingee@ohsu.edu)) for assistance.
3)      Once you have successfully tested the ssh connection you can log in to the SFTP server by issuing the following command:

4)      Once successfully logged in, issue the following command:

 This process may take some time.

### Questions 

Questions on OMOP data to pull, de-identifying data, etc.: Stephanie Hong ([shong59@jh.edu](mailto:shong59@jh.edu)) and Yvette Chen ([ychen634@jh.edu](mailto:ychen634@jh.edu))
Any other questions: Jessica Mitchell ([jmitch59@jh.edu](mailto:jmitch59@jh.edu))