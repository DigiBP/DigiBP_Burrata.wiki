# Table of Contents
1. [As Is Process Description](#As-Is-Process-Description)
2. [Use Case - Patient Point of View](#Use-Case---Patient-Point-of-View)
3. [Decisions](#Decisions)

# As Is Process Description

The as as-is process was divided into two parts. The scheduling process and the consultation process.

## Scheduling Process
![Scheduling Process](https://raw.githubusercontent.com/DigiBP/DigiBP_Burrata/master/images/wiki/AS-IS%20-%20Schedule%20appointment.png)

This illustration shows the process of scheduling a doctors appointment from the point of view of the doctor's office.  
It usually starts with a phone call of the patient. On the phone, the doctor's assistant coordinates the scheduling of the appointment with the help of the doctor's calendar. Once a possible appointment has been found, it is set and entered into the doctor's calendar. At the same time, the medical assistant informs the patient of the day and time of the appointment.  
This process usually takes place over the telephone and is characterized by a back and forth conversation between patients and the medical assistant.  

In summary, the process can be described as follows:

| Process:     | Schedule appointment                                                                         |
| ------------ | -------------------------------------------------------------------------------------------- |
| Roles:       | Medical Assistant, Patient                                                                  |
| Accountable: | Medical Assistant                                                                           |
| Inputs:      | Telephone call with the patient request; Availability information from the doctor's calendar |
| Outputs:     | Scheduled doctors appointment in the calendar and communicated to the patient                |


## Consultation Process
![Consultation Process](https://raw.githubusercontent.com/DigiBP/DigiBP_Burrata/master/images/wiki/AS-IS%20-%20Consultation%20process.png ) 

This diagram shows the process of the actual consultation with the doctor. Based on the set appointment, this process starts when the time of the appointment occurs. It starts with an initial collection of patient information by the medical assistant through questioning of the patient.
If a patient file is not yet available, it is created with the basic data (name, birthday, place of residence, etc.).  
As soon as the doctor is ready, he carries out the examination of the patient and enters the relevant information in the patient dossier. Based on the examination, the doctor makes the diagnosis and informs the patient about its condition and about further recovery actions. Based on the results of the examination, a decision is made as to whether medical assistance is required for recovery. If so, the doctor will issue a prescription which is handed out to the patient.

| Process:     | Doctors Consultation                                                                                  |
| ------------ | ----------------------------------------------------------------------------------------------------- |
| Roles:       | Medical Assistant, Patient, Doctor                                                                   |
| Accountable: | Doctor                                                                                                |
| Inputs:      | Patient information from questioning the patient; Patient file if already existing; patient condition |
| Outputs:     | Patient dossier; Patient diagnosis; Prescription if necessary                                         |



# Use Case - Patient Point of View
## Scheduling Process
When a patient needs to see a doctor, the patient usually schedules an appointment by phone with the medical assistant and directly gets the date and time.
## Consultation Process
After arriving at the doctor's office the patient provides its personal details to the medical assistant in order to be identified and for documentation in the patient file. After waiting in the waiting room the patient informs the doctor about its problem and is consulted and examined. Afterwards, depending on the diagnosis the patient is given a prescription to purchase medication. Finally, the patient leaves the doctor's office.

# Decisions

| Decision:     | Input | Output | BPMN Task       |
| ------------ | -------|--------|----------------------------------------------------------------------------- |
| Already Registered | Personal Data | yes/no|  Schedule Doctors Appointment                                    |
| Critical Symptom     | Symptoms  |yes/no*| Schedule Doctors Appointment|
| Suggested appointment suitable |Time & Date|yes/no** | Inform patient about appointment |
| Diagnosis     | Symptoms      | Diagnosis|     Consultation     |
| Allergies | Allergies |yes/no**| Consultation |
| Medication required | Diagnosis |yes/no| Inform patient about diagnosis|
| Prescription needed | Medication |yes/no| Issue prescription | 


(*) if a patient has no critical symptom, a consultation might no be required

(**) Patient Point of View