## ai-readi> ehr > uw > incoming > - sftp folder naming convention
* uw_ehr_omop_yyyymmdd.zip - zip file naming convention 
* parent directory 

![image](https://github.com/user-attachments/assets/316cd49b-4f95-4d24-8998-cf12b8b14dbd)

* sub-directory under the datafiles

![image](https://github.com/user-attachments/assets/96d94a61-68b0-4ff7-8897-971b8f79d24e)


Note that these files are pipe delimeted .csv files. The commas delimeted files are problematic as the string values can contain commas. We can provide the exporters to take care of the delimiters, formatting, headers, and everything else to be more compliant with our formatting. 

