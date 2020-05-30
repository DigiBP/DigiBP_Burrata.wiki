# To be process - Technical Documentation

This page provides a general overview of the idea and implementation of the Medical chat bot service.

# Table of Contents
1. [Process Preparation in Dialogflow](#Process-Preparation-in-Dialogflow)
2. [Process of the First Contact](#Process-of-the-First-Contact)
3. [Process of Issuing a Prescription](#Issue-Prescription)
4. [Integromat Scenarios](#Integromat-Scenarios)

---
---
## Process Preparation in Dialogflow

Before the actual process starts in the process engine, some data and information preparation is done where the Google Assistant implemented in Dialogflow and as Cloud Fulfillment. It asks questions to identify the patient and general health questions. The following process illustrates the actions performed in Dialogflow. It is not meant to be deployed and serves for description and presentation.

![](https://raw.githubusercontent.com/DigiBP/DigiBP_Burrata/master/images/wiki/TO-BE_Process_dialogflow_docu.png)

### Ask for Insurance Number an General Health Condition  
The Intent is triggered by an "Hello" from the user, followed by the question asking for the insurance number to identify the patient. In addition to that some basic questions about the condition of the patient are asked. Based on the insurance number the patient is identified by calling the Integromat scenario for identifying the patient.  
See [Corresponding Scenario](https://github.com/DigiBP/DigiBP_Burrata/wiki/Integromat_Scenarios#get-patient-information) 

* If the identity check is successful, the process proceeds
* Else, another intent, asking further questions about the patient is triggered.

### Collect Patient Information
Here, the Patient is asked questions like the name, email address and date of birth. The answers of the patient are then processed and written to the database by calling the corresponding Integromat scenario.   
See [Corresponding Scenario](https://github.com/DigiBP/DigiBP_Burrata/wiki/Integromat_Scenarios#add-patient-to-patient-list) 

### Ask for Symptomps
As soon as the patient is Identified and a basic condition evaluation is performed with the result that there is no urgent need of a doctors consultation, the intent for asking about further symptoms is triggered. As soon as the patient entered the symptoms, the fulfillment triggers the camunda process.  
See [Corresponding Scenario](https://github.com/DigiBP/DigiBP_Burrata/wiki/Integromat_Scenarios#Start-of-the-Camunda-Integromat-Process) 

### Ask Patient to Propose a Date
In the case that the first evaluation of the situation discovers a major health issue, the patient is asked for a wished time for a doctors consultation. This date and time is then checkt in terms of availability by calling an Integromat scenario checking the Google calendar of the doctor. After the successful check of an available appointment, the camunda process is started with further evaluation of the situation.
See [Corresponding Scenario](https://github.com/DigiBP/DigiBP_Burrata/wiki/Integromat_Scenarios#check-for-proposed-appointment)

---
---

## Process of the First Contact
![](https://raw.githubusercontent.com/DigiBP/DigiBP_Burrata/master/images/wiki/TO-BE_Process_first_contact.png)

This chapter covers a high level step by step documentation of the technical approach for the first contact process. For this reason the process is shown above.

---
### Start of the Process
A message triggers the start of the process in the heroku camunda environment after the patient entered the defined values Dialogflow. Therefore, the Dialogflow message is sent to the Integromat scenario which reformats the message from Dialogflow to meet the requirements of camunda.  
See [Corresponding Scenario](https://github.com/DigiBP/DigiBP_Burrata/wiki/Integromat_Scenarios#Start-of-the-Camunda-Integromat-Process) 

---
### Identify patient
The identification of the patient is done by an Integromat scenario selecting the patient information out of a google sheet by using the previously inserted insurance Number.  
This step is already performed before in the Dialogflow preparation, but here again to make sure the process does not miss this essential information in later steps.
See [Corresponding Scenario](https://github.com/DigiBP/DigiBP_Burrata/wiki/Integromat_Scenarios#get-patient-information) 

---
### Diagnose Basic Condition
The diagnosis of the basic condition is done with the information provided in the start message of the process. Based on these information the diagnosis is done with the following decision table:
![](https://raw.githubusercontent.com/DigiBP/DigiBP_Burrata/master/images/wiki/Consultation_needed_DMN.jpg)

This then leads to the input for the following gateway:
* If the condition is not suitable for this kind of distance diagnosis an appointment is set based on the previously provided information.
* Else, further diagnosis is done in the following service task.

---

### Diagnose condition in detail
The detailled diagnosis is done by the entered symptoms and calls an Integromat scenario which looks up symptoms in the database (Google Sheet) with attached diagnosisis and medical solutions.  
Integromat returns the diagnosis and a medical solution. These information are the basis for the following gateway.
* If the diagnosis was successful and the lookup of the symptomps returned usable information about a diagnosis and a medical solution, the next step is the determination of a treatment with the information of the patient
* Else, if the detailled diagnosis was not successful, the doctor has to check the condition in the following subprocess.

See [Corresponding Scenario](https://github.com/DigiBP/DigiBP_Burrata/wiki/Integromat_Scenarios#get-diagnosis)

---
### Determine treatment and inform patient
This service Task determines the treatment and informs the patient by calling a Integromat scenario. As a result of this scenario, the information about the need of a prescription is returned and the patient receives an email about the condition, a possible advice or a drug list. The next gateway then checks for the need of a prescription based on the returned information:
* If the solution does not need a prescription, the process ends with the information of the patient and a diagnosis of the condition. 
* Else if a prescription is needed all information about the prescription are collected.

See [Corresponding Scenario](https://github.com/DigiBP/DigiBP_Burrata/wiki/Integromat_Scenarios#determine-treatement-and-inform-patient)

---
### Collect prescription information
The task collect prescription information prepares and collects all needed information via an Integromat scenario selecting the needed information for the following subprocess *Issue prescription*, where a doctor should confirm or correct the advice or medical solution. This is needed to convert the previously used IDs in the process to the actual string values, so a person can work with them and confirm the correctness. For this the return values are handled as follows:
```
object=JSON.parse(response);
drugList=object.DrugList;
```
```
object=JSON.parse(response);
advice=object.Advice;
```

---
---

### Schedule appointment and inform patient
The appointment date and the time are used for scheduling an appointment of generally 1 hour. Based in the insurance number the patient is informed about the appointment via email. For this reason, the insurance number of the patient and the initially provided appointment time is used in the corresponding Integromat scenario.
See [Corresponding Scenario](https://github.com/DigiBP/DigiBP_Burrata/wiki/Integromat_Scenarios#set-appointment-and-inform-patient)

---
---
## Issue Prescription
![](https://raw.githubusercontent.com/DigiBP/DigiBP_Burrata/master/images/wiki/TO-BE_Process_issue_prescription.png)

This process is meant to be a validation process in case of medical prescriptions. Here a doctor is in place to confirm and validate the conclusions drawn by the chat bot service based on the collected information. 

---
### Check collected information and prescription

---
### Confirm/Update and issue prescription

### Schedule Appointment 

### Check Appointment Proposal

### Schedule Appointment and Inform Patient

---
---

## Integromat Scenarios
Most of the Service integration is implemented with the help of integromat. For this reason the integromat scenarios are checked under  
* https://github.com/DigiBP/DigiBP_Burrata/tree/master/TO-BE%20Process/Integromat

The specific implementation and the requirements of the different webhooks can be found here:  
  
### [Integromat Scenarios](https://github.com/DigiBP/DigiBP_Burrata/wiki/Integromat_Scenarios) 
  



