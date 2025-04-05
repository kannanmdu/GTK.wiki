General Journal API Scenarios

1. Get All the Journal Batch Info – Tested OK
https://api.businesscentral.dynamics.com/V2.0/4b12c967-0958-4d5f-ae73-460055fbb27d/Sandbox/api/GTKIPL/GTKAPI/v2.0/companies(3eeece6c-12a8-eb11-bb5f-000d3a392f4b)/Journals
2. POST Journal Batch – Tested OK
https://api.businesscentral.dynamics.com/V2.0/4b12c967-0958-4d5f-ae73-460055fbb27d/Sandbox/api/v2.0/companies(3eeece6c-12a8-eb11-bb5f-000d3a392f4b)/Journals
3. Get All the Journal Lines from all Journal Batches – Tested OK
https://api.businesscentral.dynamics.com/V2.0/4b12c967-0958-4d5f-ae73-460055fbb27d/Sandbox/api/GTKIPL/GTKAPI/v2.0/companies(3eeece6c-12a8-eb11-bb5f-000d3a392f4b)/JournalLines
4. Get Specific Journal Batch Detail (Payroll) – Tested OK
https://api.businesscentral.dynamics.com/V2.0/4b12c967-0958-4d5f-ae73-460055fbb27d/Sandbox/api/GTKIPL/GTKAPI/v2.0/companies(3eeece6c-12a8-eb11-bb5f-000d3a392f4b)/Journals(f8ca369c-1209-f011-9346-000d3a07f87c)
5. Get All Journal Lines from 1 Journal Batch (DEFAULT) – Tested OK
[https://api.businesscentral.dynamics.com/V2.0/4b12c967-0958-4d5f-ae73-460055fbb27d/Sandbox/api/GTKIPL/GTKAPI/v2.0/companies(3eeece6c-12a8-eb11-bb5f-000d3a392f4b)/JournalLines?$filter =journalBatchName eq 'DEFAULT']
(https://api.businesscentral.dynamics.com/V2.0/4b12c967-0958-4d5f-ae73-460055fbb27d/Sandbox/api/GTKIPL/GTKAPI/v2.0/companies(3eeece6c-12a8-eb11-bb5f-000d3a392f4b)/JournalLines?$filter =journalBatchName eq 'DEFAULT')
6. POST the Journal Lines – Tested OK ( The Template and Batch names are part of Payload)
https://api.businesscentral.dynamics.com/V2.0/4b12c967-0958-4d5f-ae73-460055fbb27d/Sandbox/api/GTKIPL/GTKAPI/v2.0/companies(3eeece6c-12a8-eb11-bb5f-000d3a392f4b)/JournalLines
