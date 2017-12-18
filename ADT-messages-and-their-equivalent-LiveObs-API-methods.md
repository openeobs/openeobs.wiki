The table below shows ADT messages and their equivalent LiveObs API method calls.

One way to run the commands below is using the [ERPpeek](ERPpeek) command line program.

1. Follow the instructions on the [ERPpeek](ERPpeek) page to start the client as the *adt* user.
1. Execute `api = model('nh.eobs.api')`.

You are now ready to execute the commands below, but beware that logged in as *admin* you can make destructive changes.

Message code | Action | Method call syntax | Method call example
-------------|--------|--------------------|--------------------
A28 | Register a patient | api.register(HOSPITAL NUMBER, {'patient_identifier': NHS NUMBER, 'given_name': FIRST NAME, 'family_name': LAST NAME, 'middle_names': MIDDLE NAME,  'dob': DATE OF BIRTH}) | api.register('HOS0000001', {'patient_identifier': 'NHS0000001', 'given_name': 'John', 'family_name': 'Smith', 'middle_names': 'Paul',  'dob': '1965-07-30'})
A31 | Update a patient | api.update(HOSPITAL NUMBER, {'patient_identifier': NHS NUMBER, 'given_name': FIRST NAME, 'family_name': LAST NAME, 'middle_names': MIDDLE NAME,  'dob': DATE OF BIRTH}) | api.update('HOS0000001', {'patient_identifier': 'NHS0000001', 'given_name': 'Johnny', 'family_name': 'Smith', 'middle_names': 'Paul',  'dob': '1965-07-31'})
A01 | Admit a patient | api.admit(HOSPITAL NUMBER, {'location': LOCATION CODE, 'start_date': ADMIT DATE}) | api.admit('HOS0000001', {'location': 'A', 'start_date': '2017-05-24 10:25:12'})
A11 | Cancel an admit | api.cancel_admit(HOSPITAL NUMBER) | api.cancel_admit('HOS0000001')
A02 | Transfer patient | api.transfer(HOSPITAL NUMBER, {'location': WARD CODE}) | api.transfer('HOS0000001', {'location': 'B'})
A12 | Cancel transfer | api.cancel_transfer(HOSPITAL NUMBER) | api.cancel_transfer('HOS0000001')
A03 | Discharge patient | api.discharge(HOSPITAL NUMBER, {'discharge_date': DATE OF DISCHARGE}) | api.discharge('HOS0000001', {'discharge_date': '2017-05-24 10:25:12'})
A13 | Cancel discharge | api.cancel_discharge(HOSPITAL NUMBER) | api.cancel_discharge('HOS0000001')
A40 | Merge patient records | api.merge(INTO PATIENT HOSPITAL NUMBER, {'from_identifier': FROM PATIENT HOSPITAL NUMBER}) | api.merge(INTO PATIENT HOSPITAL NUMBER, {'from_identifier': FROM HOSPITAL PATIENT NUMBER})