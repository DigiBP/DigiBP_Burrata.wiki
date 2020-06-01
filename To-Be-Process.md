# Table of Contents
1. [Integromat Scenarios](#Integromat-Scenarios)

# Table of Contents
1. [To Be Process Description](#To-Be-Process-Description)

---
---
# To Be Process Description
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
## Sub-process for issuing a prescription
![](https://raw.githubusercontent.com/DigiBP/DigiBP_Burrata/master/images/wiki/TO-BE_Process_issue_prescription.png)

### Process description

The sub-process _Issue Prescription_ is triggered by the need of the patient for a prescription medication. After receiving an e-mail notification the doctor doublechecks if the chat bot issued the right prescription based on the medical information provided by the patient. The doctor either issues the prescription which is then sent to the patient or an actual appointment is scheduled if there is really a need to do so.  

### Advantages

* Many prescription are already issued by the chat bot, only few have to be approved by the doctor
* Less administrative work for assistant
* More difficult issues are still checked by a doctor