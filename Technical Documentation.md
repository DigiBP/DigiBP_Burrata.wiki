# To be process - Technical Documentation
## Process of the First Contact
![](https://raw.githubusercontent.com/DigiBP/DigiBP_Burrata/master/images/wiki/TO-BE_Process_first_contact.png)

This chapter covers a high level step by step documentation of the technical approach for the first contact process. For this reason the process is shown above.

---
### Start of the Process
A message triggers the start of the process in the heroku environment after the patient entered the defined values in the intent in Dialogflow. Therefore, the Dialogflow message is sent to the Integromat scenario which reformats the message from Dialogflow to meet the requirements of camunda.  
The result is an HTTP POST request with a body to start the process, already providing some variables. One example for this message which is sent to start the process looks like the following one:
```
{  
	"messageName":"firstContact",  
	"processVariables":{  
	"insuranceNumber":{"value":"756.1234.5678.96", "type":"String"},  
	"fever" :{"value":"no", "type":"String"},  
	"temperature":{"value":"38", "type":"String"},  
	"fracture":{"value":"no", "type":"String"},  
	"headInjury":{"value":"no", "type":"String"},  
	"preCondition":{"value":"no", "type":"String"}  
	}  
}
```
---
### Identify patient
The identification of the patient is done by an Integromat scenario selecting the patient information out of a google sheet by using the previously inserted insurance Number.  
- If the patient already exists in this database, the name is returned and the basic condtions are diagnosed.  
- Else the patient is asked to provide additional information via a Dialogflow call which returns the needed values. 

---
### Provide Additional Information
This task calls the Dialogflow Intent for asking the patient for further information. 
The expected values here are:  
* First Name
* Last Name
* Gender
* Date of Birth
* E-Mail Address
* Address

---
### Add Patient Information to Database
This service task calls an Integromat scenario with the values entered by the user in the previous step via Dialogflow. The POST body which is sent to Integromat therefore contains the following values:
```
{
    "InsuranceNumber": insuranceNumber,
    "FirstName":firstName,
    "LastName":lastName,
    "Gender":gender,
    "Date Of Birth":dateOfBirth,
    "E-Mail":eMail,
    "Address":address
}
```

These informaton are then saved in the patient sheet in the google sheet workbook which are then used for identification, the next time the user contacts. 

---
### Diagnose Basic Condition
The diagnosis of the basic condition is done with the information provided in the start message of the process. Based on these information the diagnosis is done with the following decision table:
![](https://raw.githubusercontent.com/DigiBP/DigiBP_Burrata/master/images/wiki/Consultation_needed_DMN.jpg)

This then leads to the input for the following gateway:
* If the condition is not suitable for this kind of distance diagnosis the patient is asked to schedule an doctors appointment in the *Schedule doctors appointment* subprocess.
* Else the Patient is asked for more details, again via Dialogflow.
---
### Provide More Detail

In case of a possible distance diagnosis the patient is asked for further information via Dialogflow. The Dialogflow response is also transformed via Integromat to meet the requirements of the message. The result sent with a POST request then looks similar to the following body example:
```
{
	"Symptom1":"Cough",
	"Symptom2":"Fever",
	"Symptom3":"Breathlessness",
	"Symptom4":"",
	"Symptom5":""
}
```
So it is possible to enter up to five symptoms for further diagnosis.

---
### Diagnose condition in detail
The detailled diagnosis is done by the entered symptoms in the previous step and calls an Integromat scenario which looks up symptoms in the database (Google Sheet) with attached diagnosises and medical solutions.  
Integromat returns the diagnosis and a medical solution. These information are the basis for the following gateway.
* If the diagnosis was successful and the lookup of the symptomps returned usable information about a diagnosis and a medical solution, the next step is the determination of a treatment with the information of the patient
* Else, if the detailled diagnosis was not successful, the patient is asked to schedule a doctors appointment in the *Schedule doctors appointment* subprocess.

---
### Determine treatment and inform patient
The determination of the treatment and the information of the patient is done via an Integromat scenario checking for the advice and medication based on the previously found diagnosis and solution ID. It checks for the drugs registered for the different solutions and if there is a prescription neededn. The call therefore contains these information as well as the insurance number of the patient to identify and select the email address for information purposes. For this, the POST request looks similar to the following body example:
```
{
	"MedicalSolution":"4",
	"InsuranceNumber":"756.1234.5678.96",
	"Diagnosis": "4"
}
```
As a result of this scenario the information about the need of a prescription is returned and the patient receives an email about the condition, a possible advice or a drug list. The next gateway then checks for the need of a prescription based on the returned information:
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
### Check proposed appointment
With the provided input from the previous step an Integromat sceanrio is triggert to check if it is possible to the appointment as requested. The body of the POST request looks like the following:
```
{
    "appointmentDate":"16/05/2020",
	"appointmentTime":"15:00"
}
```

The scenario then checks for possible conflicts in a Google Calendar and returns one of the following responses:
* Response if there is no conflict in scheduling the appointment at the requested time
    ```
    {
    "appointmentPossible":true
    "reason": "free"
    }
    ```
* Response if the requested time is blocked by another appointment starting or ending in the requested timeslot:
    ```
    {
    "appointmentPossible":false
    "reason": "blocked"
    }
    ```
* Response in case the requested time is outside of 08:00 and 17:00 o'clock, and therefore the business hours:
    ```
    {
    "appointmentPossible":false
    "reason": "outsideBusinessHours"
    }
    ```

The gateway after this check uses the appointmentPossible value for either asking again for a new time spot or for continuing if the appointment is possible.
---
### Schedule appointment and inform patient
The scheduling of an appointment is done with an Integromat Scenario receiving the following information
```
{
    "insuranceNumber":insuranceNumber
    "appointmentDate":appointmentDate,
    "appointmentTime":appointmentTime,
}
```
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

