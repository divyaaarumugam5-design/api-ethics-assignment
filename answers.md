TASK 1 - Classify  and Handle  PII  Fields


The dataset contains the following fields:

full_name, email, date_of_birth, zip_code, job_title, diagnosis_notes

1.Classify each field as either Direct PII or Indirect PII.

DIRECT PII:
	full_name
	email
	diagnosis_notes

INDIRECT PII:
	date_of_birth
	zip_code
	job_title


2.For each field, state whether you would drop it, mask it, or pseudonymize it before sharing, and briefly justify your choice.

full_name - Psedonomize --> Since it is direct PII, if we need this data for analysis we can pseudonomize it and track back by ID
email- Mask --> It is also direct PII, mostly not needed analysis so we can just mask it
date_of_birth- Mask--> Exact DOB is rarely needed we can just keep the year
zip_code- Mask --> Full location can be track precise location we can mask last few digits
job_title- Drop/Mask--> Based on the requirement 
diagnosis_notes-Drop --> that may contain patient entire details



TASK 2 -Audit the API Script for Ethical Compliance

```python
import requests
import os
import time 
API_URL = "https://healthstats-api.example.com/records"
#Violation 1--> API KEY is hardcoded
API_KEY = os.environ.get("HEALTH_API_KEY")

records = []
for page in range(1, 101):
    response = requests.get(API_URL, params={"page": page, "key": API_KEY})
    data = response.json()
    records.extend(data["results"])
#Violation 2 (While getting 100 pages server may give 429 server error , so delaying response then we need to check whether API allows to fetch 100 pages in theor limitation 
    time.sleep(1)

# Store all records permanently in company database
save_to_database(records)
```

 

 
