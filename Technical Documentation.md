# To be process - Technical Documentation

This page provides a general overview of the idea and implementation of the Medical chat bot service.

# Table of Contents
1. [Integromat Scenarios](#Integromat-Scenarios)
2. [Process Preparation in Dialogflow](#Process-Preparation-in-Dialogflow)
3. [Process of the First Contact](#Process-of-the-First-Contact)
4. [Issue Prescription](#Issue-Prescription)

## Integromat Scenarios
Most of the Service integration is implemented with the help of integromat. For this reason the integromat scenarios are checked under https://github.com/DigiBP/DigiBP_Burrata/tree/master/TO-BE%20Process/Integromat. The specific implementation and the requirements of the different webhocks can be found here:

### [Integromat Scenarios](https://github.com/DigiBP/DigiBP_Burrata/wiki/Technical-Documentation/Integromat_Scenarios) 


## Process Preparation in Dialogflow

Before the actual process starts in the process engine, some data and information preparation is done in a kind of dialog with Dialogflow. The following process illustrates the actions performed in Dialogflow. It is not meant to be deployed and serves for description and presentation.

...
...
...
...
...

## Process of the First Contact
![](https://raw.githubusercontent.com/DigiBP/DigiBP_Burrata/master/images/wiki/TO-BE_Process_first_contact.png)

This chapter covers a high level step by step documentation of the technical approach for the first contact process. For this reason the process is shown above.

---
### Start of the Process
A message triggers the start of the process in the heroku camunda environment after the patient entered the defined values Dialogflow. Therefore, the Dialogflow message is sent to the Integromat scenario which reformats the message from Dialogflow to meet the requirements of camunda.  
See [Corresponding Scenario](https://github.com/DigiBP/DigiBP_Burrata/wiki/Technical-Documentation/Integromat_Scenarios#Start-of-the-Camunda-Integromat-Process) 

---
### Identify patient
The identification of the patient is done by an Integromat scenario selecting the patient information out of a google sheet by using the previously inserted insurance Number.  
This step is already performed before in the Dialogflow preparation, but here again to make sure the process does not miss this essential information in later steps.

---
### Diagnose Basic Condition
The diagnosis of the basic condition is done with the information provided in the start message of the process. Based on these information the diagnosis is done with the following decision table:
![](https://raw.githubusercontent.com/DigiBP/DigiBP_Burrata/master/images/wiki/Consultation_needed_DMN.jpg)

This then leads to the input for the following gateway:
* If the condition is not suitable for this kind of distance diagnosis the patient is asked to schedule an doctors appointment in the *Schedule doctors appointment* subprocess.
* Else the Patient is asked for more details, again via Dialogflow.
---

### Diagnose condition in detail
The detailled diagnosis is done by the entered symptoms in the previous step and calls an Integromat scenario which looks up symptoms in the database (Google Sheet) with attached diagnosises and medical solutions.  
Integromat returns the diagnosis and a medical solution. These information are the basis for the following gateway.
* If the diagnosis was successful and the lookup of the symptomps returned usable information about a diagnosis and a medical solution, the next step is the determination of a treatment with the information of the patient
* Else, if the detailled diagnosis was not successful, the patient is asked to schedule a doctors appointment in the *Schedule doctors appointment* subprocess.

---
### Determine treatment and inform patient
This service Task determines the treatment and informs the patient by calling a Integromat scenario. As a result of this scenario, the information about the need of a prescription is returned and the patient receives an email about the condition, a possible advice or a drug list. The next gateway then checks for the need of a prescription based on the returned information:
* If the solution does not need a prescription, the process ends with the information of the patient and a diagnosis of the condition. 
* Else if a prescription is needed all information about the prescription are collected.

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

## Schedule doctors appointment
![](https://raw.githubusercontent.com/DigiBP/DigiBP_Burrata/master/images/wiki/TO-BE_Process_schedule_appointment.png)

This section covers the subprocess of the scheduling of a doctors appointmennt. It is either triggerd because of missing information and the need of a doctor to diagnose the condition or because the prescription process needs a more detailed diagnosis by da doctor before prescribing medication. 

---
### Ask for wished timespots
In this task the patient is asked via Dialogflow to provide a wished date and time for the appointment. As before the information coming from Dialogflow have to be transformed via Integromat to meet the requirements of camunda. The result is then handled as follows:
```
object=JSON.parse(response);
appointmentDate=object.appointmentDate;
```
```
object=JSON.parse(response);
appointmentTime=object.appointmentTime;
```

---

### Schedule appointment and inform patient
The scheduling of an appointment is done with an Integromat Scenario receiving the following information

The appointment date and the time are used for scheduling an appointment of generally 1 hour. Based in the insurance number the patient is informed about the appointment via email.

---
---
## Issue Prescription
![](https://raw.githubusercontent.com/DigiBP/DigiBP_Burrata/master/images/wiki/TO-BE_Process_issue_prescription.png)

This process is meant to be a validation process in case of medical prescriptions. Here a doctor is in place to confirm and validate the conclusions drawn by the chat bot service based on the collected information. 

---
### Check collected information and prescription

---
### Confirm/Update and issue prescription

