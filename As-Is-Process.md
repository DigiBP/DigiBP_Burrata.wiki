# As-Is Process Description

The as as-is process was divided into two parts. The scheduling process and the consultation process.

## Scheduling Process
![Scheduling Process](https://raw.githubusercontent.com/DigiBP/DigiBP_Burrata/master/images/wiki/AS-IS%20-%20Schedule%20appointment.png)

This illustration shows the process of scheduling a doctors appointment from the point of view of the doctor's office.  
It usually starts with a phone call of the patient. On the phone, the doctor's assistant coordinates the scheduling of the appointment with the help of the doctor's calendar. Once a possible appointment has been found, it is set and entered into the doctor's calendar. At the same time, the medical assistant informs the patient of the day and time of the appointment.  
This process usually takes place over the telephone and is characterized by a back and forth conversation between patients and the medical assistant.  

In summary, the process can be described as follows:

| Process:     | Schedule appointment                                                                         |
| ------------ | -------------------------------------------------------------------------------------------- |
| Roles:       | Medical Assisstant, Patient                                                                  |
| Accountable: | Medical Assisstant                                                                           |
| Inputs:      | Telephone call with the patient request; Availability information from the doctor's calendar |
| Outputs:     | Scheduled doctors appointment in the calender and communicated to the patient                |


## Consultation Process
![Consultation Process](https://raw.githubusercontent.com/DigiBP/DigiBP_Burrata/master/images/wiki/AS-IS%20-%20Consultation%20process.png ) 

This diagram shows the process of the actual consultation with the doctor. Based on the set appointment, this process starts when the time of the appointment occurs. It starts with an initial collection of patient information by the medical assistant through questioning of the patient.
If a patient file is not yet available, it is created with the basic data (name, birthday, place of residence, etc.).  
As soon as the doctor is ready, he carries out the examination of the patient and enters the relevant information in the patient dossier. Based on the examination, the doctor makes the diagnosis and informs the patient about its condition and about further recovery actions. Based on the results of the examination, a decision is made as to whether medical assistance is required for recovery. If so, the doctor will issue a prescription which is handed out to the patient.

| Process:     | Doctors Consultation                                                                                  |
| ------------ | ----------------------------------------------------------------------------------------------------- |
| Roles:       | Medical Assisstant, Patient, Doctor                                                                   |
| Accountable: | Doctor                                                                                                |
| Inputs:      | Patient information from questioning the patient; Patient file if already existing; patient condition |
| Outputs:     | Patient dossier; Patient diagnosis; Prescription if necessary                                         |



# Use Case - Patient Point of View

Lorem ipsum dolor sit amet, consectetur adipiscing elit, sed do eiusmod tempor incididunt ut labore et dolore magna aliqua. Ut enim ad minim veniam, quis nostrud exercitation ullamco laboris nisi ut aliquip ex ea commodo consequat. Duis aute irure dolor in reprehenderit in voluptate velit esse cillum dolore eu fugiat nulla pariatur. Excepteur sint occaecat cupidatat non proident, sunt in culpa qui officia deserunt mollit anim id est laborum.

# Decisions

| Decision:     | Kind of decision                                                                         |
| ------------ | -------------------------------------------------------------------------------------------- |
| Valid Social Number     | yes/no                                                                 |
| Already Registered | yes/no                                                                           |
| Critical Symptom      | yes/no*  |
| Diagnosis     | The symptoms to determine the illness could be modeled in a decision table                |
| Proposed Consultation time | yes/no** |
| Medication required | yes/no |
| Allergies | yes/no** |
| Prescription needed | yes/no |


(*) leads to a consultation in any case in the digitized process

(**) Patient Point of View