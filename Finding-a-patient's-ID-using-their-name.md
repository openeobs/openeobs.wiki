1. Gain SSH access to the server that is running LiveObs.
1. [[Run PSQL|Query the database]].
1. Run the command below.
```sql
select id, given_name, family_name,
from nh_clinical_patient where given_name = <PATIENT_FIRST_NAME>
[and family_name = <PATIENT_SECOND_NAME]
;
```
4. Note the ID in the output.