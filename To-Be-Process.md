# To be process
## First contact with the chat bot service 

![](https://raw.githubusercontent.com/DigiBP/DigiBP_Burrata/master/images/wiki/TO-BE_Process_first_contact.png)
### Process description

The _To be process_ is triggered by the need of a patient to see it's family doctor. The patient gets in touch with the Medical Chat Bot Service via a web browser on a phone or a computer. After being identified the chat bot asks medical questions to determine if the patient needs to see a doctor in person. When there is no need to see a doctor face-to-face, the patient delivers more information to the chat bot by typing in text or selecting options. After successfully diagnosing the health issue the chat bot checks if a prescription is needed, this would trigger a sub-process. When there is no need for a prescription the chat bot directly recommends medical advice to the patient which ends the process.

### Advantages

* Patient no longer has to visit a doctor's office in person
* Patients are less emotionally stressed as there is no travelling involved
* Doctors have more time for patients who need a physical appointment
* Lower costs on patient and doctor side
* Patient's answers to medical questions and the medical advice given by the chat bot is automatically documented in the patient file

---
## Sub-process for scheduling an appointment
![](https://raw.githubusercontent.com/DigiBP/DigiBP_Burrata/master/images/wiki/TO-BE_Process_schedule_appointment.png)

### Process description
The _Schedule doctors appointment_ sub-process is triggered if the prescription from the chat bot is not approved by the doctor in the _Issue prescription_ sub-process or when it becomes apparent in the _Medical assistance consultation_ process that the patient needs to see a doctor in person due to the patient's health condition. After the patient proposes a proposed date, the _Schedule doctors appointment_ sub-process checks for the availability in the calendar as long as a slot is found. The chat bot then automatically emails the appointment confirmation to the patient and saves it in the doctor's calendar. 

### Advantages
* No human interaction from the doctors office is necessary
* No unintentional date overlaps
* Written confirmation for patient
---
## Sub-process for issuing a prescripton
![](https://raw.githubusercontent.com/DigiBP/DigiBP_Burrata/master/images/wiki/TO-BE_Process_issue_prescription.png)

### Process description

The sub-process _Issue Prescription_ is triggered by the need of the patient for a prescription medication. After receiving an e-mail notification the doctor doublechecks if the chat bot issued the right prescription based on the medical information provided by the patient. The doctor either issues the prescription which is then sent to the patient the sub-process "Schedule doctors appointment" is triggered.

### Advantages

* Many prescription are already issued by the chat bot, only few have to be approved by the doctor
* Less administrative work for assistant
* More difficult issues are still checked by a doctor