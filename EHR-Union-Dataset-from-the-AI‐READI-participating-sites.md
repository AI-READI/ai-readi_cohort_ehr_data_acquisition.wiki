### How to run the AI-READI LDS EHR Union pipeline
1. Confirmed there are new payload through Azure data stroage app
2. Run [AI-READI EHR OMOP Pipeline](https://adb-7791682337464088.8.azuredatabricks.net/jobs/615532960236777?o=7791682337464088) and change the parameter to site name. 
    - Current option: UAB, UCSD, UW
3. Run [AI READI UNION](https://adb-7791682337464088.8.azuredatabricks.net/jobs/977390786159940?o=7791682337464088) to union all sites files and load it into the dashboard. This script also clean the orphan visit and store it into separate database. No parameter needed.
4. Confirm the data is up to date and inspect all tabs in the [OMOP DQP](https://adb-7791682337464088.8.azuredatabricks.net/dashboardsv3/01f04bafff941b71bd096b050309b91b/published?o=7791682337464088) to ensure data is processed correctly.