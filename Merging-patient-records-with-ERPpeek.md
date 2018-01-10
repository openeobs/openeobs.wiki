You may wish to merge two patient records together because they represent the same individual. You can do this manually using ERPpeek. We will refer to the two patient records as the _source patient_ and the _destination patient_. The _source patient_ is the one that you wish to make obsolete. The _destination patient_ is the one that you wish to keep with updated data from merging in the _source patient_.

1. Login to ERPpeek as the ADT user (so that you can perform a discharge in a moment).
    1. `erppeek -d <DATABASE_NAME> -u adt`
1. Get references to _source patient_ and _destination patient_.
    1. `patient_model = model('nh.clinical.patient')`
    1. `source_patient = patient_model.browse([('other_identifier', '=', '<HOSPITAL_NUMBER>')])[0]`
    _This is an example in which the hospital number is known. You can search on any other field you like to get the correct patient record._
    1. `destination_patient = patient_model.browse([('other_identifier', '=', '<HOSPITAL_NUMBER>')])[0]`
1. Discharge _source patient_ if necessary.
    1. `api_model = model('nh.eobs.api')`
    1. `api_model.discharge(source_patient.other_identifier)` 
1. Assigning all activities for _source patient_ to _destination patient_.
    1. `activity_model = model('nh.activity')`
    1. `source_patient_activities = activity_model.browse([('patient_id', '=', source_patient.id)])`
    1. `source_patient_activities.write({'patient_id': destination_patient.id})`
1. Assign all linked records for _source patient_ to _destination patient_.
    1. `source_patient_activity_data_refs = [act.data_ref for act in source_patient_activities]`
    1. ```
       for data_ref in source_patient_activity_data_refs:
           data_ref.patient_id = destination_patient.id
       ```
1. Flag _source patient_ as inactive.
    1. `source_patient.active = False`
1. You cannot have duplicate hospital numbers or NHS numbers 
(these correspond to the `other_identifier` and `patient_identifier` fields respectively).
If the _destination patient_ already has the correct identifiers then all you have to do in this step is set the 
_source patient_ identifiers to an unusable value so that they do not conflict with any future patient records.
However if the _source patient_ has some identifiers that you want to use in the _destination patient_ then you will have to 
set those after changing the _source patient_ ones. In the following example we would like to use the _source patient_'s hospital number for the _destination patient_ but 
we are happy with the NHS number the _destination patient_ already has.
    1. `source_patient_hospital_number = source_patient.other_identifier`
    1. `source_patient.other_identifier = 'DO_NOT_USE'`
    1. `destination_patient.other_identifier = source_patient_hospital_number`